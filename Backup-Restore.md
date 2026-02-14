# Резервное копирование и восстановление

Полное руководство по созданию и восстановлению резервных копий списка пакетов.

## 📋 Обзор

Раздел "РЕЗЕРВНОЕ КОПИРОВАНИЕ" (опции 26-27) позволяет сохранять и восстанавливать список установленных пакетов.

| Опция | Функция | Описание |
|-------|---------|----------|
| 26 | Создать резервную копию | Сохранение списка установленных пакетов |
| 27 | Восстановить из копии | Установка пакетов из резервной копии |

---

## Опция 26: Создать резервную копию

### Описание

Создает резервную копию списка всех установленных пакетов в текстовый файл.

### Использование

```bash
sudo aupdate
Выберите действие (0-40): 26
```

### Что происходит

1. **Создание директории** - создает `~/.config/aupdate/` если не существует
2. **Сохранение списка** - выполняет `dpkg --get-selections > packages.list`
3. **Подтверждение** - показывает путь к файлу

### Пример вывода

```
=== Создание резервной копии ===
✓ Резервная копия создана: /home/user/.config/aupdate/packages.list
```

### Что сохраняется

Файл `packages.list` содержит:
```
adduser                    install
apt                        install
bash                       install
coreutils                  install
nginx                      install
python3                    install
...
```

Формат: `имя_пакета    статус`

### Расположение файла

```
~/.config/aupdate/packages.list
```

Полный путь:
```
/home/username/.config/aupdate/packages.list
```

### Размер файла

Обычно:
- **Минимальная система**: 5-10 KB (200-400 пакетов)
- **Стандартная система**: 15-30 KB (600-1200 пакетов)
- **Полная система**: 30-50 KB (1200-2000 пакетов)

### Когда создавать резервную копию

- **Перед обновлением системы** - перед крупными обновлениями
- **Перед установкой нового ПО** - перед экспериментами
- **Регулярно** - раз в месяц для безопасности
- **Перед переустановкой** - перед чистой установкой системы
- **После настройки** - после установки всех нужных программ

### Примеры использования

#### Пример 1: Регулярное резервное копирование

```bash
# Каждый месяц
sudo aupdate
Выберите: 26

✓ Резервная копия создана
```

#### Пример 2: Перед обновлением

```bash
# 1. Создайте резервную копию
sudo aupdate → 26

# 2. Обновите систему
sudo aupdate → 2

# 3. Если проблемы - восстановите
sudo aupdate → 27
```

#### Пример 3: Перед переустановкой

```bash
# 1. Создайте резервную копию
sudo aupdate → 26

# 2. Скопируйте файл на USB/облако
cp ~/.config/aupdate/packages.list ~/backup/

# 3. После переустановки - восстановите
sudo aupdate → 27
```

### Дополнительные резервные копии

#### Копия с датой

```bash
# Создайте копию с датой
cp ~/.config/aupdate/packages.list \
   ~/.config/aupdate/packages-$(date +%Y%m%d).list
```

#### Копия на внешний носитель

```bash
# На USB
cp ~/.config/aupdate/packages.list /media/usb/backup/

# В облако (если настроено)
cp ~/.config/aupdate/packages.list ~/Dropbox/backup/
```

#### Копия с описанием

```bash
# Создайте копию через программу
sudo aupdate → 26

# Добавьте описание
echo "Backup created: $(date)" >> ~/.config/aupdate/packages.list
echo "System: Ubuntu $(lsb_release -rs)" >> ~/.config/aupdate/packages.list
```

---

## Опция 27: Восстановить из копии

### Описание

Восстанавливает пакеты из ранее созданной резервной копии.

### Использование

```bash
sudo aupdate
Выберите действие (0-40): 27
```

### Что происходит

1. **Проверка файла** - проверяет наличие `packages.list`
2. **Установка списка** - выполняет `dpkg --set-selections < packages.list`
3. **Установка пакетов** - выполняет `apt-get dselect-upgrade -y`
4. **Подтверждение** - показывает результат

### Пример вывода

```
=== Восстановление из резервной копии ===
Восстановление пакетов из: /home/user/.config/aupdate/packages.list
✓ Пакеты восстановлены
```

### Процесс восстановления

1. **Чтение списка** - читает файл packages.list
2. **Сравнение** - сравнивает с установленными пакетами
3. **Загрузка** - загружает недостающие пакеты
4. **Установка** - устанавливает пакеты
5. **Настройка** - настраивает пакеты

