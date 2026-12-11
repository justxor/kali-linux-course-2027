# Модуль 6. Защита Kali Linux: nftables, systemd и проверка пакетов

[Программа курса](../README.md) · [Предыдущий модуль](05-incident-response.md) · [Следующий модуль](07-traffic-and-logs.md)

Понадобится Kali VM из модуля 1. К концу модуля у вас будет проверенный пакетный инвентарь, правило для фильтрации локального трафика и отчёт по настройкам systemd. Правила межсетевого экрана применяются в отдельном сетевом пространстве Kali VM.

## 21. nftables: проверяем правило в отдельной сети

**Результат.** Вы различите правила фильтрации, счётчики и политику цепочки.

В nftables таблица группирует цепочки. Базовая цепочка подключается к точке обработки пакетов. `input` относится к входящим пакетам, адресованным локальной системе. Порядок правил важен: в примере более конкретное правило идёт до общего разрешения loopback.

Внутри Kali установите недостающие `nftables`, `iproute2`, `curl` и `python3` из её официального репозитория. Создайте рабочий каталог и сохраните правило.

```bash
mkdir -p "$HOME/kali-course/firewall"
cd "$HOME/kali-course/firewall"
cat > lab.nft <<'RULES'
table inet kali_course {
    chain input {
        type filter hook input priority filter; policy drop;
        iifname "lo" tcp dport 8081 counter reject with tcp reset
        iifname "lo" counter accept
    }
}
RULES
sudo unshare --net bash
```

Последняя команда открывает оболочку в новом сетевом пространстве. В ней исходные интерфейсы гостевой VM недоступны. Убедитесь по `ip -br link`, что показан только `lo`. Затем запустите два сервера с учебной строкой. `nft -c -f` проверяет набор правил, `nft -f` применяет его.

```bash
ip -br link
ip link set lo up
mkdir -p www
printf '%s\n' 'Kali nftables lab' > www/index.html
python3 -m http.server --bind 127.0.0.1 --directory www 8080 >lab-8080.log 2>&1 &
server_a=$!
python3 -m http.server --bind 127.0.0.1 --directory www 8081 >lab-8081.log 2>&1 &
server_b=$!
trap 'kill "$server_a" "$server_b" 2>/dev/null || true' EXIT
curl --noproxy '*' --retry 3 --retry-connrefused --retry-delay 1 --fail http://127.0.0.1:8080/
curl --noproxy '*' --retry 3 --retry-connrefused --retry-delay 1 --fail http://127.0.0.1:8081/
nft -c -f lab.nft
nft -f lab.nft
curl --noproxy '*' --max-time 3 --fail http://127.0.0.1:8080/
curl --noproxy '*' --max-time 3 --fail http://127.0.0.1:8081/
nft list chain inet kali_course input
```

Запишите результаты и выполните `exit`. Сработает `trap`, серверы остановятся и временное пространство исчезнет. Если `unshare` сообщает `Operation not permitted`, используйте обычную Kali VM с работающей поддержкой сетевых пространств.

**Задание.** Повторите упражнение и в новом пространстве поставьте общее `accept` перед `reject`. Сравните открытие двух адресов и счётчики.

**Самопроверка.** В исходном варианте до применения правил работают оба порта, после - только `8080`. Счётчик правила `reject` растёт при новом соединении к `8081`. При перестановке общее разрешение срабатывает раньше.

