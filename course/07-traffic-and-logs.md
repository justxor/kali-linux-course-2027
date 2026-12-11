# Модуль 7. Анализ PCAP через TShark, журналы JSON и временные шкалы

[Программа курса](../README.md) · [Предыдущий модуль](06-system-hardening.md) · [Следующий модуль](08-defensive-projects.md)

Понадобятся дамп собственного HTTP-трафика из урока 11, `tshark`, `jq` и Python 3. В этом модуле вы превратите дамп и журналы в две проверяемые таблицы. Для проверки на известных данных есть готовый набор событий.

## 25. TShark: от PCAP к таблице запросов

**Результат.** Вы экспортируете только поля, нужные для расследования. Тела HTTP-запросов, cookies и заголовки авторизации для упражнения не требуются.

```bash
mkdir -p "$HOME/kali-course/analysis"
cd "$HOME/kali-course/analysis"
export LC_ALL=C
pcap="$HOME/kali-course/pcap/http-local.pcap"
tshark -r "$pcap" -d tcp.port==8000,http \
  -Y 'http.request || http.response' -T fields \
  -E header=y -E separator=, -E quote=d -E occurrence=f \
  -e frame.number -e frame.time_epoch -e tcp.stream \
  -e http.request.method -e http.response.code > http-frames.csv
head -n 10 http-frames.csv
```

`-d` явно связывает учебный порт с HTTP-диссектором. `-Y` применяет фильтр отображения к уже записанному дампу. `tcp.stream` связывает кадры внутри текущего файла. Идентификатор потока имеет смысл вместе с именем или хэшем дампа. Пустой столбец метода у обычного ответа ожидаем.

Посчитайте только ответы. Для файлов CSV используйте полноценный CSV-парсер, который учитывает кавычки. Следующую команду запускайте из каталога с экспортом.

```bash
python3 - <<'PY'
import csv
from collections import Counter

with open("http-frames.csv", newline="", encoding="utf-8") as data:
    rows = csv.DictReader(data)
    statuses = Counter(
        row["http.response.code"]
        for row in rows
        if row["http.response.code"]
    )

for status, count in sorted(statuses.items()):
    print(f"{status}: {count}")
PY
```

**Задание.** Найдите номера кадров с `200` и `404` и запишите номера их потоков. Если записали два запроса из урока 11, каждый код должен встретиться один раз. Если при захвате повторяли запросы, объясните счётчики по записи.

**Самопроверка.** Пакеты без HTTP-полей отсекаются фильтром. Таблица сохраняет связь с исходником по номеру кадра и имени дампа.

