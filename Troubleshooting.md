# Устранение проблем

Руководство по решению типичных проблем с Ubuntu System Updater.

## 🔍 Диагностика

Перед решением проблемы запустите диагностику:

```bash
cd UbuntuAutoUpdater
chmod +x check-version.sh
./check-version.sh
```

Это покажет:
- Установленную версию
- Наличие новых функций
- Размер файла
- Статус установки

---

## Проблемы с установкой

### Программа не устанавливается

**Симптомы**: Ошибка при запуске `install.sh`

**Решение**:
```bash
# 1. Проверьте права
ls -la install.sh

# 2. Сделайте исполняемым
chmod +x install.sh

# 3. Запустите с sudo
sudo ./install.sh
```

### Ошибка: "Permission denied"

**Причина**: Недостаточно прав

**Решение**:
```bash
sudo ./install.sh
```

### Ошибка: "File not found: system-updater.sh"

**Причина**: Вы не в директории проекта

**Решение**:
```bash
cd UbuntuAutoUpdater
ls -la system-updater.sh
sudo ./install.sh
```

### Ошибка: "command not found: git"

**Причина**: Git не установлен

**Решение**:
```bash
sudo apt-get update
sudo apt-get install git
```

---

## Проблемы с запуском

### Команда aupdate не найдена

**Симптомы**: `bash: aupdate: command not found`

**Диагностика**:
```bash
which aupdate
ls -la /usr/local/bin/aupdate
```

**Решение 1**: Переустановка
```bash
cd UbuntuAutoUpdater
sudo ./install.sh
```

**Решение 2**: Ручная установка
```bash
sudo cp system-updater.sh /usr/local/bin/aupdate
sudo chmod +x /usr/local/bin/aupdate
```

### Программа не запускается

**Симптомы**: Ошибка при запуске `sudo aupdate`

**Диагностика**:
```bash
head -5 /usr/local/bin/aupdate
```

**Решение**:
```bash
# Проверьте права
sudo chmod +x /usr/local/bin/aupdate

# Проверьте синтаксис
bash -n /usr/local/bin/aupdate
```

### Ошибка: "This script requires root"

**Причина**: Запуск без sudo

**Решение**:
```bash
sudo aupdate
```

---

## Проблемы с обновлением

### Новые функции не появились

**Симптомы**: После обновления нет опций 37-40

**Диагностика**:
```bash
head -10 /usr/local/bin/aupdate | grep VERSION
```

Должно быть: `VERSION="2.1.0"`

**Решение**: Принудительное обновление
```bash
cd UbuntuAutoUpdater
chmod +x force-update.sh
sudo ./force-update.sh
```

### Обновление не устанавливается

**Симптомы**: `update.sh` не обновляет программу

**Решение**:
```bash
# 1. Удалите старую версию
sudo rm /usr/local/bin/aupdate

# 2. Проверьте версию в файле
head -10 system-updater.sh | grep VERSION

# 3. Установите заново
sudo ./install.sh
```

### Версия не изменилась

**Диагностика**:
```bash
# Проверьте локальный файл
grep "^VERSION=" system-updater.sh

# Проверьте установленный файл
grep "^VERSION=" /usr/local/bin/aupdate
```

**Решение**:
```bash
# Скачайте последнюю версию
cd ..
rm -rf UbuntuAutoUpdater
git clone https://github.com/Fixcat/UbuntuAutoUpdater.git
cd UbuntuAutoUpdater
sudo ./install.sh
```

---

## Проблемы с автообновлением

### Автообновление не работает

**Симптомы**: Система не обновляется автоматически

**Диагностика**:
```bash
# 1. Проверьте статус
sudo aupdate
Выберите: 39

# 2. Проверьте cron
crontab -l | grep aupdate

# 3. Проверьте логи
tail ~/.config/aupdate/auto_update.log
```

**Решение 1**: Переустановка
```bash
sudo aupdate
Выберите: 38  # Отключить
Выберите: 37  # Настроить заново
```

**Решение 2**: Ручная проверка
```bash
# Запустите скрипт вручную
sudo ~/.config/aupdate/auto_update_cron
```

### Cron задача не создается

**Диагностика**:
```bash
crontab -l
```

**Решение**:
```bash
# Создайте crontab вручную
crontab -e

# Добавьте строку:
0 */6 * * * /home/YOUR_USER/.config/aupdate/auto_update_cron # aupdate-auto
```

### Логи автообновления пустые

**Причина**: Скрипт не выполняется

**Решение**:
```bash
# Проверьте права
ls -la ~/.config/aupdate/auto_update_cron

# Сделайте исполняемым
chmod +x ~/.config/aupdate/auto_update_cron

# Запустите вручную
sudo ~/.config/aupdate/auto_update_cron
```

---

## Проблемы с пакетами

### Ошибка: "Unable to locate package"

**Причина**: Пакет не найден в репозиториях

**Решение**:
```bash
# 1. Обновите список пакетов
sudo apt-get update

# 2. Проверьте имя пакета
apt-cache search package-name

# 3. Проверьте репозитории
sudo aupdate → 22
```

### Ошибка: "Broken packages"

**Решение**:
```bash
sudo aupdate
Выберите: 12  # Исправить зависимости
```

Или вручную:
```bash
sudo apt-get install -f
sudo dpkg --configure -a
```

### Пакет не обновляется

