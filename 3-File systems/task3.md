# продолжаем: fstab и автомонтирование

[Исходное задание](https://github.com/Arzdez/task_241/blob/9d02aac2e919b0cca29119f5476b075ad5e7b1d4/3-File%20systems/task3.md)

## 1. что хранится в /etc/fstab и каким он был до правки?

`fstab` хранит источник, точку монтирования, тип ФС, опции, параметр `dump` и порядок `fsck`.

```bash
cat /etc/fstab
```

```text
PARTUUID=9c59b48e-60ed-4f25-b1db-4229190b622f / ext4 rw,discard,errors=remount-ro,x-systemd.growfs 0 1
PARTUUID=28470be1-40a0-44aa-b872-be38ea6c9b04 /boot/efi vfat defaults,umask=077 0 2
```

## 2. какой дополнительный диск подключён?

Для задания подключил пустой диск на 2 ГиБ с серийным номером `AOS_DISK_1`.

## 3. как Linux видит новый диск?

В `lsblk` диск виден как `/dev/vdb`. Сверил его размер и серийный номер.

```bash
lsblk -o NAME,SIZE,RO,FSTYPE,SERIAL,MOUNTPOINTS
```

```text
NAME     SIZE RO FSTYPE SERIAL     MOUNTPOINTS
sr0     1024M  1        QM00005    
vda       24G  0                   
|-vda1  23.9G  0 ext4              /
|-vda14    3M  0                   
`-vda15  124M  0 vfat              /boot/efi
vdb        2G  0        AOS_DISK_1 
vdc        4M  1 vfat              
`-vdc1     4M  1 vfat
```

## 4. как создать таблицу разделов и один раздел?

`sfdisk` размечает диск. Команда `printf` здесь нужна, чтобы передать описание GPT и одного раздела с переводами строк на вход `sfdisk`.

```bash
printf "label: gpt\n, , L\n" | sfdisk /dev/disk/by-id/virtio-AOS_DISK_1
```

```text
[фрагмент вывода]
>>> Created a new GPT disklabel (GUID: 0D345E2E-AE80-43A1-BD73-B489327F0034).
/dev/disk/by-id/virtio-AOS_DISK_1-part1: Created a new partition 1 of type 'Linux filesystem' and of size 2 GiB.
/dev/disk/by-id/virtio-AOS_DISK_1-part1  2048 4192255 4190208   2G Linux filesystem
The partition table has been altered.
Calling ioctl() to re-read partition table.
```

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE /dev/disk/by-id/virtio-AOS_DISK_1
```

```text
NAME   SIZE TYPE FSTYPE
vdb      2G disk 
`-vdb1   2G part
```

## 5. как создать ext4 на разделе?

Создал ext4 на первом разделе.

```bash
mkfs.ext4 -L aos-fstab /dev/disk/by-id/virtio-AOS_DISK_1-part1
```

```text
[фрагмент вывода]
Discarding device blocks:      0/523776             done                            
Creating filesystem with 523776 4k blocks and 131072 inodes
Filesystem UUID: 341b21b0-3479-4f85-bc9c-1619d02b6f02
Superblock backups stored on blocks: 
Creating journal (8192 blocks): done
Writing superblocks and filesystem accounting information:  0/16     done
```

## 6. как вручную смонтировать раздел в /mnt?

Смонтировал раздел и проверил источник.

```bash
mkdir -p /mnt/aos-data
mount /dev/disk/by-id/virtio-AOS_DISK_1-part1 /mnt/aos-data
findmnt -M /mnt/aos-data
```

```text
TARGET        SOURCE    FSTYPE OPTIONS
/mnt/aos-data /dev/vdb1 ext4   rw,relatime
```

## 7. как записать файлы на примонтированный диск?

На разделе создал два файла. Для записи одной строки достаточно `echo`. Например:

```bash
echo alpha > /mnt/aos-data/a.txt
echo beta > /mnt/aos-data/b.txt
```

Список файлов после записи:

```bash
ls -l /mnt/aos-data
```

```text
total 24
-rw-r--r-- 1 root root     6 Dec  6 14:50 a.txt
-rw-r--r-- 1 root root     5 Dec  6 14:50 b.txt
drwx------ 2 root root 16384 Dec  6 14:50 lost+found
```

## 8. видны ли файлы после размонтирования?

После `umount` виден пустой каталог. Сами файлы остались на диске.

```bash
umount /mnt/aos-data
ls -la /mnt/aos-data
```

```text
total 8
drwxr-xr-x 2 root root 4096 Dec  6 14:50 .
drwxr-xr-x 3 root root 4096 Dec  6 14:50 ..
```

## 9. как настроить автомонтирование при загрузке?

Добавил в `fstab` запись для `/mnt/aos-data`. При загрузке systemd создаёт из неё unit монтирования.

```text
UUID=341b21b0-3479-4f85-bc9c-1619d02b6f02 /mnt/aos-data ext4 defaults 0 2
```

## 10. как указать файловую систему по UUID?

`blkid` вывел UUID файловой системы. Он сохраняется, даже если изменится имя устройства.

```bash
blkid /dev/disk/by-id/virtio-AOS_DISK_1-part1
```

```text
/dev/disk/by-id/virtio-AOS_DISK_1-part1: LABEL="aos-fstab" UUID="341b21b0-3479-4f85-bc9c-1619d02b6f02" BLOCK_SIZE="4096" TYPE="ext4" PARTUUID="e91b9a76-00d5-45b5-a46b-d432cb6b8885"
```

## 11. как проверить fstab до перезагрузки?

`findmnt --verify` нашёл 0 ошибок. После `daemon-reload` проверил пробное монтирование.

```bash
findmnt --verify --verbose
```

```text
[фрагмент вывода]
0 parse errors, 0 errors, 1 warning
/mnt/aos-data
   [W] your fstab has been modified, but systemd still uses the old version;
       use 'systemctl daemon-reload' to reload
```

```bash
systemctl daemon-reload
mount /mnt/aos-data
cat /mnt/aos-data/a.txt /mnt/aos-data/b.txt
```

```text
alpha
beta
```

```bash
umount /mnt/aos-data
```

## 12. что подтвердило автомонтирование после перезагрузки?

Разные boot ID подтвердили перезагрузку. Раздел подключился автоматически, оба файла сохранились.

```bash
cat /proc/sys/kernel/random/boot_id
```

```text
581fb502-40ca-48a5-89bf-f9d5135341af
```

```bash
sudo systemctl reboot
```

```bash
cat /proc/sys/kernel/random/boot_id
```

```text
c360c923-f940-4656-a776-8b61b6061b2d
```

```bash
findmnt -M /mnt/aos-data
```

```text
TARGET        SOURCE    FSTYPE OPTIONS
/mnt/aos-data /dev/vdb1 ext4   rw,relatime
```

```bash
cat /mnt/aos-data/a.txt /mnt/aos-data/b.txt
```

```text
alpha
beta
```