[Справка TShark](https://www.wireshark.org/docs/man-pages/tshark.html)

## 26. Journald в JSON и нормализация данных через jq

Создайте две записи с уникальной меткой. Здесь `journalctl -o json` выводит отдельный JSON-объект на строку. В сохранённой копии остаются время, загрузка, машина, источник и текст.

```bash
mkdir -p "$HOME/kali-course/analysis"
cd "$HOME/kali-course/analysis"
tag="kali-json-$(date -u +%Y%m%dT%H%M%S)-$$"
logger -t "$tag" 'event=config_loaded'
logger -t "$tag" 'event=health_ok'
journalctl -b -t "$tag" -o json --no-pager > journal.jsonl
jq -c '{
  timestamp_us: .__REALTIME_TIMESTAMP,
  monotonic_us: .__MONOTONIC_TIMESTAMP,
  boot: ._BOOT_ID,
  machine: ._MACHINE_ID,
  source: .SYSLOG_IDENTIFIER,
  message: .MESSAGE
}' journal.jsonl > normalized.jsonl
cat normalized.jsonl
```

Если файл пуст, подождите несколько секунд и повторите экспорт для той же метки. Если доступ ограничен, повторите только команду `journalctl` через `sudo`. `__REALTIME_TIMESTAMP` отражает время в микросекундах с начала эпохи. Монотонное время удобно для порядка событий внутри одной загрузки. Для сравнения монотонных значений сначала сверяйте идентификаторы машины и загрузки. Если поле отсутствует, `jq` выдаёт `null`. Укажите в отчёте, насколько это ограничивает выводы.

**Задание.** Добавьте третью запись с `event=service_stop` и найдите её фильтром `jq -c 'select(.message == "event=service_stop")' normalized.jsonl` после повторного экспорта и нормализации.

**Самопроверка.** Структурированные поля пригодны для точного поиска, а текст `MESSAGE` остаётся сообщением источника. Он может содержать любые внесённые приложением данные.

## 27. Время в журналах: UTC, смещение и погрешность

Одинаковое местное время может обозначать разные моменты. Значение `14:00:01+03:00` приходится на `11:00:01Z`. Сначала сохраняйте исходную метку, затем переводите её в UTC. Отсутствующую зону помечайте как неизвестную, пока не установите контекст источника.

Сохраните эти события в файл. Адреса и данные учебные.

```bash
mkdir -p "$HOME/kali-course/analysis"
cd "$HOME/kali-course/analysis"
cat > training-events.csv <<'CSV'
id,timestamp,source,event
evt-01,2027-01-19T14:00:01+03:00,app,service_started
evt-02,2027-01-19T11:00:03Z,pcap,http_200
evt-03,2027-01-19T06:00:04-05:00,audit,config_changed
evt-04,2027-01-19T11:00:06Z,pcap,http_404
evt-05,2027-01-19T11:00:03Z,journal,health_ok
evt-06,2027-01-19T11:00:00,handwritten,uncertain_time
CSV
```

Одинаковые нормализованные метки `evt-02` и `evt-05` не дают порядка с точностью до секунды. Смещение часового пояса и ошибка часов тоже разные вещи. Даже две метки в UTC могут неточно отражать порядок, если устройства расходятся по времени. Отдельно выпишите точность источников и возможную ошибку.

**Задание.** Вручную приведите первые пять строк к UTC. Укажите ровно одну строку, которую придётся отложить. Объясните, достаточно ли двух секунд между событиями для вывода о причинной связи.

**Самопроверка.** `evt-01` приходится на `11:00:01Z`, `evt-03` на `11:00:04Z`. У `evt-06` зона отсутствует.

## 28. Воспроизводимая временная шкала на Python

Сохраните как `timeline.py`. Скрипт выводит нормализованный CSV в stdout, а некорректные строки отправляет в stderr. Если есть исключённые строки, возвращается код `2`. Сохранённый результат в этом случае представляет частичную выборку.

```python
import csv
import sys
from datetime import datetime, timezone
from pathlib import Path


def main(path: Path) -> int:
    events = []
    rejected = 0

    with path.open(newline="", encoding="utf-8") as source:
        reader = csv.DictReader(source)
        required = {"id", "timestamp", "source", "event"}
        if not required.issubset(reader.fieldnames or []):
            print("CSV header must contain id, timestamp, source, event", file=sys.stderr)
            return 2

        for line, row in enumerate(reader, start=2):
            try:
                if any(not row[field] for field in required):
                    raise ValueError("required field is empty")
                original = row["timestamp"]
                instant = datetime.fromisoformat(original)
                if instant.utcoffset() is None:
                    raise ValueError("time zone is missing")

                events.append((instant.astimezone(timezone.utc), line, row))
            except ValueError as error:
                print(f"line {line}: {error}", file=sys.stderr)
                rejected += 1

    writer = csv.writer(sys.stdout)
    writer.writerow(["utc", "id", "source", "event", "original_timestamp"])
    for instant, _, row in sorted(events):
        writer.writerow([
            instant.isoformat().replace("+00:00", "Z"),
            row["id"],
            row["source"],
            row["event"],
            row["timestamp"],
        ])

    return 2 if rejected else 0


if __name__ == "__main__":
    if len(sys.argv) != 2:
        raise SystemExit("usage: python3 timeline.py input.csv")
    raise SystemExit(main(Path(sys.argv[1])))
```

```bash
python3 timeline.py training-events.csv > timeline.csv 2> rejected.txt
printf 'exit=%s\n' "$?"
cat rejected.txt
cat timeline.csv
```

Ожидаются пять событий, один отказ и код `2`. При одинаковой метке скрипт сохраняет порядок строк входного CSV. Это правило стабилизирует вывод при повторных запусках.

**Задание.** Повторите с неверным значением даты и затем с корректной зоной для шестой строки. Проверьте код выхода, количество строк и сохранение оригинальной метки. В отчёте пометьте одинаковые времена как события с неопределённым относительным порядком.

[Дальше - практические проекты по защите и расследованию](08-defensive-projects.md)
