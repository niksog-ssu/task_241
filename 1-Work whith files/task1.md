# работа в консоли

[Исходное задание](https://github.com/Arzdez/task_241/blob/9d02aac2e919b0cca29119f5476b075ad5e7b1d4/1-Work%20whith%20files/task1.md)

## 1. как перемещаться между каталогами?

Перешёл в `input`. `pwd` показал полный путь от корня. `input` — путь относительно текущего каталога.

```bash
pwd
```

```text
/tmp/tmp.ivrAXZW92U
```

```bash
cd input
pwd
```

```text
/tmp/tmp.ivrAXZW92U/input
```

## 2. как вывести список файлов?

`ls` вывел обычные имена.

```bash
ls
```

```text
notes
```

## 3. как показать скрытые файлы?

`touch` создал пустой тестовый файл. `ls -a` показал и имя с точкой.

```bash
touch .hidden
ls -a
```

```text
.
..
.hidden
notes
```

## 4. как создать вложенные каталоги?

`mkdir -p` создаёт и недостающие родительские каталоги.

```bash
mkdir -p input/notes/drafts output
```

## 5. как создать файл с несколькими строками?

`echo` записал три строки. Проверил содержимое через `cat`.

```bash
echo pear > notes/drafts/fruit.txt
echo apple >> notes/drafts/fruit.txt
echo plum >> notes/drafts/fruit.txt
cat notes/drafts/fruit.txt
```

```text
pear
apple
plum
```

## 6. как переместить файл?

Перенёс файл в соседний каталог.

```bash
mv notes/drafts/fruit.txt ../output/fruit.txt
```

## 7. как скопировать файл?

Скопировал файл обратно под новым именем.

```bash
cp ../output/fruit.txt notes/drafts/copy.txt
```

## 8. как переименовать копию?

Переименовал копию.

```bash
mv notes/drafts/copy.txt notes/drafts/sorted-source.txt
```

## 9. как сравнить содержимое файлов?

`diff` не вывел различий и вернул код 0.

```bash
diff ../output/fruit.txt notes/drafts/sorted-source.txt
echo $?
```

```text
0
```

## 10. как отсортировать строки в обе стороны?

`sort -r` меняет порядок сортировки на обратный.

```bash
sort notes/drafts/sorted-source.txt
```

```text
apple
pear
plum
```

```bash
sort -r notes/drafts/sorted-source.txt
```

```text
plum
pear
apple
```

## 11. как найти файл по имени?

`find` нашёл файл по имени. `ls -R` показал дерево каталогов.

```bash
cd ..
find . -name sorted-source.txt
```

```text
./input/notes/drafts/sorted-source.txt
```

```bash
ls -aR
```

```text
.:
.
..
input
output

./input:
.
..
.hidden
notes

./input/notes:
.
..
drafts

./input/notes/drafts:
.
..
sorted-source.txt

./output:
.
..
fruit.txt
```

## 12. как удалить созданные файлы и каталоги?

Удалил учебное дерево. `rmdir` удаляет пустой каталог.

```bash
rm -r input output
ls -a
```

```text
.
..
```

```bash
rmdir /tmp/tmp.ivrAXZW92U
```
