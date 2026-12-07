# настраиваем SSH-клиент и ProxyJump

[Исходное задание](https://github.com/Arzdez/task_241/blob/9d02aac2e919b0cca29119f5476b075ad5e7b1d4/7-SSH/task2.md)

## 1. где находятся настройки SSH-клиента?

Системный файл — `/etc/ssh/ssh_config`, пользовательский — `~/.ssh/config`.

## 2. какой пользовательский файл подготовлен?

Подготовил `~/.ssh/config` с режимом `600`.

```bash
chmod 600 /home/lab/.ssh/config
```

## 3. как настроить отдельное подключение без длинной команды?

`Host` задаёт псевдоним. Клиент берёт адрес, пользователя и порт из блока.

## 4. как называется подключение?

Цель — `aos-target`, шлюз — `aos-jump`.

## 5. работает ли вход по псевдониму?

Вошёл по псевдониму.

```bash
ssh aos-target 'hostname; whoami'
```

```text
aos-debian13
lab
```

## 6. как проверить, что используется ProxyJump?

`-v` показал вход на шлюз, а затем отдельную аутентификацию на целевом узле. Это два SSH-соединения со своими ключами узлов.

```bash
ssh -v aos-target true
```

```text
debug1: Setting implicit ProxyCommand from ProxyJump: ssh -v -W '[%h]:%p' aos-jump
debug1: Executing proxy command: exec ssh -v -W '[127.0.0.1]:2220' aos-jump
Authenticated to 127.0.0.1 ([127.0.0.1]:2200) using "publickey".
Authenticated to 127.0.0.1 (via proxy) using "publickey".
```

## 7. как выглядит итоговый клиентский конфиг?

В конфигурации указаны ключ клиента и проверка ключа сервера.

```bash
cat /home/lab/.ssh/config
```

```sshconfig
Host aos-jump aos-target
    User lab
    IdentityFile ~/.ssh/aos_client
    IdentitiesOnly yes
    UserKnownHostsFile ~/.ssh/aos_known_hosts
    StrictHostKeyChecking yes
    BatchMode yes

Host aos-jump
    HostName 127.0.0.1
    Port 2200

Host aos-target
    HostName 127.0.0.1
    Port 2220
    ProxyJump aos-jump
```
