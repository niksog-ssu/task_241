# запрещаем

[Исходное задание](https://github.com/Arzdez/task_241/blob/9d02aac2e919b0cca29119f5476b075ad5e7b1d4/2-User%20manage/task2.md)

## 1. как запретить интерактивный вход user1?

Поставил `nologin` в качестве оболочки для входа.

```bash
usermod -s /usr/sbin/nologin user1
```

## 2. как проверить состояние учётной записи и отказ во входе?

`getent` показал новую оболочку, а `su` — отказ. Состояние `P` означает, что пароль остался установлен.

```bash
getent passwd user1
```

```text
user1:x:1001:1001::/home/user1:/usr/sbin/nologin
```

```bash
passwd -S user1
```

```text
user1 P 2026-12-06 0 99999 7 -1
```

```bash
su - user1 -c id
```

```text
This account is currently not available.
exit=1
```

## 3. какими ещё способами ограничивают вход?

Можно задать срок истечения учётной записи или ограничить вход через PAM. `passwd -l` блокирует только вход по паролю.

## 4. можно ли создать две локальные записи с одинаковым именем?

Повторное имя отклоняется.

```bash
useradd user1
```

```text
useradd: user 'user1' already exists
exit=9
```

## 5. можно ли создать пользователей с одинаковым UID?

`-o` разрешил повторить UID. Ядро проверяет UID при работе с файлами, поэтому записи с одним UID делят права владельца. После проверки удалил временную запись.

```bash
useradd -M -o -u 1001 -s /usr/sbin/nologin aos-sameuid
id user1
```

```text
uid=1001(user1) gid=1001(user1) groups=1001(user1),27(sudo),1003(labusers)
```

```bash
id aos-sameuid
```

```text
uid=1001(user1) gid=1004(aos-sameuid) groups=1001(user1)
```

```bash
getent passwd user1 aos-sameuid 1001
```

```text
user1:x:1001:1001::/home/user1:/usr/sbin/nologin
aos-sameuid:x:1001:1004::/home/aos-sameuid:/usr/sbin/nologin
user1:x:1001:1001::/home/user1:/usr/sbin/nologin
```

```bash
userdel aos-sameuid
```

## 6. как вернуть возможность входа?

Вернул Bash. `su` снова запустил сеанс.

```bash
usermod -s /bin/bash user1
getent passwd user1
```

```text
user1:x:1001:1001::/home/user1:/bin/bash
```

```bash
su - user1 -c id
```

```text
uid=1001(user1) gid=1001(user1) groups=1001(user1),27(sudo),1003(labusers)
```
