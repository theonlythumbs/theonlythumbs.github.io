# HANDOFF — общая память для агентов и владельца

Дата: 2026-11-30

## Проект

- Сайт-портфолио обложек для YouTube: **ONLY thumbs** — **`https://theonlythumbs.github.io/`** (`https://github.com/theonlythumbs/theonlythumbs.github.io`, GitHub Pages, основной `origin`). Старый репозиторий `https://github.com/redqyb-lgtm/redqyb-lgtm.github.io` (`old-origin`) оставлен как редирект со старых писем с передачей `?ref=...`.
- Статический сайт: `index.html` + `assets/` (`assets/only-thumbs-logo.png`, акцент `#ff420e` + тёмный монохром, личное фото `assets/avatar.png` в блоке Contact). Контакты на сайте: `mailto:theonlythumbs@gmail.com` и Telegram `https://t.me/Vladimir_Kharlov`.
- Кода, связанного с Google Sheets, в репозитории нет. Таблица и настройки рассылки живут вне репозитория.

## Рабочие копии

| Кто | Путь | Ветка |
|---|---|---|
| Antigravity | `/home/vova/Проекты/vladimir-thumbnails` | `main` |
| OpenCode | `/home/vova/Проекты/vladimir-thumbnails-opencode` | `opencode/work` |

GitHub CLI на машине авторизован под двумя аккаунтами: `theonlythumbs` (активный для основного `origin`) и `redqyb-lgtm` (для `old-origin` редиректа), переключение через `gh auth switch --user ...`. При пуше на `github.com` использовать IPv4 (`git push -4`), т.к. IPv6 подвисает.

## Правила параллельной работы

1. Antigravity работает на `main`, OpenCode — на `opencode/work`. Неправильно править одну и ту же ветку одновременно.
2. Когда OpenCode закончил порцию работы: коммит в `opencode/work`, `git push -u origin opencode/work`, затем merge в `main` или PR.
3. Когда Antigravity изменил `main`, OpenCode подтягивает: `git fetch origin && git rebase origin/main`.
4. Если оба тронули одни и те же строки — это обычный конфликт merge, решается вручную, данные не теряются.

## Google Таблица и рассылка

- **В один момент отправитель только один.** Если рассылку ведёт Antigravity, OpenCode только читает таблицу и не меняет столбцы статусов. При передаче эстафеты владелец явно говорит: «рассылка теперь твоя» / «рассылка теперь моя».
- Перед отправкой обязательно перечитать текущий статус строки: два агента не должны отправить одно и то же письмо дважды.
- Gmail: общий модуль `~/.local/share/yt-thumbnails-tools/mail_client.py` поддерживает два ящика:
  - `redqyb@gmail.com` (`~/.config/yt-thumbnails/secrets/gmail_token.json`) — старые 62 цепочки, приём ответов и follow-up;
  - `theonlythumbs@gmail.com` (`~/.config/yt-thumbnails/secrets/gmail_token_theonlythumbs.json`) — новая почта для свежих рассылок (как только авторизована через `auth_setup.py --account theonlythumbs`, `send_batch.py`/`send_hot.py`/`send_one.py` автоматически берут её по умолчанию; для старых веток указывать `--account redqyb`).
