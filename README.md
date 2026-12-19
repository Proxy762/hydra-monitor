# Hydra Monitor

Лёгкая система мониторинга VPS-узлов с веб-панелью, историей проверок в SQLite и управлением серверами прямо из браузера.

## Возможности
- **Проверки каждые 60 секунд:** DNS, ICMP (задержка и потери пакетов) и TCP-доступность SSH.
- **Веб-дашборд:** сводка по узлам, текущие задержки и графики за последние 60 измерений.
- **Управление узлами:** добавление, редактирование и удаление серверов через веб-интерфейс (`nodes.json` сохраняется при обновлении).
- **Хранение истории:** база SQLite с автоматической очисткой записей старше 30 дней.

## Требования
- Debian / Ubuntu (с `apt-get`)
- Права `root` для установки
- `systemd`

## Установка
```bash
curl -fsSL [https://raw.githubusercontent.com/Proxy762/hydra-monitor/main/install-hydra-monitor.sh](https://raw.githubusercontent.com/Proxy762/hydra-monitor/main/install-hydra-monitor.sh) | sudo bash
