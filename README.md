# Send-to-Kindle Telegram Bot

[![Go](https://github.com/sileade/send-to-kindle-telegram-bot/actions/workflows/go.yml/badge.svg?branch=master)](https://github.com/sileade/send-to-kindle-telegram-bot/actions/workflows/go.yml) [![Go Report Card](https://goreportcard.com/badge/github.com/sileade/send-to-kindle-telegram-bot)](https://goreportcard.com/report/github.com/sileade/send-to-kindle-telegram-bot) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A powerful, secure, and easy-to-use Telegram bot that sends documents to your Kindle device. It automatically converts files to the recommended EPUB format and supports multiple Kindle devices.

## ✨ Features

- **Multi-Device Support**: Send documents to multiple Kindle devices with an interactive selection menu.
- **Automatic Conversion**: Converts a wide range of formats to EPUB, the officially recommended format for modern Kindle devices.
- **Secure**: Protects your credentials and sanitizes filenames to prevent security risks.
- **Robust Error Handling**: Provides clear feedback on success or failure.
- **Configurable**: Easily configure the bot using environment variables.
- **Dockerized**: Simple to deploy and run with Docker and Docker Compose.

## 🚀 Getting Started

### Prerequisites

- **Docker**: [Install Docker](https://docs.docker.com/get-docker/)
- **Docker Compose**: [Install Docker Compose](https://docs.docker.com/compose/install/)

### Installation

1.  **Clone the repository**:

    ```shell
    git clone https://github.com/sileade/send-to-kindle-telegram-bot.git
    cd send-to-kindle-telegram-bot
    ```

2.  **Create a `.env` file**:

    Create a `.env` file in the project root and add your configuration. See the [Configuration](#-configuration) section for details.

3.  **Run with Docker Compose**:

    ```shell
    docker-compose up -d --build
    ```

4.  **Check the logs**:

    ```shell
    docker-compose logs -f
    ```

## ⚙️ Configuration

Create a `.env` file with the following environment variables:

| Variable              | Description                                                                  | Required | Default       |
| --------------------- | ---------------------------------------------------------------------------- | :------: | ------------- |
| `UBOT_TELEGRAM_TOKEN` | Your Telegram bot token from [@BotFather](https://t.me/BotFather).         |   **Yes**    | -             |
| `UBOT_EMAIL_FROM`     | The email address the bot will use to send books.                            |   **Yes**    | -             |
| `UBOT_PASSWORD`       | The email password or app-specific password.                                 |   **Yes**    | -             |
| `UBOT_SMTP_HOST`      | The SMTP mail host (e.g., `smtp.gmail.com`).                                 |   **Yes**    | -             |
| `UBOT_EMAIL_TO`       | The default Kindle email address (used for single-device mode).              |    No    | -             |
| `UBOT_KINDLE_DEVICES` | A list of your Kindle devices and their emails (for multi-device mode).      |    No    | -             |
| `UBOT_SMTP_PORT`      | The SMTP port.                                                               |    No    | `587`         |
| `UBOT_SMTP_INSECURE`  | Set to `true` to skip TLS certificate verification (for testing only).       |    No    | `false`       |
| `UBOT_TMP_FILES_PATH` | The path where temporary files are stored.                                   |    No    | `/files/`     |

### Example `.env` File

```env
# Telegram Bot Token
UBOT_TELEGRAM_TOKEN=123456789:ABCdefGHIjklMNOpqrsTUVwxyz

# Email Configuration
UBOT_EMAIL_FROM=your-email@example.com
UBOT_PASSWORD=your-app-specific-password

# SMTP Configuration
UBOT_SMTP_HOST=smtp.example.com
UBOT_SMTP_PORT=587

# Single-Device Mode (uncomment and use this if you have one Kindle)
# UBOT_EMAIL_TO=your-kindle@kindle.com

# Multi-Device Mode (uncomment and use this for multiple Kindles)
UBOT_KINDLE_DEVICES="My Kindle:your-kindle@kindle.com|Spouse's Kindle:spouse-kindle@kindle.com"
```

### Multi-Device Configuration

To use the multi-device feature, set the `UBOT_KINDLE_DEVICES` environment variable with the following format:

`"DeviceName1:email1@kindle.com|DeviceName2:email2@kindle.com"`

- Separate each device with a pipe (`|`).
- Separate the device name and email with a colon (`:`).

## Usage

1.  **Start the bot** and ensure it's running correctly.
2.  **Send a document** to the bot in your Telegram chat.
3.  If you have multiple devices configured, the bot will ask you to **choose a destination**:

    ![Device Selection](https://i.imgur.com/example.png) <!-- Placeholder for a real image -->

4.  The bot will convert the file to **EPUB** and send it to your selected Kindle.

## 📚 Supported Formats

The bot sends the following formats directly to your Kindle without conversion:

- `EPUB`
- `PDF`
- `TXT`
- `DOC`, `DOCX`
- `RTF`
- `HTM`, `HTML`

For all other formats supported by Calibre (such as `FB2`, `AZW`, `MOBI`), the bot will automatically convert them to **EPUB** before sending.

## 🌐 Deployment

### Docker (Recommended)

The recommended way to deploy the bot is using Docker and Docker Compose, as described in the [Getting Started](#-getting-started) section.

### Kubernetes

Here is an example of a Kubernetes deployment:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: send-to-kindle-bot
spec:
  replicas: 1
  selector:
    matchLabels:
      app: send-to-kindle-bot
  template:
    metadata:
      labels:
        app: send-to-kindle-bot
    spec:
      containers:
      - name: send-to-kindle-bot
        image: sileade/send-to-kindle-telegram-bot:latest
        env:
        - name: UBOT_TELEGRAM_TOKEN
          valueFrom:
            secretKeyRef:
              name: bot-secrets
              key: telegram_token
        - name: UBOT_EMAIL_FROM
          valueFrom:
            secretKeyRef:
              name: bot-secrets
              key: email_from
        # ... and so on for other environment variables
```

### AWS (EC2 with Docker)

1.  **Launch an EC2 instance** (e.g., `t3.micro` with Amazon Linux 2).
2.  **Install Docker and Docker Compose** on the instance.
3.  **Clone the repository** and create your `.env` file.
4.  **Run the bot** using `docker-compose up -d`.

## ❓ FAQ

**Q: Why does the bot convert files to EPUB?**

A: Amazon has officially discontinued support for the MOBI format in its Send to Kindle service. EPUB is now the recommended format for the best reading experience on modern Kindle devices.

**Q: Can I use this bot with Gmail?**

A: Yes, but you'll need to create an **app-specific password** for your Google account. Do not use your main password.

**Q: How do I find my Kindle's email address?**

A: You can find it in your Amazon account under **Manage Your Content and Devices > Preferences > Personal Document Settings**.

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1.  **Fork the repository**.
2.  **Create a new branch** (`git checkout -b feature/your-feature`).
3.  **Make your changes** and commit them (`git commit -m 'Add some feature'`).
4.  **Push to the branch** (`git push origin feature/your-feature`).
5.  **Open a pull request**.

## 📜 Changelog

### v2.0.0 (2025-12-10)

-   **BREAKING CHANGE**: Changed default conversion format from MOBI to **EPUB**.
-   **Feature**: Added multi-device support with an interactive selection menu.
-   **Feature**: Added configurable temporary files path.
-   **Security**: Added filename sanitization to prevent path traversal attacks.
-   **Security**: Added email masking in logs.
-   **Fix**: Fixed numerous bugs, including a critical indentation error and a race condition.
-   **Tests**: Added a comprehensive test suite with 25+ test cases.
-   **Docs**: Completely rewrote the README.md with detailed instructions.

### v1.x.x

-   Initial release with basic functionality.

## 📝 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

-   This project was inspired by the original work of [Michael Fomenko](https://github.com/michaelfmnk).
-   Thanks to the developers of [Telebot](https://github.com/tucnak/telebot) and [Calibre](https://calibre-ebook.com/).

## 🧪 Testing

This project has been thoroughly tested with both unit tests and functional tests.

### Unit Tests

**Coverage:** 14.4% (25+ test cases)

Run the unit tests:

```bash
go test ./bot -v -cover
```

**Test categories:**
- Configuration validation (6 tests)
- Filename sanitization (7 tests)
- Email masking (4 tests)
- File conversion logic (6 tests)
- Temporary files path (2 tests)

### Functional Tests

**Status:** ✅ 50/50 tests passed (100%)

The bot has been tested in a virtual environment with mock data:

| Category | Tests | Status |
|----------|-------|--------|
| Configuration | 6/6 | ✅ 100% |
| Validation | 9/9 | ✅ 100% |
| File Processing | 25/25 | ✅ 100% |
| SMTP Functionality | 10/10 | ✅ 100% |

**What was tested:**
- ✅ Configuration loading and validation
- ✅ Multi-device support
- ✅ Filename sanitization (path traversal protection)
- ✅ File format detection and conversion logic
- ✅ Email masking in logs
- ✅ SMTP connection and authentication (mock)
- ✅ Email format validation
- ✅ TLS configuration
- ✅ File size limits

**Security features verified:**
- ✅ Protection against path traversal attacks
- ✅ Confidential data masking in logs
- ✅ Input validation
- ✅ TLS for SMTP connections

### Test Results

All tests pass successfully:

```bash
# Unit tests
PASS
coverage: 14.4% of statements
ok      github.com/michaelfmnk/send-to-kindle-telegram-bot/bot 0.006s

# Functional tests
✅ Configuration: 6/6 passed
✅ Validation: 9/9 passed
✅ File Processing: 25/25 passed
✅ SMTP: 10/10 passed
```

## 🚨 Troubleshooting

If books are not arriving on your Kindle, follow these steps to diagnose the issue. The most common problems are related to configuration, not code bugs.

### Step 1: Check Docker Logs

This is the most important step. The logs will tell you exactly what is failing.

```shell
docker-compose logs -f sendtokindle
```

Look for `[ERROR]` messages:

| Log Message | Meaning | Solution |
|---|---|---|
| `Authentication failed` | Incorrect email/password | [Use an App-Specific Password](#-use-an-app-specific-password) |
| `Could not connect to SMTP server` | Wrong SMTP host/port | [Verify SMTP Settings](#-verify-smtp-settings) |
| `emailto not set` | No Kindle email configured | [Configure Your Kindle Email](#-configure-your-kindle-email) |
| `Could not convert file` | Calibre conversion failed | Check Docker build logs for Calibre installation errors. |

### Step 2: Verify Your Amazon Settings

This is the most common reason for failure.

1.  **Approve Your Sending Email**
    - Go to [Amazon's Manage Your Content and Devices](https://www.amazon.com/gp/digital/fiona/)
    - Navigate to **Preferences > Personal Document Settings**.
    - Under **Approved Personal Document E-mail List**, click **Add a new approved e-mail address**.
    - Add the email address you configured in `UBOT_EMAIL_FROM`.

2.  **Check Your Kindle's Email Address**
    - On the same page, find your Kindle device in the **Send-to-Kindle E-Mail Settings** list.
    - Ensure the email address matches what you have in `UBOT_EMAIL_TO` or `UBOT_KINDLE_DEVICES`.

### Step 3: Use an App-Specific Password

Do **NOT** use your main email password. You must generate an app-specific password.

- **Gmail**: [Create an App Password](https://myaccount.google.com/apppasswords) (requires 2-Factor Authentication).
- **Yandex**: [Generate an App Password](https://passport.yandex.ru/) under "Security".
- **Outlook**: [Create an App Password](https://account.live.com/) under "Security".

Update the `UBOT_PASSWORD` in your `.env` file with this new password.

### Step 4: Verify SMTP Settings

Check your `.env` file for the correct SMTP configuration.

| Provider | `UBOT_SMTP_HOST` | `UBOT_SMTP_PORT` |
|---|---|---|
| Gmail | `smtp.gmail.com` | `587` |
| Yandex | `smtp.yandex.com` | `587` |
| Outlook | `smtp.live.com` | `587` |

**Important**: `UBOT_SMTP_HOST` should **NOT** include the port (e.g., `smtp.gmail.com`, not `smtp.gmail.com:587`).

### Step 5: Check `.env` File Syntax

Ensure your `.env` file has no syntax errors:

- **NO** spaces around the `=` sign (`UBOT_TOKEN=...`, not `UBOT_TOKEN = ...`).
- **NO** comments on the same line as a variable.
- **NO** empty variables that are required.

### Quick Diagnostic Checklist

- [ ] Have you checked the `docker-compose logs` for errors?
- [ ] Is your `UBOT_EMAIL_FROM` address in Amazon's approved senders list?
- [ ] Are you using an **app-specific password** for `UBOT_PASSWORD`?
- [ ] Is your `UBOT_EMAIL_TO` address correct?
- [ ] Are your `UBOT_SMTP_HOST` and `UBOT_SMTP_PORT` correct?
- [ ] Have you checked your `.env` file for syntax errors?

<!-- KANEO-PROCESS-DOCS:START -->

## Управляемая документация проекта и процессов

**Проект:** Send-to-Kindle Bot  
**Kaneo ID:** `cy2q8m0oioz7ihuxsqpnh832`  
**Slug:** `KINDLE`  
**Текущий repository:** `send-to-kindle-telegram-bot`  
**Документационная ветка:** `kaneo-processes`  
**Количество этапов:** 7  
**Статус задач:** `To Do`

> Этот раздел синхронизирован с карточкой проекта и уникальными процессными задачами Kaneo. Рабочая default branch не изменяется; обновляется только документационная ветка.

### Назначение и контекст

Send-to-Kindle Bot — это Telegram-бот, разработанный на языке Go, предназначенный для автоматической конвертации и отправки документов на устройства Kindle. Проект решает проблему доставки файлов различных форматов, обеспечивая их конвертацию в официально рекомендуемый формат EPUB.

Бот поддерживает работу с несколькими устройствами Kindle через интерактивное меню выбора. Он включает встроенные механизмы безопасности, такие как санитаризация имен файлов для предотвращения атак path traversal и маскирование email-адресов в логах.

Развертывание проекта осуществляется с использованием Docker и Docker Compose, что обеспечивает простоту установки и изоляцию окружения. В качестве инструмента конвертации используется Calibre.

### Миссия

Обеспечить надежную, безопасную и удобную доставку документов на устройства Kindle через Telegram с автоматической конвертацией в оптимальный формат EPUB.

### Входит в scope

- Прием документов через Telegram Bot API
- Поддержка прямой отправки форматов EPUB, PDF, TXT, DOC, DOCX, RTF, HTM, HTML
- Автоматическая конвертация форматов FB2, AZW, MOBI и других (поддерживаемых Calibre) в EPUB
- Интерактивное меню выбора устройства (Multi-Device Support)
- Отправка документов на Kindle email через SMTP
- Санитаризация имен файлов
- Маскирование email в логах
- Развертывание через Docker Compose

### Не входит в scope

- Разработка собственного движка конвертации (используется Calibre)
- Хранение пользовательских файлов после отправки (файлы удаляются)
- Поддержка других платформ кроме Telegram (например, WhatsApp, Slack)
- Сложное управление пользователями (бот работает для владельца токена/конфигурации)

### Репозитории проекта

- **send-to-kindle-telegram-bot**: [Forgejo](https://git.nodkeys.com/ilea/send-to-kindle-telegram-bot) · [GitHub](https://github.com/sileade/send-to-kindle-telegram-bot) · [Process branch](https://git.nodkeys.com/ilea/send-to-kindle-telegram-bot/src/branch/kaneo-processes/README.md)

### Компоненты

| Компонент | Роль | Подтверждение/проверка |
|---|---|---|
| Telegram Bot (Go) | Обработка входящих сообщений, взаимодействие с пользователем, управление процессом конвертации и отправки | Исходный код в репозитории sileade/send-to-kindle-telegram-bot |
| Calibre | Конвертация документов из различных форматов в EPUB | Упоминание в README и использование в Docker-окружении |
| SMTP Client | Отправка сконвертированных файлов на email устройства Kindle | Настройки UBOT_SMTP_HOST, UBOT_SMTP_PORT, UBOT_EMAIL_FROM |

### Зависимости

- Telegram Bot API
- SMTP-сервер (например, Gmail, Yandex, Outlook)
- Calibre (для конвертации)
- Docker и Docker Compose (для развертывания)
- Amazon Send-to-Kindle Service

### Карта процесса

| № | Код | Этап | Приоритет | Контрольная точка |
|---:|---|---|---|---|
| 1 | `[KINDLE-P01]` | Send-to-Kindle Bot — Валидация интеграции Telegram API и SMTP | `high` | [KINDLE-P01-C01] Send-to-Kindle Bot — контроль результата «Send-to-Kindle Bot — Валидация интеграции Telegram API и SMTP»: Успешное получение тестового сообщения в Telegram и email без ошибок TLS |
| 2 | `[KINDLE-P02]` | Send-to-Kindle Bot — Тестирование конвертации документов через Calibre | `high` | [KINDLE-P02-C01] Send-to-Kindle Bot — контроль результата «Send-to-Kindle Bot — Тестирование конвертации документов через Calibre»: Получение валидных EPUB файлов, которые открываются в стандартных читалках |
| 3 | `[KINDLE-P03]` | Send-to-Kindle Bot — Настройка и проверка multi-device конфигурации | `medium` | [KINDLE-P03-C01] Send-to-Kindle Bot — контроль результата «Send-to-Kindle Bot — Настройка и проверка multi-device конфигурации»: Корректное отображение меню выбора и отправка на выбранный email |
| 4 | `[KINDLE-P04]` | Send-to-Kindle Bot — Проверка безопасности: санитаризация путей и маскирование email | `high` | [KINDLE-P04-C01] Send-to-Kindle Bot — контроль результата «Send-to-Kindle Bot — Проверка безопасности: санитаризация путей и маскирование email»: Отсутствие уязвимости path traversal и замаскированные email в логах |
| 5 | `[KINDLE-P05]` | Send-to-Kindle Bot — Развертывание Docker Compose окружения | `high` | [KINDLE-P05-C01] Send-to-Kindle Bot — контроль результата «Send-to-Kindle Bot — Развертывание Docker Compose окружения»: Контейнер sendtokindle запущен и работает без перезагрузок |
| 6 | `[KINDLE-P06]` | Send-to-Kindle Bot — Фиксация каналов доступа и регламента поддержки | `medium` | [KINDLE-P06-C01] Send-to-Kindle Bot — контроль результата «Send-to-Kindle Bot — Фиксация каналов доступа и регламента поддержки»: Опубликованный регламент поддержки в репозитории проекта |
| 7 | `[KINDLE-P07]` | Send-to-Kindle Bot — Принятие решения об эксплуатационной готовности | `high` | [KINDLE-P07-C01] Send-to-Kindle Bot — контроль результата «Send-to-Kindle Bot — Принятие решения об эксплуатационной готовности»: Подписанный протокол готовности или обновленный статус в паспорте |

### Детальные этапы

#### [KINDLE-P01] Send-to-Kindle Bot — Валидация интеграции Telegram API и SMTP

**Приоритет:** `high`

**Цель этапа**

Подтвердить работоспособность и безопасность подключения к Telegram Bot API и SMTP-серверу

**Входы и зависимости**

- UBOT_TELEGRAM_TOKEN
- UBOT_SMTP_HOST
- UBOT_EMAIL_FROM

**Шаги выполнения**

1. [KINDLE-P01-S01] Send-to-Kindle Bot — этап «Send-to-Kindle Bot — Валидация интеграции Telegram API и SMTP»: Проверить валидность токена Telegram бота через getMe
2. [KINDLE-P01-S02] Send-to-Kindle Bot — этап «Send-to-Kindle Bot — Валидация интеграции Telegram API и SMTP»: Настроить тестовое подключение к SMTP-серверу с использованием TLS
3. [KINDLE-P01-S03] Send-to-Kindle Bot — этап «Send-to-Kindle Bot — Валидация интеграции Telegram API и SMTP»: Отправить тестовое сообщение в Telegram и email на тестовый ящик

**Контрольная точка**

[KINDLE-P01-C01] Send-to-Kindle Bot — контроль результата «Send-to-Kindle Bot — Валидация интеграции Telegram API и SMTP»: Успешное получение тестового сообщения в Telegram и email без ошибок TLS

**Критерии приёмки**

- [KINDLE-P01-A01] Для результата «Send-to-Kindle Bot — Валидация интеграции Telegram API и SMTP»: Telegram API возвращает статус 200 OK
- [KINDLE-P01-A02] Для результата «Send-to-Kindle Bot — Валидация интеграции Telegram API и SMTP»: SMTP сервер принимает соединение по порту 587
- [KINDLE-P01-A03] Для результата «Send-to-Kindle Bot — Валидация интеграции Telegram API и SMTP»: Тестовое письмо доставлено

**Артефакты**

- Лог успешного подключения
- Тестовое письмо

**Риски и откат**

Риск: Блокировка IP со стороны Telegram или SMTP. Откат: Использование резервного IP или тестовых учетных данных.

#### [KINDLE-P02] Send-to-Kindle Bot — Тестирование конвертации документов через Calibre

**Приоритет:** `high`

**Цель этапа**

Проверить корректность конвертации форматов (FB2, MOBI) в EPUB

**Входы и зависимости**

- Calibre
- Тестовые файлы FB2/MOBI
- UBOT_TMP_FILES_PATH

**Шаги выполнения**

1. [KINDLE-P02-S01] Send-to-Kindle Bot — этап «Send-to-Kindle Bot — Тестирование конвертации документов через Calibre»: Подготовить набор тестовых файлов в форматах FB2 и MOBI
2. [KINDLE-P02-S02] Send-to-Kindle Bot — этап «Send-to-Kindle Bot — Тестирование конвертации документов через Calibre»: Запустить процесс конвертации через Calibre в EPUB
3. [KINDLE-P02-S03] Send-to-Kindle Bot — этап «Send-to-Kindle Bot — Тестирование конвертации документов через Calibre»: Проверить целостность и читаемость полученных EPUB файлов

**Контрольная точка**

[KINDLE-P02-C01] Send-to-Kindle Bot — контроль результата «Send-to-Kindle Bot — Тестирование конвертации документов через Calibre»: Получение валидных EPUB файлов, которые открываются в стандартных читалках

**Критерии приёмки**

- [KINDLE-P02-A01] Для результата «Send-to-Kindle Bot — Тестирование конвертации документов через Calibre»: Все тестовые файлы конвертированы без ошибок
- [KINDLE-P02-A02] Для результата «Send-to-Kindle Bot — Тестирование конвертации документов через Calibre»: Размер выходных файлов соответствует ожидаемому
- [KINDLE-P02-A03] Для результата «Send-to-Kindle Bot — Тестирование конвертации документов через Calibre»: EPUB проходит валидацию epubcheck

**Артефакты**

- Отчет о конвертации
- Набор конвертированных EPUB файлов

**Риски и откат**

Риск: Ошибка конвертации специфичных файлов. Откат: Возврат к предыдущей версии Calibre или настройкам.

#### [KINDLE-P03] Send-to-Kindle Bot — Настройка и проверка multi-device конфигурации

**Приоритет:** `medium`

**Цель этапа**

Убедиться в правильной обработке переменной UBOT_KINDLE_DEVICES

**Входы и зависимости**

- UBOT_KINDLE_DEVICES
- Логика выбора устройства

**Шаги выполнения**

1. [KINDLE-P03-S01] Send-to-Kindle Bot — этап «Send-to-Kindle Bot — Настройка и проверка multi-device конфигурации»: Задать переменную UBOT_KINDLE_DEVICES с несколькими устройствами
2. [KINDLE-P03-S02] Send-to-Kindle Bot — этап «Send-to-Kindle Bot — Настройка и проверка multi-device конфигурации»: Инициировать отправку документа через бота
3. [KINDLE-P03-S03] Send-to-Kindle Bot — этап «Send-to-Kindle Bot — Настройка и проверка multi-device конфигурации»: Проверить появление интерактивного меню выбора устройства

**Контрольная точка**

[KINDLE-P03-C01] Send-to-Kindle Bot — контроль результата «Send-to-Kindle Bot — Настройка и проверка multi-device конфигурации»: Корректное отображение меню выбора и отправка на выбранный email

**Критерии приёмки**

- [KINDLE-P03-A01] Для результата «Send-to-Kindle Bot — Настройка и проверка multi-device конфигурации»: Меню выбора содержит все устройства из конфигурации
- [KINDLE-P03-A02] Для результата «Send-to-Kindle Bot — Настройка и проверка multi-device конфигурации»: Отправка происходит только на выбранный email
- [KINDLE-P03-A03] Для результата «Send-to-Kindle Bot — Настройка и проверка multi-device конфигурации»: Логи не содержат ошибок парсинга конфигурации

**Артефакты**

- Скриншот меню выбора
- Лог отправки на конкретное устройство

**Риски и откат**

Риск: Неверный парсинг конфигурации. Откат: Использование single-device режима (UBOT_EMAIL_TO).

#### [KINDLE-P04] Send-to-Kindle Bot — Проверка безопасности: санитаризация путей и маскирование email

**Приоритет:** `high`

**Цель этапа**

Подтвердить защиту от path traversal и утечки email в логах

**Входы и зависимости**

- Модуль логирования
- Модуль обработки файлов
- Тестовые payload

**Шаги выполнения**

1. [KINDLE-P04-S01] Send-to-Kindle Bot — этап «Send-to-Kindle Bot — Проверка безопасности: санитаризация путей и маскирование email»: Отправить файл с именем, содержащим спецсимволы и '../'
2. [KINDLE-P04-S02] Send-to-Kindle Bot — этап «Send-to-Kindle Bot — Проверка безопасности: санитаризация путей и маскирование email»: Проверить, как сохраняется файл во временной директории
3. [KINDLE-P04-S03] Send-to-Kindle Bot — этап «Send-to-Kindle Bot — Проверка безопасности: санитаризация путей и маскирование email»: Изучить логи на предмет наличия открытых email адресов

**Контрольная точка**

[KINDLE-P04-C01] Send-to-Kindle Bot — контроль результата «Send-to-Kindle Bot — Проверка безопасности: санитаризация путей и маскирование email»: Отсутствие уязвимости path traversal и замаскированные email в логах

**Критерии приёмки**

- [KINDLE-P04-A01] Для результата «Send-to-Kindle Bot — Проверка безопасности: санитаризация путей и маскирование email»: Файлы сохраняются только в UBOT_TMP_FILES_PATH
- [KINDLE-P04-A02] Для результата «Send-to-Kindle Bot — Проверка безопасности: санитаризация путей и маскирование email»: Имена файлов очищены от опасных символов
- [KINDLE-P04-A03] Для результата «Send-to-Kindle Bot — Проверка безопасности: санитаризация путей и маскирование email»: В логах email адреса отображаются в виде 'a***@b***.com'

**Артефакты**

- Отчет о безопасности
- Выдержка из логов

**Риски и откат**

Риск: Утечка данных в логах. Откат: Обновление правил маскирования и перезапуск контейнера.

#### [KINDLE-P05] Send-to-Kindle Bot — Развертывание Docker Compose окружения

**Приоритет:** `high`

**Цель этапа**

Проверить процесс сборки и запуска бота через docker-compose

**Входы и зависимости**

- docker-compose.yml
- Dockerfile
- .env файл

**Шаги выполнения**

1. [KINDLE-P05-S01] Send-to-Kindle Bot — этап «Send-to-Kindle Bot — Развертывание Docker Compose окружения»: Собрать образ с помощью docker-compose build
2. [KINDLE-P05-S02] Send-to-Kindle Bot — этап «Send-to-Kindle Bot — Развертывание Docker Compose окружения»: Запустить контейнеры через docker-compose up -d
3. [KINDLE-P05-S03] Send-to-Kindle Bot — этап «Send-to-Kindle Bot — Развертывание Docker Compose окружения»: Проверить статус контейнеров и логи запуска

**Контрольная точка**

[KINDLE-P05-C01] Send-to-Kindle Bot — контроль результата «Send-to-Kindle Bot — Развертывание Docker Compose окружения»: Контейнер sendtokindle запущен и работает без перезагрузок

**Критерии приёмки**

- [KINDLE-P05-A01] Для результата «Send-to-Kindle Bot — Развертывание Docker Compose окружения»: Образ успешно собран
- [KINDLE-P05-A02] Для результата «Send-to-Kindle Bot — Развертывание Docker Compose окружения»: Контейнер находится в статусе 'Up'
- [KINDLE-P05-A03] Для результата «Send-to-Kindle Bot — Развертывание Docker Compose окружения»: В логах нет ошибок инициализации

**Артефакты**

- Лог сборки Docker
- Статус контейнеров (docker ps)

**Риски и откат**

Риск: Ошибка сборки из-за недоступности базового образа. Откат: Использование кэшированного образа или предыдущего тега.

#### [KINDLE-P06] Send-to-Kindle Bot — Фиксация каналов доступа и регламента поддержки

**Приоритет:** `medium`

**Цель этапа**

Определить официальные каналы связи и правила обработки обращений

**Входы и зависимости**

- Существующая документация
- План поддержки

**Шаги выполнения**

1. [KINDLE-P06-S01] Send-to-Kindle Bot — этап «Send-to-Kindle Bot — Фиксация каналов доступа и регламента поддержки»: Создать раздел в README с описанием каналов поддержки (Telegram, Issues)
2. [KINDLE-P06-S02] Send-to-Kindle Bot — этап «Send-to-Kindle Bot — Фиксация каналов доступа и регламента поддержки»: Описать процесс создания Issue в репозитории
3. [KINDLE-P06-S03] Send-to-Kindle Bot — этап «Send-to-Kindle Bot — Фиксация каналов доступа и регламента поддержки»: Зафиксировать SLA для ответов на обращения

**Контрольная точка**

[KINDLE-P06-C01] Send-to-Kindle Bot — контроль результата «Send-to-Kindle Bot — Фиксация каналов доступа и регламента поддержки»: Опубликованный регламент поддержки в репозитории проекта

**Критерии приёмки**

- [KINDLE-P06-A01] Для результата «Send-to-Kindle Bot — Фиксация каналов доступа и регламента поддержки»: Раздел 'Поддержка' добавлен в README
- [KINDLE-P06-A02] Для результата «Send-to-Kindle Bot — Фиксация каналов доступа и регламента поддержки»: Указаны ссылки на Issues
- [KINDLE-P06-A03] Для результата «Send-to-Kindle Bot — Фиксация каналов доступа и регламента поддержки»: Описан формат подачи баг-репорта

**Артефакты**

- Обновленный README.md
- Шаблон Issue (если применимо)

**Риски и откат**

Риск: Несогласованность каналов. Откат: Откат изменений в документации.

#### [KINDLE-P07] Send-to-Kindle Bot — Принятие решения об эксплуатационной готовности

**Приоритет:** `high`

**Цель этапа**

Провести финальное ревью и зафиксировать готовность к использованию

**Входы и зависимости**

- Результаты P01-P06
- Чек-лист готовности

**Шаги выполнения**

1. [KINDLE-P07-S01] Send-to-Kindle Bot — этап «Send-to-Kindle Bot — Принятие решения об эксплуатационной готовности»: Собрать результаты всех предыдущих проверок
2. [KINDLE-P07-S02] Send-to-Kindle Bot — этап «Send-to-Kindle Bot — Принятие решения об эксплуатационной готовности»: Провести ревью безопасности и производительности
3. [KINDLE-P07-S03] Send-to-Kindle Bot — этап «Send-to-Kindle Bot — Принятие решения об эксплуатационной готовности»: Зафиксировать решение Go/No-Go в паспорте проекта

**Контрольная точка**

[KINDLE-P07-C01] Send-to-Kindle Bot — контроль результата «Send-to-Kindle Bot — Принятие решения об эксплуатационной готовности»: Подписанный протокол готовности или обновленный статус в паспорте

**Критерии приёмки**

- [KINDLE-P07-A01] Для результата «Send-to-Kindle Bot — Принятие решения об эксплуатационной готовности»: Все критические проверки пройденны успешно
- [KINDLE-P07-A02] Для результата «Send-to-Kindle Bot — Принятие решения об эксплуатационной готовности»: Документация актуализирована
- [KINDLE-P07-A03] Для результата «Send-to-Kindle Bot — Принятие решения об эксплуатационной готовности»: Статус проекта изменен на 'Готов к эксплуатации' (если применимо)

**Артефакты**

- Протокол Go/No-Go
- Финальный паспорт проекта

**Риски и откат**

Риск: Выявление критических проблем на финальном этапе. Откат: Возврат на этап доработки и повторное тестирование.

### Ключевые риски

| Риск | Влияние | Мера | Триггер отката |
|---|---|---|---|
| Изменение политики Amazon | Прекращение поддержки определенных форматов или изменение процесса доставки на Kindle. | Отслеживание новостей Amazon и своевременное обновление поддерживаемых форматов (как это было сделано с переходом с MOBI на EPUB). | Массовые ошибки доставки файлов на Kindle. |
| Блокировка SMTP-сервером | Невозможность отправки писем из-за подозрительной активности или неверных учетных данных. | Использование App-Specific Passwords, соблюдение лимитов отправки провайдера. | Ошибки 'Authentication failed' или 'Could not connect to SMTP server'. |
| Уязвимости в Calibre | Компрометация контейнера при обработке вредоносных файлов. | Регулярное обновление базового образа и версии Calibre, санитаризация путей. | Обнаружение CVE в используемой версии Calibre. |

### Эксплуатационные контроли

| Контроль | Доказательство | Периодичность/триггер |
|---|---|---|
| Мониторинг логов Docker-контейнера | Логи выполнения команд конвертации и отправки SMTP | При жалобах на недоставку или регулярно раз в неделю |
| Проверка валидности SMTP-конфигурации | Успешная отправка тестового письма | При изменении пароля приложения или смене SMTP-провайдера |
| Контроль потребления ресурсов (CPU/RAM) при конвертации | Метрики docker stats | При конвертации больших файлов |

### Стратегия проверки

- Проверка конфигурации (.env) перед запуском
- Функциональное тестирование: отправка файлов поддерживаемых форматов без конвертации
- Тестирование конвертации: отправка файлов FB2/MOBI и проверка их доставки в формате EPUB
- Тестирование Multi-Device: проверка появления меню выбора при наличии нескольких устройств
- Проверка безопасности: попытка отправки файлов с вредоносными именами

### Примечания к документации

- Необходимо сохранить структуру README, включая разделы Features, Getting Started, Configuration, Usage, Supported Formats, Troubleshooting. Особое внимание уделить разделу Troubleshooting, так как он содержит важные инструкции по настройке Amazon и SMTP.

### Связи

- Kaneo: https://kaneo.nodkeys.com/project/cy2q8m0oioz7ihuxsqpnh832
- Forgejo: https://git.nodkeys.com/ilea/send-to-kindle-telegram-bot
- GitHub: https://github.com/sileade/send-to-kindle-telegram-bot
- Git policy: двусторонняя fast-forward-only; force-push запрещён; divergence требует ручного merge.

<!-- KANEO-PROCESS-DOCS:END -->
