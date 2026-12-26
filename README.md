Manager
Отдельный проект manager. Своя папка, свой лаунчер, свои данные.
Всё, что переехало в EcoSnos и EcoSint, отсюда убрано.
TG-канал: @chanelllgg — обновления выходят первыми.
Запуск
```
python launcher.py
```
или
```
python main.py
```
Функции (главное меню — хаб)
Отправка сообщения
Переход по реф. ссылкам
Изменение профилей
Подарки Telegram Stars
Подбор юзернеймов
Траст аккаунта
Прокси-менеджер
FunStat Farm
Вырезать функцию
Добавить аккаунт
TG-функции больше не спрятаны в подменю — они развёрнуты сразу в главный хаб.
FunStat Farm добавлен и в этот хаб, и в `tg_functions/menu.py`.
Что ушло из manager
Жалобы, BestReport, жалоба на пост и Telegram-бот — в `../eco_snos`.
Завершение чужих сессий (session kill), проверка сессий — в `../eco_snos`.
Полный OSINT (все 48 функций) — в `../ecosint`.
Парсер (whois / ip / subdomain / dump / admin) — в `../ecosint`.
FreeDeepSeek API — удалён.
Steam-аккаунты — удалены.
Данные проекта: `sessions/`, `ui.json`, `funstat/funstat.json` и т.д. —
всё внутри папки `manager`.
Lite
Один файл со всеми функциями: `manager_lite.py` — запускается как `python manager_lite.py`.