### Время восстановления

Зависит от количества пакетов и скорости интернета:
- **Несколько пакетов**: 1-5 минут
- **Десятки пакетов**: 5-15 минут
- **Сотни пакетов**: 15-60 минут
- **Полная система**: 1-3 часа

### Когда использовать

- **После переустановки** - восстановление системы
- **На новом компьютере** - перенос конфигурации
- **После проблем** - откат к рабочему состоянию
- **Клонирование системы** - настройка идентичной системы

### Примеры использования

#### Пример 1: Восстановление после переустановки

```bash
# 1. Установите Ubuntu System Updater
git clone https://github.com/Fixcat/UbuntuAutoUpdater.git
cd UbuntuAutoUpdater/ubuntu-system-updater
sudo ./install.sh

# 2. Скопируйте файл резервной копии
cp ~/backup/packages.list ~/.config/aupdate/

# 3. Восстановите пакеты
sudo aupdate
Выберите: 27

✓ Пакеты восстановлены
```

#### Пример 2: Клонирование на другой компьютер

```bash
# На исходном компьютере:
sudo aupdate → 26
scp ~/.config/aupdate/packages.list user@newpc:~/

# На новом компьютере:
mkdir -p ~/.config/aupdate
mv ~/packages.list ~/.config/aupdate/
sudo aupdate → 27
```

#### Пример 3: Откат после проблем

```bash
# Если после установки пакетов возникли проблемы
sudo aupdate
Выберите: 27

# Восстановит состояние из резервной копии
```

### Что НЕ восстанавливается

⚠️ **Важно**: Восстанавливается только список пакетов, НЕ восстанавливается:
- Конфигурационные файлы
- Пользовательские данные
- Настройки программ
- Базы данных
- Домашние директории

### Дополнительное резервное копирование

Для полного резервного копирования используйте:

#### Конфигурационные файлы

```bash
# Резервная копия /etc
sudo tar -czf etc-backup.tar.gz /etc

# Резервная копия домашней директории
tar -czf home-backup.tar.gz ~
```

#### Список репозиториев

```bash
# Сохранить список репозиториев
cp -r /etc/apt/sources.list* ~/backup/
```

#### Список PPA

```bash
# Сохранить PPA
ls /etc/apt/sources.list.d/ > ~/backup/ppa-list.txt
```

---

## Расширенное использование

### Создание полной резервной копии

```bash
#!/bin/bash
# full-backup.sh

BACKUP_DIR=~/backup/$(date +%Y%m%d)
mkdir -p $BACKUP_DIR

# 1. Список пакетов
sudo aupdate → 26
cp ~/.config/aupdate/packages.list $BACKUP_DIR/

# 2. Репозитории
sudo cp -r /etc/apt/sources.list* $BACKUP_DIR/

# 3. Конфигурация
sudo tar -czf $BACKUP_DIR/etc-backup.tar.gz /etc

# 4. Домашняя директория
tar -czf $BACKUP_DIR/home-backup.tar.gz \
    --exclude='.cache' \
    --exclude='.local/share/Trash' \
    ~

echo "Резервная копия создана: $BACKUP_DIR"
```

### Восстановление полной резервной копии

```bash
#!/bin/bash
# full-restore.sh

BACKUP_DIR=~/backup/20240214  # Укажите дату

# 1. Восстановить репозитории
sudo cp -r $BACKUP_DIR/sources.list* /etc/apt/
sudo apt-get update

# 2. Восстановить пакеты
cp $BACKUP_DIR/packages.list ~/.config/aupdate/
sudo aupdate → 27

# 3. Восстановить конфигурацию
sudo tar -xzf $BACKUP_DIR/etc-backup.tar.gz -C /

# 4. Восстановить домашнюю директорию
tar -xzf $BACKUP_DIR/home-backup.tar.gz -C ~

echo "Восстановление завершено"
```

---

## Автоматизация резервного копирования

### Ежедневное резервное копирование

```bash
#!/bin/bash
# daily-backup.sh

# Создать резервную копию
sudo aupdate → 26

# Копировать с датой
cp ~/.config/aupdate/packages.list \
   ~/.config/aupdate/packages-$(date +%Y%m%d).list

# Удалить старые копии (старше 30 дней)
find ~/.config/aupdate/ -name "packages-*.list" -mtime +30 -delete
```

### Добавление в cron