- Сторож ответов `reply_watch.py` автоматически проверяет все авторизованные ящики (`redqyb@gmail.com` + `theonlythumbs@gmail.com`) и шлёт ответы в `@redqyb_watch_bot` с указанием ящика.
- Прямой SMTP с этой машины не работает (порт 587 обрывается сразу после подключения), поэтому письма отправляются через Gmail API.
- Sheets: доступ через OAuth-токен, сохранён локально вне git (`~/.config/yt-thumbnails/secrets/sheets_token.json`).
- Таблица: `YouTube US Outreach — База рассылки`, ID `1NL87zuCvHY2K977FPf9ZgxJ9anXoqpeah6vtkOxgNzU`.
- Листы: `База лидов` (109 заполненных строк, 108 лидов). 01.12 OpenCode добавил 9 новых лидов широким поиском (строки 101–109, №100–108, без привязки к нише, англоязычные, без агентств). Текущие статусы на 01.12: «Отправлено (28.11)» — 20, «Отправлено (30.11)» — 11, «Отправлено (01.12)» — 28 (20 с `redqyb@gmail.com` + 8 прогревочных с `theonlythumbs@gmail.com`), «Готов к отправке» — 0, «Нужен Email (/about)» — 49. Точные счётчики статусов перед рассылкой перепроверять из таблицы. Листы: `Шаблоны писем`, `YT Jobs (Тёплые)`, `Контент (Shorts)` (опубликованные Shorts) и `Все ссылки` (реестр ссылок и меток).
- Лист `Все ссылки` — единый реестр: сайт, YouTube, почта, Telegram, GA4, Search Console, GitHub. Для YouTube использовать `?ref=youtube` (шапка) / `?ref=shorts` (Shorts) плюс UTM: `utm_source=youtube`, `utm_medium=channel|shorts`, `utm_campaign=profile|shorts`; для отдельного ролика — `utm_content=<short_id>`. `ref` попадает в событие `lead_visit` и уведомления бота, UTM разделяет источники в GA4. Для холодной рассылки остаётся `?ref=<channel-slug>`; при необходимости к нему добавляется `utm_source=outreach&utm_medium=email&utm_campaign=cold_outreach`.
- Столбец статуса в «База лидов» — H. Пометки вида «Отправлено (ДД.ММ)».
- Горячие заявки с YT Jobs ведутся в листе `YT Jobs (Тёплые)` (отдельного листа «Горячие» в таблице нет). Заголовок: № | Ниша | Канал | Ссылка | Подписчики | Email | Статус | Тема письма | Текст письма / DM.
- 02.12 добавлены публичные контакты с YouTube: в `База лидов` колонки K–V, в `YT Jobs (Тёплые)` J–U — Telegram | WhatsApp | Instagram | TikTok | X / Twitter | Facebook | Discord | LinkedIn | Другие соцсети | Сайт | Все ссылки (About) | Источник / дата. Берётся только публичный блок ссылок со страницы `/about` и описание канала; email не дублируется (он уже в колонке G/F). В соцсетевых колонках — ники, WhatsApp — полная ссылка (`wa.me/...` или `whatsapp.com/channel/...`). Скрипт: `~/.local/share/yt-thumbnails-tools/collect_socials.py` (кэш `socials_cache.json`, отчёт `socials_results.json`), флаги `--limit N`, `--refresh`, `--only <подстрока>`, `--workers N`, `--apply`. Заполнено 68 из 108 строк «Базы» (23 строки — агентства без YouTube-ссылки, ещё 17 каналов без публичных контактов) и 9 из 12 в «Тёплых». Итог на 02.12: Instagram — 44 канала, X/Twitter — 22, Facebook — 20, TikTok — 16, LinkedIn — 4, Discord — 3, Telegram — 2, WhatsApp — 1.
- 02.12 дозаполнены email из того же About-блока: скрипт `~/.local/share/yt-thumbnails-tools/fill_about_emails.py` (`--apply`) пишет адрес только в пустую ячейку G/F, статус не меняет, агентские/talent-домены отсекает (`thoughtleaders.io`, `underscoretalent.com`, `fixated.com`, `gratitudedriven.com`, а также `agency`, `mgmt`, `talent`, `management`, `studios`, `productions`). Заполнены строки 80 (School of Personal Finance), 94 (Investing Simplified — Professor G, взят личный `professorg.invest@gmail.com`, адрес `InvestingSimplified@thoughtleaders.io` отброшен как агентский) и 96 (Prem Fitness Club). Статусы у этих строк по-прежнему «Нужен Email (/about)» — перед отправкой их нужно перевести в «Готов к отправке» вручную.
- 02.12 проверена строка 7 «Tom McKay - FlipAnythingUSA»: email `ncasey@cfitx.com` не доставляется (домен `cfitx.com` не резолвится, MX нет), это историческая запись отправки. Пометка добавлена в колонку V, рабочий контакт — Instagram `flipanythingusa` (колонка M).
- Источник горячих вакансий: API `https://app.ytjobs.co/api/jobs?role=thumbnail-designer`, детали `https://app.ytjobs.co/api/jobs/<id>`. Контакты сверены со скриншотами страниц YouTube «О канале».
- 30.11 добавлены и отправлены строки 10–13 в `YT Jobs (Тёплые)`: Steven Bridges (679K, partnerships@stevenbridges.co, job 47201), Ten 4 Talks (12.4K, aaron@ten4talks.com, job 47187), jstn (1.89M, jstn@fixated.com, job 46091), Marina Wyss (161K, business@gratitudedriven.com, job 47152). Статус «Отправлено (30.11)». Cheets/Cruz/Kowshaa из скриншотов уже были в таблице и отправлены 28.11 — дубли не создавались.
- Скрипт отправки горячих заявок: `~/.local/share/yt-thumbnails-tools/send_hot.py` (PYTHONPATH — та же папка). Отличается от `send_batch.py` тем, что статус в листе `YT Jobs (Тёплые)` находится в колонке G, а не H.
- Текущие статусы `YT Jobs (Тёплые)`: «Отправлено (28.11)» — 7, «Отправлено (30.11)» — 4, «Отправить в Instagram DM» — 1 (Matthias Lajolo, email нет).
- Порядок перед отправкой: перечитать статус строки; отправлять только строки «Готов к отправке»; после успешной отправки поставить «Отправлено (ДД.ММ)». Скрипт `~/.local/share/yt-thumbnails-tools/send_batch.py` (запуск с PYTHONPATH той же папки): перед каждым письмом перепроверяет ячейку H, ставит блокировку «Отправляю (ДД.ММ)», отправляет, затем «Отправлено (ДД.ММ)»; при ошибке возвращает «Готов к отправке». **Агентствам не рассылать.** В `send_batch.py`, `send_hot.py`, `send_one.py` и `collect_leads.py` стоят фильтры: agency-слова в имени/описании/питче, агентские домены, и общий inbox на агентском домене. Перед ручной отправкой тоже проверять, что контакт — автор/команда канала, а не агентство/MCN/продакшн. 30.11 отправлено 10 писем (строки 8, 9, 11, 15–21) + 1 доп. 01.12 Antigravity отправил 20 писем с `redqyb@gmail.com` (строки 22–26, 37–50, 101) и после запуска `https://theonlythumbs.github.io/` + подключения `theonlythumbs@gmail.com` обновил ссылки во всех неотправленных строках/шаблонах и отправил оставшиеся 8 писем (строки 102–109, №101–108) уже с `theonlythumbs@gmail.com`. Всего отправлено по обеим вкладкам: **70** писем (59 в «Базе лидов» + 11 в «YT Jobs (Тёплые)»).
- Аналитика: доступ через Apps Script-bridge, рабочий URL `https://script.google.com/macros/s/AKfycbzyR1pWtZDK5m0Oze6ZQlimOhweuaR6hbrgajRwyYpAKulCp9ZQeN2XH7NRtkyNxxQ0/exec`. GA4-свойство ID `566113203` (аккаунт `417623928`), measurement ID `G-9N1HGB24EK`, GTM `GTM-5VK5MXCQ`. Отчёт `runReport` проверен: сессии/активные пользователи за 28–30.11 (19/16, 14/10, 4/4). Старый bridge `AKfycbypl-...` не работает — использовать новый идентификатор.
- Apps Script-проект: `Code.gs` сам делает REST-запросы с `ScriptApp.getOAuthToken()`, в `appsscript.json` declarative oauthScopes: analytics.readonly + script.external_request + userinfo.email. Analytics Data API включён через «Сервисы» (+ → Google Analytics Data API → v1beta).
- Отчёт «только живые люди»: `~/.local/share/yt-thumbnails-tools/analytics_humans.py` (запуск через venv). Правила отсева: 800x600 (headless), 375x667/1024x1024 на mobile (эмулятор), iOS c 1920x1080, одиночный просмотр <60с без engagement, русский язык браузера = свои (флаг `--include-own` чтобы включить их обратно). Флаг `--excluded` показывает причины.
- Анализ трафика (02.12): GA4-свойство одно и объединяет старый и новый домены. За 1 декабря: `theonlythumbs.github.io` — 15 сессий / 14 пользователей / 16 просмотров, `redqyb-lgtm.github.io` — 5 / 3 / 3. За 2 декабря в GA4 пока нет строк. После фильтра ботов/своих — 5 внешних сессий, прошедших фильтр (Chrome/Win 1920x1080 — 2 по 0 с, Safari/iOS 402x874 — 2 по 5 с, Android WebView 1280x720 — 1 с 12 с), все 01.12. Geo в GA4 неверное: русскоязычные определяются как США/UK, поэтому отсекать по стране нельзя.
- Сторож живых посетителей: `~/.local/share/yt-thumbnails-tools/human_watch.py`. Опрашивает GA4 через bridge, группирует строки в бакеты «дата+час+минута+страна+город+разрешение», отсеивает ботов и свои сессии, при совпадении шлёт письмо на `redqyb@gmail.com` + всплывающее уведомление через `notify-send`. Состояние (что уже видел) — `human_watch_state.json`, журнал — `human_watch.log`. Флаги: `--dry`, `--show-all`, `--window N`, `--test`, `--reset`.
- Автозапуск: `human-watch.timer` (user systemd) каждые 30 минут, окно 90 минут; сервис `human-watch.service`. Проверка: `systemctl --user list-timers human-watch.timer`, журнал: `journalctl --user -u human-watch.service -n 20`.
- Критерии «человек» в стороже: есть событие `scroll` / `thumbnail_open` / `contact_click` / `mobile_feed_preview`; либо ≥20 с вовлечённого времени; либо ≥2 просмотра и ≥10 с. Русский язык браузера = свой (не тревожит). 800x600, 375x667, 1024x1024 и iOS с 1920x1080 = бот.
- 01.12 проверка: два захода из Индии (Бенгалуру 17:18 и Мумбаи 18:21 по времени свойства) по ссылке `?ref=aditya-singh-fitness` — по 5 с, 0 вовлечённости, одинаковый профиль iPhone 16 Pro / Safari / 402x874. Вердикт: почтовый сканер, а не люди. Пробное уведомление сторожа отправлено, id `1a22e3a4f11e140b`.
- Google Search Console: старый ресурс `https://redqyb-lgtm.github.io/` подтверждён файлом `googlee91caf89808d382c.html` (файл оставлен в ветке редиректа `old-origin`). Новый сайт `https://theonlythumbs.github.io/` можно добавить в Search Console вручную (для него `sitemap.xml` и `robots.txt` уже лежат в `main` и ведут на `https://theonlythumbs.github.io/sitemap.xml`).
- Search Console API и Site Verification API недоступны: OAuth-клиент Gemini CLI принадлежит проекту `1087654160852`, а в нём эти API выключены и включить их нельзя. OAuth-вход при этом работает: токен со scope `webmasters` + `siteverification` сохранён в `~/.config/yt-thumbnails/secrets/searchconsole_token.json`, скрипты `~/.local/share/yt-thumbnails-tools/searchconsole_auth.py` и `searchconsole.py` готовы, но команды `list/add/token/verify` вернут 403, пока API не включён в доступном проекте.
- Sitemap и robots.txt обновлены на `https://theonlythumbs.github.io/` (`sitemap.xml` + `robots.txt` в корне репозитория на `main`). Карту `https://theonlythumbs.github.io/sitemap.xml` можно отправить в Search Console вручную (раздел Sitemaps).
- Сторож ответов Gmail: `~/.local/share/yt-thumbnails-tools/reply_watch.py` + `reply-watch.timer` (каждые 15 мин). Шлёт в `@redqyb_watch_bot` только реальные ответы на рассылку (совпадение по ветке отправленного письма или email из таблицы лидов, с фильтром от `noreply`, `mailer-daemon`, `List-Unsubscribe`, `Auto-Submitted`).
- Автосинхронизация агентов: `AGENTS.md` в корне + глобальный skill `~/.gemini/config/skills/vladimir-thumbnails-sync/SKILL.md` + `~/.local/share/yt-thumbnails-tools/sync_repos.sh` (запускается по обращению к проекту, без фонового таймера).
- Управление обоими сторожами: `watch_ctl` (симлинк на `~/.local/share/yt-thumbnails-tools/watch_ctl.sh`). Команды: `on`, `off`, `status`, `remove` (управляют `human-watch.timer` и `reply-watch.timer`).
- Уведомления сторожа: основной канал — Telegram (`secrets/telegram_bot.txt` + `secrets/telegram_chat.txt`, настройка через `telegram_setup.py`), резерв — письмо на `redqyb@gmail.com`, плюс `notify-send`. Если Telegram настроен и отправился, письмо не дублируется.
- Telegram настроен 01.12: бот `@redqyb_watch_bot`, чат `Vladimir_Kharlov` id `491151755`. Проверка доставки прошла, сообщение id 2; тест сторожа ушёл в Telegram.
- Общая отправка в того же бота: команда `notify "текст"` (симлинк на `~/.local/share/yt-thumbnails-tools/notify.py`). Работает для любых уведомлений без новой настройки. Ключи читает из тех же двух файлов.
- Аватарка бота нарисована вектором: `~/.local/share/yt-thumbnails-tools/bot_avatar.svg` + `bot_avatar.png` (512x512), копия в `~/Загрузки/redqyb_watch_bot_avatar.png`. Ставится через @BotFather → `/setuserpic` (у Bot API нет метода смены аватарки). Нейросетевая генерация недоступна — на счету OpenCode нет кредитов на image-модели.
- Секреты (ключи, `.env`, JSON сервисного аккаунта) хранить вне git и не вставлять в чат.

## Что проверить дальше

- [ ] Войти в Google в браузере OpenCode (Gmail + Таблицы).
- [ ] Открыть таблицу, найти лист с настройками рассылки и столбец «отправлено».
- [ ] Выяснить, как именно отправляются письма (вручную / Apps Script / другой сервис).
- [ ] При изменениях на сайте синхронизировать ветки по правилам выше.
