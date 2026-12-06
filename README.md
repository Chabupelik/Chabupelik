<div align="center">

# Chabupelik

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&duration=2500&pause=1000&color=58A6FF&center=true&vCenter=true&width=550&lines=Python+Backend+Developer;FastAPI+%E2%80%A2+PostgreSQL+%E2%80%A2+Redis+%E2%80%A2+Docker;REST+API+%E2%80%A2+WebSockets+%E2%80%A2+Async+Systems" alt="Typing SVG" />
</a>

<p align="center">
  Backend-разработчик на Python. Проектирую REST API и WebSocket-сервисы,<br/>
  работаю с PostgreSQL, Redis, S3-хранилищами и деплоем в Docker.
</p>

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=python,fastapi,postgres,redis,docker,linux,nginx,git&theme=dark" alt="Tech Stack" />
  </a>
</p>

---

</div>

### 🛠️ Стек технологий

- **Бэкенд:** `Python 3.12` • `FastAPI` • `Pydantic v2` • `REST API` • `WebSockets` • `SSE` • `Aiogram 3`
- **Базы данных и хранилища:** `PostgreSQL` • `SQLAlchemy 2.0 (asyncpg)` • `Alembic` • `Redis` • `MinIO (S3)`
- **Инфраструктура и инструменты:** `Docker` • `Docker Compose` • `Nginx` • `Linux` • `GitHub Actions` • `Ruff` • `Mypy`

---

### 🚀 Проекты

### 📚 [StudyManager](https://github.com/Chabupelik/StudyManager)
**Платформа учёта расписания, посещаемости и дежурств для Telegram Mini App и VK Mini App.**

<p>
  <img src="https://img.shields.io/badge/FastAPI-161b22?style=flat-square&logo=fastapi&logoColor=009688" />
  <img src="https://img.shields.io/badge/PostgreSQL-161b22?style=flat-square&logo=postgresql&logoColor=4169E1" />
  <img src="https://img.shields.io/badge/Redis-161b22?style=flat-square&logo=redis&logoColor=DC382D" />
  <img src="https://img.shields.io/badge/WebSockets-161b22?style=flat-square&logo=socketdotio&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-161b22?style=flat-square&logo=docker&logoColor=2496ED" />
  <img src="https://img.shields.io/badge/Nginx-161b22?style=flat-square&logo=nginx&logoColor=009639" />
  <img src="https://img.shields.io/badge/Vue_3-161b22?style=flat-square&logo=vuedotjs&logoColor=4FC08D" />
</p>

- **Архитектура и синхронизация:** разделение на роутеры, сервисы, репозитории (`SQLAlchemy asyncpg`) и схемы `Pydantic v2`; рассылка изменений посещаемости, замен и дежурств подключённым клиентам по `/ws`.
- **Авторизация и роли:** проверка криптографических подписей `Telegram initData` и параметров запуска `VK Mini Apps` (`HMAC-SHA256`), независимые роли по группам (`curator`, `headman`, `deputy`, `student`) и кэш прав в Redis с `redis.lock`.
- **Интеграции:** воркер на `Aiogram 3` + `VK LongPoll` с двусторонним мостом сообщений (текст, ответы, альбомы, редактирование) между чатами Telegram и ВКонтакте и выгрузкой месячных ведомостей в `.xlsx` (`openpyxl`).

---

### 🌾 [AgroMachines](https://github.com/Chabupelik/AgroMachines)
**Каталог сельскохозяйственной техники с обработкой заявок в Telegram и админ-панелью с RBAC.**

<p>
  <img src="https://img.shields.io/badge/FastAPI-161b22?style=flat-square&logo=fastapi&logoColor=009688" />
  <img src="https://img.shields.io/badge/PostgreSQL-161b22?style=flat-square&logo=postgresql&logoColor=4169E1" />
  <img src="https://img.shields.io/badge/Redis-161b22?style=flat-square&logo=redis&logoColor=DC382D" />
  <img src="https://img.shields.io/badge/MinIO_S3-161b22?style=flat-square&logo=minio&logoColor=C72C48" />
  <img src="https://img.shields.io/badge/Docker-161b22?style=flat-square&logo=docker&logoColor=2496ED" />
  <img src="https://img.shields.io/badge/Nginx-161b22?style=flat-square&logo=nginx&logoColor=009639" />
  <img src="https://img.shields.io/badge/Vue_3-161b22?style=flat-square&logo=vuedotjs&logoColor=4FC08D" />
</p>

