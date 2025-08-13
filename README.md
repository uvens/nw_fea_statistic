# 🚢 NW FEA Statistic

## 📋 Описание проекта

Сервис для автоматической обработки и анализа статистических данных из Excel файлов. Система предназначена для парсинга данных о перевозках NW (North-West) и FEA (Far East Asia) направлений, их преобразования в формат JSON и интеграции с базой данных ClickHouse.

## ⚡ Функциональность

- 📁 **Автоматический мониторинг файлов**: Отслеживание новых Excel файлов в указанной директории
- 🔍 **Парсинг данных**: Извлечение статистических данных из Excel файлов с поддержкой NW и FEA направлений
- 🔄 **Преобразование данных**: Конвертация данных в структурированный JSON формат
- 🗄️ **Интеграция с ClickHouse**: Подключение к базе данных для получения информации о периодах
- ⚠️ **Обработка ошибок**: Автоматическое перемещение проблемных файлов в папку ошибок
- 📝 **Логирование**: Подробное логирование всех операций

## 🏗️ Архитектура проекта

```
nw_fea_statistic/
├── Dockerfile                  # Конфигурация Docker контейнера
├── requirements.txt           # Python зависимости
├── bash_dir/                  # Bash скрипты
│   ├── _main.sh              # Основной скрипт-демон
│   └── main.sh               # Скрипт обработки файлов
└── scripts/                   # Python модули
    ├── main.py               # Основной модуль парсинга
    ├── database.py           # Модуль работы с ClickHouse
    └── app_logger.py         # Модуль логирования
```

## 🔧 Переменные окружения

Для корректной работы сервиса необходимо настроить следующие переменные окружения:

### ✅ Обязательные переменные:
- `XL_IDP_PATH_NW_FEA_SCRIPTS` - путь к директории со скриптами в хост-системе
- `XL_IDP_ROOT_NW_FEA` - путь к директории с данными в хост-системе  
- `XL_IDP_PATH_DOCKER` - путь к директории со скриптами внутри контейнера
- `XL_IDP_PATH_NW_FEA` - путь к директории с данными внутри контейнера

### 🗃️ Переменные базы данных:
- `HOST` - хост ClickHouse сервера
- `DATABASE` - имя базы данных
- `USERNAME_DB` - имя пользователя БД
- `PASSWORD` - пароль пользователя БД

### 📱 Дополнительные переменные:
- `TOKEN_TELEGRAM` - токен для Telegram уведомлений (опционально)

## 🚀 Установка и запуск

### 🐳 Рекомендуемый способ: Docker Compose

1. **🛠️ Подготовка окружения**
   
   Создайте файл `.env` с необходимыми переменными окружения:
   ```bash
   XL_IDP_PATH_NW_FEA_SCRIPTS=/path/to/scripts
   XL_IDP_ROOT_NW_FEA=/path/to/data
   XL_IDP_PATH_DOCKER=/app/scripts
   XL_IDP_PATH_NW_FEA=/app/data
   HOST=clickhouse-server
   DATABASE=statistics
   USERNAME_DB=default
   PASSWORD=your_password
   TOKEN_TELEGRAM=your_telegram_bot_token
   ```

2. **▶️ Запуск сервиса**

   Добавьте следующую конфигурацию в ваш `docker-compose.yml`:

   ```yaml
   nw_fea_statistic:
       container_name: nw_fea_statistic
       restart: always
       ports:
         - "8020:8020"
       volumes:
         - ${XL_IDP_PATH_NW_FEA_SCRIPTS}:${XL_IDP_PATH_DOCKER}
         - ${XL_IDP_ROOT_NW_FEA}:${XL_IDP_PATH_NW_FEA}
       environment:
         XL_IDP_ROOT_NW_FEA: ${XL_IDP_PATH_DOCKER}
         XL_IDP_PATH_NW_FEA: ${XL_IDP_PATH_NW_FEA}
         TOKEN_TELEGRAM: ${TOKEN_TELEGRAM}
         HOST: ${HOST}
         DATABASE: ${DATABASE}
         USERNAME_DB: ${USERNAME_DB}
         PASSWORD: ${PASSWORD}
       build:
         context: nw_fea_statistic
         dockerfile: ./Dockerfile
         args:
           XL_IDP_PATH_DOCKER: ${XL_IDP_PATH_DOCKER}
       command: 
         bash -c "sh ${XL_IDP_PATH_DOCKER}/bash_dir/_main.sh"
       networks:
         - postgres
   ```

3. **🏃 Запуск контейнера**
   ```bash
   docker-compose up -d nw_fea_statistic
   ```

### 🐋 Альтернативный способ: Docker

1. **🔨 Сборка образа**
   ```bash
   docker build -t nw_fea_statistic .
   ```

