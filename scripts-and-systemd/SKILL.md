---
name: scripts-and-systemd
description: Написание надёжных Bash/Python скриптов и оформление фоновых служб через systemd-юниты и таймеры. Используй при создании или доработке скриптов автоматизации, демонов, воркеров и cron-задач на Linux.
---

# Стандарты скриптов и systemd-сервисов

1. **Безопасный каркас Bash-скриптов:** Каждый bash-скрипт начинай с `#!/usr/bin/env bash` и `set -euo pipefail`. Все переменные бери в двойные кавычки (`"$VAR"`), перед запуском проверяй наличие нужных утилит (`command -v curl >/dev/null || exit 1`).
2. **Логирование вместо молчания:** В скриптах пиши важные события и ошибки в системный журнал через `logger -t <имя-скрипта> "сообщение"` или в стандартный вывод, чтобы их было видно через `journalctl`.
3. **Оформление через systemd вместо костылей в nohup/cron:** Для постоянных фоновых задач создавай юнит в `/etc/systemd/system/<name>.service` с обязательными параметрами устойчивости в секции `[Service]`:
   - `Restart=on-failure`
   - `RestartSec=5`
   - `StartLimitIntervalSec=60`
   - `StartLimitBurst=5`
4. **Активация и проверка:** После создания или правки юнита всегда выполняй `systemctl daemon-reload`, проверяй конфигурацию (`systemd-analyze verify /etc/systemd/system/<name>.service`), запускай через `systemctl enable --now <name>` и подтверждай статус командой `systemctl status <name> --no-pager -n 20`.