- **Заявки и Telegram-бот:** проверка Cloudflare Turnstile и валидация телефонов (`phonenumbers`), защита от дублей активных заявок частичным уникальным индексом PostgreSQL (`uniq_active_phone`), отправка уведомлений в `BackgroundTasks` и атомарный захват заявки менеджером через Redis-лок и вебхук.
- **Авторизация и аудит:** хэширование паролей через `Argon2`, `HttpOnly` refresh-токены с ротацией и blacklist в Redis, ролевая модель (`SUPERADMIN`, `ADMIN`, `EDITOR`, `MANAGER`) и журнал действий `audit_logs`.
- **Медиа и кэш:** конвертация загружаемых фото в WebP (`Pillow` в `asyncio.to_thread`) с хранением в `MinIO S3`, кэширование каталога в Redis с распределённой блокировкой и fixed-window rate-limiting.

---

### 🛡️ [Wispr](https://github.com/Chabupelik/Wispr)
**Десктопный браузер для Windows с маскировочной оболочкой и изолированной сессией поверх WISP-туннеля.**

<p>
  <img src="https://img.shields.io/badge/Fastify-161b22?style=flat-square&logo=fastify&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-161b22?style=flat-square&logo=postgresql&logoColor=4169E1" />
  <img src="https://img.shields.io/badge/Redis-161b22?style=flat-square&logo=redis&logoColor=DC382D" />
  <img src="https://img.shields.io/badge/WebSockets-161b22?style=flat-square&logo=socketdotio&logoColor=white" />
  <img src="https://img.shields.io/badge/Rust-161b22?style=flat-square&logo=rust&logoColor=white" />
  <img src="https://img.shields.io/badge/Tauri-161b22?style=flat-square&logo=tauri&logoColor=24C8DB" />
  <img src="https://img.shields.io/badge/Docker-161b22?style=flat-square&logo=docker&logoColor=2496ED" />
</p>

- **Криптография и вход:** zero-knowledge аутентификация по одноразовому коду из Telegram-бота (`Aiogram 3`) через `SPAKE2` (`Ed25519`), вывод отдельных сессионных ключей через `HKDF-SHA256` (`AES-256-GCM` / `HMAC-SHA256`) и затирание буферов в Rust через `zeroize`.
- **Туннель и сетевая изоляция:** локальный loopback-прокси на стороне Rust с killswitch (`502` при обрыве сокета), мультиплексирование TCP-потоков по протоколу WISP поверх WebSocket (`Fastify`), отключение QUIC и non-proxied WebRTC UDP, фильтр SSRF на шлюзе.
- **Клиент и управление:** раздельные профили `WebView2` в режиме `InPrivate` с очисткой при закрытии и удалённые команды управления (`find`, `norm`, `del`) по SSE из админ-панели бота.

---

### 🖥️ [Deskrift](https://github.com/Chabupelik/Deskrift)
**Self-hosted система удалённого рабочего стола для Windows с доступом через браузер.**

<p>
  <img src="https://img.shields.io/badge/Go-161b22?style=flat-square&logo=go&logoColor=00ADD8" />
  <img src="https://img.shields.io/badge/C++17-161b22?style=flat-square&logo=cplusplus&logoColor=00599C" />
  <img src="https://img.shields.io/badge/FastAPI-161b22?style=flat-square&logo=fastapi&logoColor=009688" />
  <img src="https://img.shields.io/badge/Redis-161b22?style=flat-square&logo=redis&logoColor=DC382D" />
  <img src="https://img.shields.io/badge/WebSockets-161b22?style=flat-square&logo=socketdotio&logoColor=white" />
  <img src="https://img.shields.io/badge/Vue_3-161b22?style=flat-square&logo=vuedotjs&logoColor=4FC08D" />
  <img src="https://img.shields.io/badge/Docker-161b22?style=flat-square&logo=docker&logoColor=2496ED" />
</p>

- **Видеопайплайн:** захват экрана через `DXGI Desktop Duplication` (с fallback на `GDI BitBlt`), аппаратное кодирование в H.264 Baseline через `NVENC` или статический `OpenH264` внутри `deskrift_media.dll` и декодирование в браузере через `WebCodecs VideoDecoder`.
- **Relay и контроль задержки:** сервер на `FastAPI` + `Redis` с приоритетным каналом для ввода поверх видеопотока и сбросом устаревших дельта-кадров с принудительным запросом ключевого кадра (`FORCEIDR`) при заполнении буфера.
- **Управление и вход:** подтверждение браузерной сессии по одноразовому токену через Telegram-бота с отслеживанием статуса по SSE, поддержка нескольких мониторов и трансляция клавиш по скан-кодам (`MapVirtualKeyW` + `SendInput`).

