Welcome to the lipo-sapr-lab2 wiki!

### Задание 1
```
Создать репозиторий lipo-sapr-lab2 git.
```
### Задание 2
```
Склонировать себе репозитарий: git clone http://gitlab.kcup.ws/bsi/liposapr-lab2.git (в отдельную папку). Из этого репозитария взять файл config.log. Добавить файл config.log в .gitignore чтобы не закоммитить его случайно.
```
### Задание 3
```
При помощи bash скрипта: Найти количество ошибок конфигурации, которые были обнаружены, судя по логу.
output=$(cat /dev/stdin | grep -oE '^.*:[0-9]+:([0-9]+:)?[[:blank:]](fatal[[:blank:]])?error:[[:blank:]](.+)$' \
| grep -vE '^.*\(Each[[:blank:]]undeclared[[:blank:]]identifier[[:blank:]]is[[:blank:]]reported[[:blank:]]only[[:blank:]]once$' \
| grep -vE '^.*for[[:blank:]]each[[:blank:]]function[[:blank:]]it[[:blank:]]appears[[:blank:]]in.\)$' \
| sed -n '$=');
```
### Задание 4
```
Реализовать тоже самое на языке С или С++. Результат должен быть представлен в виде исходного текста программы, получающей на стандартный поток ввода входной файл и выдающей результаты поиска на выходной поток.
```

### Задание 5
```
Сделать сборочный скрипт для этой программы
```