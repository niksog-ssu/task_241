# перенаправляем

[Исходное задание](https://github.com/Arzdez/task_241/blob/9d02aac2e919b0cca29119f5476b075ad5e7b1d4/1-Work%20whith%20files/task2.md)

## 1. как работают операторы > и >>?

`>` записывает с начала файла, `>>` дописывает в конец.

## 2. что такое stdin, stdout и stderr?

`stdin` — вход (дескриптор 0), `stdout` — результат (1), `stderr` — диагностика (2).

## 3. как прочитать файл без редактора?

`cat` прочитал подготовленный файл.

```bash
cat fruit.txt
```

```text
pear
apple
pear
```

## 4. как создать файл без редактора?

Записал строки с помощью `echo`.

```bash
echo pear > fruit.txt
echo apple >> fruit.txt
echo pear >> fruit.txt
```

## 5. как перенаправить потоки в файлы?

`ls` выводит имя существующего файла в stdout, а сообщение об отсутствующем файле — в stderr.

### 5.1. только stdout

Только имя файла записано в `out.txt`. Ошибка видна в терминале.

```bash
ls fruit.txt missing.txt > out.txt
```

```text
ls: cannot access 'missing.txt': No such file or directory
```

```bash
cat out.txt
```

```text
fruit.txt
```

### 5.2. только stderr

Только ошибка записана в `err.txt`.

```bash
ls fruit.txt missing.txt 2> err.txt
```

```text
fruit.txt
```

```bash
cat err.txt
```

```text
ls: cannot access 'missing.txt': No such file or directory
```

### 5.3. оба потока в один файл

`2>&1` направляет stderr туда же, куда уже направлен stdout. Поэтому сначала указал файл.

```bash
ls fruit.txt missing.txt > all.txt 2>&1
cat all.txt
```

```text
ls: cannot access 'missing.txt': No such file or directory
fruit.txt
```

### 5.4. потоки в разные файлы

Для каждого потока указан свой файл.

```bash
ls fruit.txt missing.txt > out.txt 2> err.txt
cat out.txt
```

```text
fruit.txt
```

```bash
cat err.txt
```

```text
ls: cannot access 'missing.txt': No such file or directory
```

## 6. чем различаются stdout и stderr?

В stdout идёт результат команды, в stderr — сообщения об ошибках и другая диагностика.

## 7. как передать данные через stdin?

`<` подал файл на вход `wc -l`. Получилось три строки.

```bash
wc -l < fruit.txt
```

```text
3
```

## 8. как отбросить оба потока вывода?

Оба потока ушли в `/dev/null`. Терминал остался пуст.

```bash
ls fruit.txt missing.txt > /dev/null 2>&1
```

## 9. чем конвейер отличается от перенаправления в файл?

`|` передаёт результат следующей команде, `>` записывает результат в файл.

## 10. как собрать конвейер из двух программ?

`cat` передал строки программе `sort`.

```bash
cat fruit.txt | sort
```

```text
apple
pear
pear
```