---

### 🎓 [EduCore](https://github.com/Chabupelik/EduCore)
**Информационная система учёта контингента студентов, учебных планов и экзаменационных ведомостей.**

<p>
  <img src="https://img.shields.io/badge/FastAPI-161b22?style=flat-square&logo=fastapi&logoColor=009688" />
  <img src="https://img.shields.io/badge/PostgreSQL-161b22?style=flat-square&logo=postgresql&logoColor=4169E1" />
  <img src="https://img.shields.io/badge/Redis-161b22?style=flat-square&logo=redis&logoColor=DC382D" />
  <img src="https://img.shields.io/badge/Docker-161b22?style=flat-square&logo=docker&logoColor=2496ED" />
  <img src="https://img.shields.io/badge/Vue_3-161b22?style=flat-square&logo=vuedotjs&logoColor=4FC08D" />
  <img src="https://img.shields.io/badge/TypeScript-161b22?style=flat-square&logo=typescript&logoColor=3178C6" />
</p>

- **Кэш и конкурентность:** версионированный кэш в Redis (`VersionedCache` с атомарным `INCR` эпохи при мутациях) и многоуровневая синхронизация записи (`asyncio.Lock`, Redis Lua-мьютекс, `pg_advisory_xact_lock`, `SELECT ... FOR UPDATE`).
- **Учёт и отчётность:** иерархия `отделения → специальности → группы → студенты`, ведение учебных планов, групповых ведомостей с учётом пересдач и выгрузка 5 видов отчётов в `.xlsx` (`openpyxl`).
- **Безопасность:** сессии в Redis с `httpOnly` cookie, хэширование паролей `Argon2id`, проверка `Origin`/`Referer` для изменяющих запросов, ролевая модель (`admin`, `staff`, `viewer`) и журнал аудита.

---

### 🧠 [Kortex](https://github.com/Chabupelik/Kortex)
**Личный ИИ-ассистент в Telegram с гибридной RAG-памятью, доменным роутингом тулов и голосовым вводом.**

<p>
  <img src="https://img.shields.io/badge/Python_3.12-161b22?style=flat-square&logo=python&logoColor=3776AB" />
  <img src="https://img.shields.io/badge/Aiogram_3-161b22?style=flat-square&logo=telegram&logoColor=26A5E4" />
  <img src="https://img.shields.io/badge/PostgreSQL-161b22?style=flat-square&logo=postgresql&logoColor=4169E1" />
  <img src="https://img.shields.io/badge/pgvector-161b22?style=flat-square" />
  <img src="https://img.shields.io/badge/FastEmbed_(ONNX)-161b22?style=flat-square&logo=onnx&logoColor=005CED" />
  <img src="https://img.shields.io/badge/Docker-161b22?style=flat-square&logo=docker&logoColor=2496ED" />
  <img src="https://img.shields.io/badge/GitHub_Actions-161b22?style=flat-square&logo=githubactions&logoColor=2088FF" />
</p>

- **Гибридный RAG и память:** локальные ONNX-эмбеддинги (`FastEmbed`, `multilingual-e5-small`, `384` dim) и индекс `HNSW` в `PostgreSQL pgvector`, комбинированное ранжирование (`cosine + ts_rank(russian) + ILIKE`), короткие транзакции без удержания сессий во время HTTP-вызовов и CRUD памяти с перевекторизацией (`update_memory`).
- **Оркестрация и устойчивость:** двухшаговый JSON Intent Router по 5 доменам (`memory`, `tasks`, `reminders`, `web`, `python`) с `tool_choice="required"` на целевых действиях, 12 инструментов (поиск `Tavily`/`DuckDuckGo` + `trafilatura` с SSRF-фильтром, погода `Open-Meteo`, изолированный `python -I`) и sticky failover пула API-ключей с cooldown по `retry-after`.
- **Мультимодальность и планировщик:** расшифровка голоса (`Whisper`), Vision до 3 изображений, разбор `.pdf`/`.docx`/`.pptx`/`.xlsx`/текста, буферизация пересланных пачек сообщений с inline-кнопками, поллер напоминаний (`delay_minutes`, `repeat_cron`) и утренний брифинг в `APScheduler` с рендером 3-страничной цифровой газеты (`Pillow`).