**Причина**: Пакет удержан (hold)

**Диагностика**:
```bash
sudo aupdate
Выберите: 30  # Показать удерживаемые
```

**Решение**:
```bash
sudo aupdate
Выберите: 29  # Снять удержание
Введите имя пакета: package-name
```

---

## Проблемы с интернетом

### Ошибка: "No internet connection"

**Диагностика**:
```bash
ping -c 3 8.8.8.8
ping -c 3 google.com
```

**Решение**:
```bash
# Проверьте сетевое подключение
ip addr show

# Перезапустите сеть
sudo systemctl restart networking
```

### Медленное обновление

**Причина**: Медленные репозитории

**Решение**:
```bash
# Проверьте скорость
sudo aupdate
Выберите: 34  # Тест скорости

# Смените зеркало
sudo software-properties-gtk  # GUI
# или
sudo nano /etc/apt/sources.list
```

---

## Проблемы с логами

### Логи не создаются

**Диагностика**:
```bash
ls -la ~/.config/aupdate/
```

**Решение**:
```bash
# Создайте директорию
mkdir -p ~/.config/aupdate

# Создайте файлы логов
touch ~/.config/aupdate/update.log
touch ~/.config/aupdate/history.log
```

### Логи слишком большие

**Решение**:
```bash
# Очистите логи через программу
sudo aupdate
Выберите: 36

# Или вручную
> ~/.config/aupdate/update.log
> ~/.config/aupdate/history.log
```

### Не могу прочитать логи

**Решение**:
```bash
# Проверьте права
ls -la ~/.config/aupdate/update.log

# Измените права
chmod 644 ~/.config/aupdate/update.log

# Прочитайте
cat ~/.config/aupdate/update.log
```

---

## Проблемы с производительностью

### Программа работает медленно

**Причина**: Медленное интернет-соединение или большое количество пакетов

**Решение**:
```bash
# Очистите кэш
sudo aupdate
Выберите: 11

# Проверьте скорость интернета
sudo aupdate
Выберите: 34
```

### Обновление зависло

**Решение**:
```bash
# Прервите операцию
Ctrl+C

# Проверьте процессы apt
ps aux | grep apt

# Убейте зависшие процессы
sudo killall apt-get

# Исправьте dpkg
sudo dpkg --configure -a
```

---

## Проблемы с резервным копированием

### Не могу создать резервную копию

**Диагностика**:
```bash
ls -la ~/.config/aupdate/backups/
```

**Решение**:
```bash
# Создайте директорию
mkdir -p ~/.config/aupdate/backups

# Проверьте права
chmod 755 ~/.config/aupdate/backups
```

### Не могу восстановить из резервной копии

**Диагностика**:
```bash
ls -la ~/.config/aupdate/backups/
```

**Решение**:
```bash
# Проверьте файл
cat ~/.config/aupdate/backups/packages_*.txt

# Восстановите вручную
sudo dpkg --set-selections < ~/.config/aupdate/backups/packages_*.txt
sudo apt-get dselect-upgrade
```

---

## Критические ошибки

### Система не загружается после обновления

**Решение**:
1. Загрузитесь в recovery mode
2. Выберите "Drop to root shell prompt"
3. Выполните:
```bash
apt-get update
apt-get install -f
dpkg --configure -a
```

### Все пакеты удалены

**Решение**:
```bash
# Восстановите из резервной копии
sudo dpkg --set-selections < ~/.config/aupdate/backups/packages_*.txt
sudo apt-get dselect-upgrade
```

### Ядро не загружается

**Решение**:
1. Загрузитесь со старым ядром (выберите в GRUB)
2. Удалите проблемное ядро:
```bash
sudo apt-get remove linux-image-X.X.X-XX
```
3. Установите стабильное ядро

---

## Получение помощи

### Сбор информации для отчета

```bash
# Версия программы
head -10 /usr/local/bin/aupdate | grep VERSION

# Версия системы
lsb_release -a

# Логи
tail -50 ~/.config/aupdate/update.log

# Статус apt
sudo apt-get update
sudo apt-get check
```

### Где получить помощь

1. **Wiki**: Проверьте [FAQ](FAQ)
2. **GitHub Issues**: https://github.com/Fixcat/UbuntuAutoUpdater/issues
3. **GitHub Discussions**: https://github.com/Fixcat/UbuntuAutoUpdater/discussions

### Создание отчета об ошибке

Включите в отчет:
- Версию программы
- Версию Ubuntu
- Описание проблемы
- Шаги для воспроизведения
- Логи (если есть)
- Вывод команд диагностики

---

## Полезные команды

### Диагностика системы

```bash
# Проверка apt
sudo apt-get check

# Проверка dpkg
sudo dpkg --audit

# Проверка дискового пространства
df -h

# Проверка памяти
free -h

# Проверка процессов
ps aux | grep apt
```

### Очистка системы

```bash
# Полная очистка
sudo apt-get autoremove
sudo apt-get autoclean
sudo apt-get clean

# Исправление пакетов
sudo apt-get install -f
sudo dpkg --configure -a
```

### Сброс apt

```bash
# Удалите lock файлы
sudo rm /var/lib/apt/lists/lock
sudo rm /var/cache/apt/archives/lock
sudo rm /var/lib/dpkg/lock*

# Обновите
sudo apt-get update
```

---

[← FAQ](FAQ) | [Назад на главную](Home)