[Документация nftables](https://wiki.nftables.org/wiki-nftables/index.php/Atomic_rule_replacement)

## 22. systemd: аудит службы и проверка конфигурации

**Результат.** Вы проверите, какие ограничения применены к службе, и разберёте причины их выбора.

На Kali VM с systemd выберите существующий юнит из списка и подставьте его точное имя в переменную `unit`. Имя `cron.service` годится, если служба есть в вашей системе. Вывод служебных путей и параметров сохраняйте локально.

```bash
systemctl list-units --type=service --state=running --no-pager
unit=cron.service
systemctl cat "$unit"
systemctl show "$unit" \
  -p FragmentPath -p DropInPaths -p User -p NoNewPrivileges \
  -p ProtectSystem -p ProtectHome -p PrivateTmp
systemd-analyze security "$unit"
```

`systemctl cat` показывает основной файл и дополнения, а `systemctl show` позволяет прочитать свойства, загруженные менеджером. Пустое `User=` у системного юнита обычно означает запуск от root. `systemd-analyze security` оценивает используемые механизмы изоляции systemd. Общая оценка зависит от модели проверки и назначения службы.

Теперь создайте собственный учебный юнит и проверьте его синтаксис. Файл размещается в домашнем каталоге. Практика не добавляет службу в систему.

```bash
mkdir -p "$HOME/kali-course/systemd"
cd "$HOME/kali-course/systemd"
cat > kali-course-demo.service <<'UNIT'
[Unit]
Description=Kali Linux defensive training

[Service]
Type=oneshot
ExecStart=/usr/bin/printf "Kali training service\n"
DynamicUser=yes
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
UNIT
systemd-analyze verify ./kali-course-demo.service
```

`DynamicUser=yes` позволяет менеджеру выдать службе временную учётную запись. `ProtectHome=yes` закрывает доступ к домашним каталогам. `ProtectSystem=strict` ограничивает запись в файловую систему, с предусмотренными systemd исключениями. Для службы с данными сначала определите необходимые каталоги, затем выбирайте ограничения.

**Задание.** Сделайте копию юнита и уберите строку `ExecStart`. Сравните результаты `verify`. Укажите, чем проверка конфигурации отличается от запуска с реальным окружением.

**Самопроверка.** Валидный юнит проходит статическую проверку. Юнит без команды запуска и без подходящей альтернативной конфигурации должен получить ошибку.

[Справочник systemd.exec](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html)

## 23. Доверие к SSH: отпечатки, known_hosts и ротация

SSH использует ключ хоста для установления его личности. Пользовательский ключ решает другую задачу - подтверждает личность клиента. При ротации новый отпечаток следует сверять по независимому доверенному каналу, например по консоли вашей VM.

Упражнение полностью офлайн. Вы создадите два временных ключа для вымышленного хоста и проверите отдельный файл `known_hosts`.

```bash
lab=$(mktemp -d)
cd "$lab"
umask 077
ssh-keygen -q -t ed25519 -N '' -f host-old
ssh-keygen -q -t ed25519 -N '' -f host-new
ssh-keygen -lf host-old.pub
ssh-keygen -lf host-new.pub
awk '{print "lab.example " $1 " " $2}' host-old.pub > known_hosts
ssh-keygen -F lab.example -f known_hosts
ssh-keygen -R lab.example -f known_hosts
awk '{print "lab.example " $1 " " $2}' host-new.pub >> known_hosts
ssh-keygen -F lab.example -f known_hosts
```

Результат `-F` показывает, какая запись закреплена в указанном файле. Опция `-R` в примере меняет только отдельный файл из `mktemp`. Для реального уведомления об изменении ключа сначала фиксируют имя и порт, уточняют запланированную ротацию и проверяют новый отпечаток. Ключи упражнения не используются вне практики.

**Задание.** Запишите два отпечатка и опишите, какую информацию запросили бы у администратора перед обновлением реальной записи. Для нестандартного порта определите, чем будет отличаться формат имени в `known_hosts`.

**Самопроверка.** Отпечатки различаются. Для адреса с нестандартным портом запись имеет вид `[lab.example]:2222`.

## 24. Пакетный аудит: инвентарь, источник и владельцы файлов

`dpkg-query` читает базу установленных пакетов. `apt-cache policy` показывает установленную и выбранную версии и источники, доступные по локальным индексам APT. `dpkg -S` ищет путь в пакетной базе. Такие проверки полезны при изменении образа VM и после обновлений.

```bash
mkdir -p "$HOME/kali-course/inventory"
cd "$HOME/kali-course/inventory"
LC_ALL=C dpkg-query -W -f='${binary:Package}\t${Version}\t${db:Status-Status}\n' |
  awk -F '\t' '$3 == "installed" {print $1 "\t" $2}' |
  LC_ALL=C sort > packages.tsv
date -u +%FT%TZ > observed-at.txt
apt-cache policy curl
dpkg -S /usr/bin/curl
head -n 10 packages.tsv
wc -l packages.tsv
```

Если `curl` отсутствует, повторите с установленным инструментом и его фактическим путём. После следующего штатного обновления сохраните инвентарь под другим именем и сравните через `diff -u`. Чтобы понять происхождение новой версии, сопоставьте результат с источниками APT и журналом обновления.

**Задание.** Для трёх инструментов запишите пакет, установленную версию и версию-кандидат. Если версии совпадают, поясните, что можно и чего нельзя заключить из этого результата.

**Самопроверка.** Совпадение версий означает, что APT по имеющимся индексам выбирает ту же версию. Привязка файла к пакету в базе не доказывает, что байты файла остались неизменными.

[Дальше - анализ PCAP и структурированных логов](07-traffic-and-logs.md)
