# Установка Ubuntu System Updater

## Системные требования

- **ОС**: Ubuntu / Ubuntu Server (любая версия с apt)
- **Права**: root (sudo)
- **Пакетный менеджер**: apt
- **Shell**: bash 4.0+
- **Дополнительно**: git (для клонирования репозитория)

## Способ 1: Установка в систему (рекомендуется)

Этот способ устанавливает программу глобально с командой `aupdate`.

```bash
# Клонируйте репозиторий
git clone https://github.com/Fixcat/UbuntuAutoUpdater.git

# Перейдите в директорию
cd UbuntuAutoUpdater

# Запустите установку
chmod +x install.sh
sudo ./install.sh
```

После установки программа доступна командой:
```bash
sudo aupdate
```

## Способ 2: Быстрая установка (одна команда)

```bash
git clone https://github.com/Fixcat/UbuntuAutoUpdater.git && cd UbuntuAutoUpdater && chmod +x install.sh && sudo ./install.sh
```

## Способ 3: Запуск без установки

Если вы хотите протестировать программу без установки:

```bash
git clone https://github.com/Fixcat/UbuntuAutoUpdater.git
cd UbuntuAutoUpdater
chmod +x system-updater.sh
sudo ./system-updater.sh
```

## Способ 4: Загрузка одного файла

Если у вас нет git:

```bash
# Скачайте скрипт
wget https://raw.githubusercontent.com/Fixcat/UbuntuAutoUpdater/main/system-updater.sh

# Сделайте исполняемым
chmod +x system-updater.sh

# Запустите
sudo ./system-updater.sh
```

Для установки в систему:
```bash
sudo cp system-updater.sh /usr/local/bin/aupdate
sudo chmod +x /usr/local/bin/aupdate
```

## Проверка установки

После установки проверьте работу:

```bash
sudo aupdate
```

Вы должны увидеть:
```
╔════════════════════════════════════════╗
║   Ubuntu System Updater v2.1.0         ║
╚════════════════════════════════════════╝
```

## Что происходит при установке

1. **Проверка прав root** - скрипт проверяет наличие прав администратора
2. **Проверка существующей установки** - если программа уже установлена, предлагает переустановку
3. **Копирование файла** - копирует `system-updater.sh` в `/usr/local/bin/aupdate`
4. **Установка прав** - делает файл исполняемым
5. **Проверка** - проверяет доступность команды `aupdate`

## Расположение файлов

После установки:
- **Программа**: `/usr/local/bin/aupdate`
- **Конфигурация**: `~/.config/aupdate/`
- **Логи**: `~/.config/aupdate/update.log`
- **История**: `~/.config/aupdate/history.log`
- **Резервные копии**: `~/.config/aupdate/backups/`

## Удаление

### Способ 1: Скрипт удаления

```bash
cd UbuntuAutoUpdater
chmod +x uninstall.sh
sudo ./uninstall.sh
```

### Способ 2: Вручную

```bash
sudo rm /usr/local/bin/aupdate
rm -rf ~/.config/aupdate
```

## Устранение проблем при установке

### Ошибка: "Permission denied"

Убедитесь, что используете `sudo`:
```bash
sudo ./install.sh
```

### Ошибка: "command not found: git"

Установите git:
```bash
sudo apt-get update
sudo apt-get install git
```

### Ошибка: "File not found: system-updater.sh"

Убедитесь, что вы находитесь в директории проекта:
```bash
cd UbuntuAutoUpdater
ls -la system-updater.sh
```

### Программа не запускается

Проверьте установку:
```bash
which aupdate
ls -la /usr/local/bin/aupdate
```

Если файл не найден, переустановите:
```bash
sudo ./install.sh
```

## Следующие шаги

После установки:
1. Прочитайте [Быстрый старт](Quick-Start)
2. Изучите [Управление обновлениями](Update-Management)
3. Настройте [Автообновление](Auto-Update)

---

[← Назад на главную](Home) | [Быстрый старт →](Quick-Start)
