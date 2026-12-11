# Модуль 2. Команды Kali Linux, права доступа и Bash

[К программе курса](../README.md) · [Предыдущий модуль](01-installation.md) · [Следующий модуль](03-networking.md)

## 05. Терминал и файловая система Linux

**Результат.** Вы создадите каталог для курса и научитесь различать относительный и абсолютный путь.

`pwd` показывает текущий каталог, `ls -lah` показывает скрытые файлы и размеры, `cd` меняет рабочий каталог. В Linux имена `Report.txt` и `report.txt` различаются. Кавычки сохраняют путь с пробелами как один аргумент.

```bash
mkdir -p "$HOME/kali-course/files"
cd "$HOME/kali-course/files"
pwd
printf '%s\n' 'VM: Kali Linux' 'Status: ready' > "lab notes.txt"
cp -i -- "lab notes.txt" "lab notes.bak"
ls -lah
find "$HOME/kali-course" -maxdepth 3 -type f -name '*.txt' -print
```

Оператор `>` перезаписывает целевой файл, а `>>` дописывает строки. `--` завершает разбор опций у поддерживающих его команд. В `find` кавычки вокруг `*.txt` оставляют обработку шаблона самой программе. Для справки используйте `man find` и `man bash`.

**Задание.** Добавьте к оригиналу строку `Owner: student`. Сравните оригинал и копию командой `diff -u -- "lab notes.bak" "lab notes.txt"`.

**Самопроверка.** В выводе появится одна добавленная строка. Код возврата `diff` при различии равен 1, при ошибке - больше 1.

## 06. Пользователи Linux, chmod и umask

`id` показывает ваш UID и группы. У обычного файла `r` означает чтение, `w` - изменение, `x` - запуск. У каталога `r` позволяет читать список имён, `w` меняет записи каталога, а `x` разрешает обращаться к известным именам внутри него при наличии остальных прав.

```bash
mkdir -p "$HOME/kali-course/access"
cd "$HOME/kali-course/access"
(umask 077
 printf '%s\n' 'training data' > private.txt
 mkdir -p private-dir)
chmod 600 private.txt
chmod 700 private-dir
stat -c '%A %a %U:%G %n' private.txt private-dir
namei -l "$PWD/private.txt"
```

При `600` владелец читает и меняет файл. При `700` владелец также может пройти в каталог. `umask` влияет на права создаваемых объектов. Круглые скобки сохраняют исходный `umask` основной оболочки. `namei -l` проверяет каждый компонент пути и помогает при ошибке `Permission denied`.

**Задание.** Выполните `chmod g+r private.txt`, запишите результат `stat` и верните `chmod 600 private.txt`. Объясните разницу между доступом к файлу и доступом через родительские каталоги.

**Самопроверка.** Промежуточное значение `640` само по себе не гарантирует, что член группы сможет пройти весь путь.

## 07. Процессы, службы systemd и журналы

**Результат.** Вы отличите PID от имени службы и соберёте сведения о времени её запуска.

```bash
sleep 120 &
worker=$!
ps -p "$worker" -o pid,ppid,user,stat,etime,cmd
kill -TERM "$worker"
wait "$worker" 2>/dev/null
ps -p "$worker" -o pid,cmd
systemctl list-units --type=service --state=running --no-pager
journalctl -b -n 20 --no-pager
```

`$!` сохраняет PID последней фоновой команды текущей оболочки. Команда `wait` может вернуть ненулевой код после сигнала. `systemctl list-units` показывает загруженные юниты, а `systemctl list-unit-files` - установленные определения, включая выключенные. Для службы из вашего списка используйте `systemctl status ИМЯ.service` и `journalctl -b -u ИМЯ.service --no-pager`. Если журнал ограничен правами, уточните доступ и при необходимости используйте `sudo journalctl` для своей VM.

**Задание.** Возьмите одну работающую службу. Запишите назначение по описанию, состояние, MainPID при наличии и одну связанную запись журнала.

**Самопроверка.** У работающей службы может быть несколько процессов. Процесс `sleep` из упражнения существует самостоятельно.

## 08. Bash, конвейеры и первый отчёт

Конвейер передаёт стандартный вывод слева на стандартный ввод справа. `2>` направляет stderr отдельно. `pipefail` полезен в скриптах, чтобы ошибка ранней команды не потерялась за успешной последней.

```bash
mkdir -p "$HOME/kali-course/bash"
cd "$HOME/kali-course/bash"
cat > events.tsv <<'DATA'
09:00 info service-start
09:01 warn config-changed
09:02 info health-ok
09:03 warn config-changed
09:04 info service-stop
DATA
awk '{print $2}' events.tsv | sort | uniq -c | sort -nr
awk '$2 == "warn" {print $1, $3}' events.tsv > warnings.txt
cat warnings.txt
```

Для первого отчёта сохраните этот скрипт как `summary.sh` и запустите `bash summary.sh events.tsv`.

```bash
#!/usr/bin/env bash
set -euo pipefail

input=${1:-events.tsv}
if [[ ! -r "$input" ]]; then
  printf 'Cannot read: %s\n' "$input" >&2
  exit 1
fi

printf 'UTC: %s\n' "$(date -u +%FT%TZ)"
awk '{print $2}' < "$input" | LC_ALL=C sort | uniq -c | sort -nr
```

Перенаправление `< "$input"` позволяет принимать имя с пробелами и имя, начинающееся с дефиса. Скрипт предполагает одинаковую структуру строк. Если формат входа изменится, сначала определите новые правила разбора.

**Задание.** Добавьте событие `error` и запустите скрипт на копии файла. Проверьте также поведение с отсутствующим файлом через `bash summary.sh missing.tsv` и `echo "$?"`.

**Самопроверка.** В исходном файле 3 `info` и 2 `warn`. Для отсутствующего файла сообщение идёт в stderr, код выхода равен 1.
