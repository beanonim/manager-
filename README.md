# MANAGER

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.9%2B-blue?style=flat-square" alt="Python">
  <img src="https://img.shields.io/badge/Platform-Windows%20%7C%20Linux-lightgrey?style=flat-square" alt="Platform">
</p>

Модульный комбайн для работы с Telegram, OSINT, фарминга и API-проксирования. Единая точка входа с градиентным меню, автоматическая установка зависимостей.

## 🚀 Установка

Запусти один скрипт — он поставит зависимости (`pip`), проверит наличие `Tesseract OCR` (для FunStat) и откроет меню.

```bash
git clone https://github.com/beanonim/manager.git
cd manager
python auto_download.py
Ручная установка
bash
pip install -r requirements.txt
python manager/main.py
⚠️ Для работы OCR в FunStat требуется Tesseract.

Windows: Установщик

Linux: sudo apt-get install tesseract-ocr tesseract-ocr-rus

🧩 Модули
Каждый модуль — отдельная папка внутри manager/, доступная из общего меню.

Telegram

Создание и проверка сессий (Pyrogram/Telethon).

Подбор свободных юзернеймов по маске с автоустановкой.

Прокачка траста (отправка реплик по интервалам).

Жалобы на посты, рассылки, завершение сессий.

Отправка Telegram Stars (подарков) и смена профилей.

OSINT

Поиск по телефону, ФИО, Email, нику, ВК, TG, IP, СНИЛС, ИНН, паспорту.

Интеграция с HateAPI, BigBase, Cryven, DepSearch, LeakOsint.

Парсинг соцсетей, WHOIS, Google Dorks, проверка BIN, HLR.

AI-анализ собранных данных (Groq, Mistral).

FunStat Farm

Автоматический фарм ссылок через пересылку сообщений.

Обход капч (EasyOCR + Tesseract) и лимитов (ожидание 00:00 МСК).

Гибкая настройка funstat.json при первом запуске.

FreeDeepSeek API

Локальный OpenAI/Anthropic-совместимый прокси к chat.deepseek.com.

Стриминг, поддержка инструментов (tools) и reasoning-моделей.

BestReport

Массовые жалобы через SMTP, Web-формы и Telethon.

Утилиты

Прокси-менеджер (сбор, проверка, экспорт).

Steam-менеджер (импорт, вход).

Вырезание функций из исходников через AST (selfmod).

📂 Структура
text
manager/
├── main.py               # Главное меню
├── ui/                   # Градиенты, шрифты, инпут (стиль lightwave)
├── accounts/             # Загрузка и выбор аккаунтов
├── osint/                # Единый OSINT-модуль
├── funstat/              # OCR, фарм, капча
├── freedeepseek/         # Node.js прокси + Python обертка
├── bestreport/           # SMTP/Telethon жалобщик
├── username_picker/      # Подбор ников
├── trust/                # Прокачка аккаунтов
├── proxyman/             # Проверка прокси
├── session_check/        # Валидатор сессий
├── steam/                # Steam-менеджер
├── session_creator/      # Создание новых .session
└── ...                   # reporting, messaging, profile
⚠️ Disclaimer
Проект создан исключительно в образовательных целях. Автор не несет ответственности за использование предоставленного кода в противоправных действиях. Используйте только на свой страх и риск.