```bash
# Редактировать crontab
crontab -e

# Добавить строку (каждый день в 2:00)
0 2 * * * /path/to/daily-backup.sh
```

### Резервное копирование перед обновлением

Создайте hook для автоматического резервного копирования:

```bash
# Создайте скрипт
cat > ~/.config/aupdate/pre-update-backup.sh << 'EOF'
#!/bin/bash
sudo aupdate → 26
EOF

chmod +x ~/.config/aupdate/pre-update-backup.sh
```

---

## Работа с несколькими резервными копиями

### Создание именованных копий

```bash
# Копия перед обновлением
sudo aupdate → 26
cp ~/.config/aupdate/packages.list \
   ~/.config/aupdate/before-upgrade.list

# Копия после настройки
sudo aupdate → 26
cp ~/.config/aupdate/packages.list \
   ~/.config/aupdate/after-setup.list

# Копия рабочей системы
sudo aupdate → 26
cp ~/.config/aupdate/packages.list \
   ~/.config/aupdate/working-system.list
```

### Восстановление из конкретной копии

```bash
# Выберите нужную копию
cp ~/.config/aupdate/working-system.list \
   ~/.config/aupdate/packages.list

# Восстановите
sudo aupdate → 27
```

### Сравнение резервных копий

```bash
# Сравнить две копии
diff ~/.config/aupdate/before-upgrade.list \
     ~/.config/aupdate/after-upgrade.list

# Показать только добавленные пакеты
diff ~/.config/aupdate/before-upgrade.list \
     ~/.config/aupdate/after-upgrade.list | grep "^>"

# Показать только удаленные пакеты
diff ~/.config/aupdate/before-upgrade.list \
     ~/.config/aupdate/after-upgrade.list | grep "^<"
```

---

## Перенос системы на другой компьютер

### Шаг 1: Подготовка на исходном компьютере

```bash
# 1. Создайте резервную копию
sudo aupdate → 26

# 2. Сохраните репозитории
sudo cp -r /etc/apt/sources.list* ~/backup/

# 3. Сохраните список PPA
ls /etc/apt/sources.list.d/ > ~/backup/ppa-list.txt

# 4. Создайте архив
cd ~
tar -czf system-backup.tar.gz \
    .config/aupdate/packages.list \
    backup/sources.list* \
    backup/ppa-list.txt
```

### Шаг 2: Перенос на новый компьютер

```bash
# Скопируйте архив на новый компьютер
scp system-backup.tar.gz user@newpc:~/

# Или через USB
cp system-backup.tar.gz /media/usb/
```

### Шаг 3: Восстановление на новом компьютере

```bash
# 1. Распакуйте архив
tar -xzf system-backup.tar.gz

# 2. Восстановите репозитории
sudo cp -r backup/sources.list* /etc/apt/
sudo apt-get update

# 3. Установите Ubuntu System Updater
git clone https://github.com/Fixcat/UbuntuAutoUpdater.git
cd UbuntuAutoUpdater/ubuntu-system-updater
sudo ./install.sh

# 4. Восстановите пакеты
sudo aupdate → 27
```

---

## Выборочное восстановление

### Восстановление только определенных пакетов

```bash
# 1. Посмотрите список пакетов
cat ~/.config/aupdate/packages.list

# 2. Создайте список нужных пакетов
grep "nginx\|mysql\|php" ~/.config/aupdate/packages.list > selected.list

# 3. Установите выборочно
while read package status; do
    sudo apt-get install -y $package
done < selected.list
```

### Исключение определенных пакетов

```bash
# Создайте копию без ненужных пакетов
grep -v "game\|steam\|wine" ~/.config/aupdate/packages.list > minimal.list

# Используйте для восстановления
cp minimal.list ~/.config/aupdate/packages.list
sudo aupdate → 27
```

---

## Резервное копирование на сервере

### Автоматическое резервное копирование

```bash
#!/bin/bash
# server-backup.sh

BACKUP_DIR=/var/backups/packages
DATE=$(date +%Y%m%d-%H%M%S)

# Создать директорию
mkdir -p $BACKUP_DIR

# Создать резервную копию
dpkg --get-selections > $BACKUP_DIR/packages-$DATE.list

# Сохранить только последние 30 копий
ls -t $BACKUP_DIR/packages-*.list | tail -n +31 | xargs rm -f

# Логирование
echo "[$DATE] Backup created" >> $BACKUP_DIR/backup.log
```

### Добавление в cron (для сервера)