2. **🚀 Запуск контейнера**
   ```bash
   docker run -d \
     --name nw_fea_statistic \
     -p 8020:8020 \
     -v /path/to/scripts:/app/scripts \
     -v /path/to/data:/app/data \
     -e XL_IDP_ROOT_NW_FEA=/app/scripts \
     -e XL_IDP_PATH_NW_FEA=/app/data \
     -e HOST=clickhouse-server \
     -e DATABASE=statistics \
     -e USERNAME_DB=default \
     -e PASSWORD=your_password \
     nw_fea_statistic
   ```

### 💻 Разработка без Docker

1. **📦 Установка зависимостей**
   ```bash
   cd nw_fea_statistic
   pip install -r requirements.txt
   ```

2. **🔐 Настройка переменных окружения**
   ```bash
   export XL_IDP_ROOT_NW_FEA=/path/to/scripts
   export XL_IDP_PATH_NW_FEA=/path/to/data
   export HOST=localhost
   export DATABASE=statistics
   export USERNAME_DB=default
   export PASSWORD=your_password
   ```

3. **▶️ Запуск обработки файлов**
   ```bash
   # Ручная обработка одного файла
   python3 scripts/main.py /path/to/file.xlsx /path/to/output
   
   # Запуск демона мониторинга
   bash bash_dir/_main.sh
   ```

## ⚙️ Принцип работы

1. **👁️ Мониторинг файлов**: Скрипт `_main.sh` запускает бесконечный цикл, который каждую секунду вызывает `main.sh`

2. **🔄 Обработка файлов**: Скрипт `main.sh` ищет новые Excel файлы в указанной директории и обрабатывает их через Python скрипт

3. **🔍 Парсинг данных**: Python модуль `main.py` анализирует структуру Excel файла, извлекает данные по месяцам и терминалам

4. **🔽 Фильтрация**: Данные фильтруются по периодам на основе информации из ClickHouse

5. **💾 Сохранение**: Обработанные данные сохраняются в JSON формате

6. **📁 Перемещение файлов**: Успешно обработанные файлы перемещаются в папку `done`, проблемные - в папку с префиксом `error_`

## 📊 Структура входных данных

Сервис ожидает Excel файлы с двумя листами:
- Лист с данными NW направления
- Лист с данными FEA направления

Каждый лист должен содержать:
- Заголовки с месяцами и годами
- Данные по судоходным линиям
- Информацию по терминалам
- Итоговые строки (TOTAL)

## 📄 Структура выходных данных

Результат обработки сохраняется в JSON файлах со следующей структурой:
```json
[
  {
    "terminal": "TERMINAL_NAME",
    "value": 1234,
    "shipping_line": "SHIPPING_LINE_NAME",
    "month": 1,
    "year": 2024,
    "original_file_name": "source_file.xlsx",
    "original_file_parsed_on": "2024-01-15 10:30:00"
  }
]
```

## 📝 Логирование

Все операции логируются с использованием модуля `app_logger.py`. Логи включают:
- Информацию о начале и завершении обработки файлов
- Детали парсинга данных
- Ошибки подключения к базе данных
- Информацию о фильтрации данных

## 🔍 Мониторинг и отладка

1. **📋 Просмотр логов контейнера**
   ```bash
   docker logs nw_fea_statistic -f
   ```

2. **🔌 Подключение к контейнеру**
   ```bash
   docker exec -it nw_fea_statistic bash
   ```

3. **✅ Проверка обработанных файлов**
   ```bash
   # Успешно обработанные файлы
   ls -la /path/to/data/done/
   
   # Файлы с ошибками
   ls -la /path/to/data/error_*
   ```

## 💻 Требования к системе

- 🐍 **Python**: 3.8+
- 🐳 **Docker**: 20.10+
- 🐙 **Docker Compose**: 1.29+
- 🗄️ **ClickHouse**: для интеграции с базой данных
- 💾 **Свободное место**: для хранения временных JSON файлов

## 📦 Зависимости

Основные Python пакеты (см. `requirements.txt`):
- `pandas` - обработка Excel файлов
- `clickhouse-connect` - подключение к ClickHouse
- `openpyxl` - работа с Excel файлами
- `python-dotenv` - загрузка переменных окружения
- `httpx` - HTTP клиент для работы с API

## 🔐 Безопасность

- 🔑 Используйте надежные пароли для базы данных
- 🚫 Ограничьте доступ к директориям с данными
- 🔄 Регулярно обновляйте зависимости
- 🔍 Мониторьте логи на предмет подозрительной активности

## 👥 Поддержка и разработка

Для разработки и отладки:
1. Клонируйте репозиторий
2. Установите зависимости из `requirements.txt`
3. Настройте переменные окружения
4. Запустите тесты (если имеются)
5. Создайте pull request с описанием изменений

## 📄 Лицензия

Проект предназначен для внутреннего использования.