```bash
# Редактировать root crontab
sudo crontab -e

# Ежедневное резервное копирование в 3:00
0 3 * * * /usr/local/bin/server-backup.sh
```

---

## Проверка резервной копии

### Проверка целостности

```bash
# Проверить существование файла
ls -lh ~/.config/aupdate/packages.list

# Проверить содержимое
head ~/.config/aupdate/packages.list

# Подсчитать количество пакетов
wc -l ~/.config/aupdate/packages.list

# Проверить формат
awk '{print $2}' ~/.config/aupdate/packages.list | sort -u
```

### Проверка перед восстановлением

```bash
# 1. Проверьте размер файла
ls -lh ~/.config/aupdate/packages.list

# 2. Проверьте количество пакетов
wc -l ~/.config/aupdate/packages.list

# 3. Проверьте формат
head -5 ~/.config/aupdate/packages.list

# 4. Если всё ОК - восстанавливайте
sudo aupdate → 27
```

---

## Устранение проблем

### Проблема 1: Файл резервной копии не найден

**Симптомы**:
```
Файл резервной копии не найден
```

**Решение**:
```bash
# Создайте новую резервную копию
sudo aupdate → 26

# Или скопируйте существующую
cp ~/backup/packages.list ~/.config/aupdate/
```

### Проблема 2: Ошибки при восстановлении

**Симптомы**:
```
Unable to locate package package-name
```

**Решение**:
```bash
# 1. Обновите списки пакетов
sudo aupdate → 1

# 2. Проверьте репозитории
sudo aupdate → 22

# 3. Попробуйте снова
sudo aupdate → 27
```

### Проблема 3: Недостаточно места

**Симптомы**:
```
No space left on device
```

**Решение**:
```bash
# 1. Очистите систему
sudo aupdate → 11

# 2. Проверьте место
df -h

# 3. Попробуйте снова
sudo aupdate → 27
```

### Проблема 4: Конфликты зависимостей

**Симптомы**:
```
The following packages have unmet dependencies
```

**Решение**:
```bash
# 1. Исправьте зависимости
sudo aupdate → 12

# 2. Попробуйте снова
sudo aupdate → 27
```

---

## Лучшие практики

### Регулярность резервного копирования

- **Ежедневно**: Для критичных серверов
- **Еженедельно**: Для рабочих станций
- **Ежемесячно**: Для домашних компьютеров
- **Перед изменениями**: Всегда перед крупными изменениями

### Хранение резервных копий

- **Локально**: `~/.config/aupdate/`
- **Внешний носитель**: USB, внешний HDD
- **Облако**: Dropbox, Google Drive, OneDrive
- **Сетевое хранилище**: NAS, сервер
- **Несколько мест**: Правило 3-2-1 (3 копии, 2 носителя, 1 удаленно)

### Проверка резервных копий

- Регулярно проверяйте целостность
- Тестируйте восстановление
- Документируйте процесс
- Обновляйте резервные копии

### Безопасность

- Храните резервные копии в безопасном месте
- Шифруйте чувствительные данные
- Ограничьте доступ к резервным копиям
- Регулярно проверяйте доступность

---

## Полезные команды

### Работа с резервными копиями

```bash
# Создать резервную копию
dpkg --get-selections > packages.list

# Восстановить из резервной копии
sudo dpkg --set-selections < packages.list
sudo apt-get dselect-upgrade -y

# Посмотреть содержимое
cat packages.list

# Подсчитать пакеты
wc -l packages.list

# Найти пакет в резервной копии
grep package-name packages.list
```

### Сравнение систем

```bash
# Сравнить установленные пакеты
dpkg --get-selections > current.list
diff backup.list current.list

# Найти новые пакеты
comm -13 backup.list current.list

# Найти удаленные пакеты
comm -23 backup.list current.list
```

---

## Интеграция с другими инструментами

### Использование с rsync

```bash
# Синхронизация резервных копий
rsync -avz ~/.config/aupdate/ user@backup-server:~/backups/
```

### Использование с Git

```bash
# Версионирование резервных копий
cd ~/.config/aupdate
git init
git add packages.list
git commit -m "Backup $(date +%Y%m%d)"
```

### Использование с облачными сервисами

```bash
# Загрузка в Dropbox
cp ~/.config/aupdate/packages.list ~/Dropbox/backups/

# Загрузка через rclone
rclone copy ~/.config/aupdate/packages.list remote:backups/
```

---

[← Package Management](Package-Management) | [Назад на главную](Home)
