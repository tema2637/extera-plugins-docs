# Документация разработчика ExteraGram

## 1. Введение
ExteraGram — это экспериментальный сторонний клиент Telegram для Android, основанный на DrKLO/Telegram.
Ключевая особенность — поддержка плагинов на Python через интеграцию Chaquopy и систему хуков (вдохновлено Aliucord).

## 2. Архитектура проекта

### 2.1. Основные компоненты (Telegram Fork)
- **TMessagesProj**: Основной модуль приложения
- **TLRPC**: Слой данных. Java-классы протокола MTProto
- **MessagesController**: "Мозг" приложения. Синглтон для каждого аккаунта
- **ChatActivity**: Основной UI-фрагмент экрана чата

### 2.2. Система плагинов (ExteraGram Engine)
- **Chaquopy**: Запуск Python 3.11 внутри Android
- **Xposed / Aliucord Hooks**: Перехват вызовов Java-методов

## 3. Разработка плагинов

### 3.1. Структура плагина (.plugin)
Метаданные: `__id__`, `__name__`, `__version__`, `__description__`, `__author__`, `__min_version__`

### 3.2. Жизненный цикл
- `on_plugin_load()` — при включении или старте
- `on_plugin_unload()` — при выключении
- `on_app_event(event_type)` — START, STOP, PAUSE, RESUME

### 3.3. Хуки
- `on_send_message_hook` — перехват отправки сообщений
- API Request Hooks (`add_hook`) — перехват TL-запросов
- Update Hooks — перехват обновлений с сервера

### 3.4. UI и Потоки
- Сеть: `run_on_queue()`
- UI: `run_on_ui_thread()`
- Диалоги: `AlertDialogBuilder`

## 4. Глубокий анализ ядра

### 4.1. MessagesController
- Синглтон для каждого аккаунта
- Хранилище: `chats`, `users` (ConcurrentHashMap)
- Очереди обновлений: `updatesQueueChannels`, `updatesQueueSeq`
- Конфигурация: `appConfig`

### 4.2. ChatActivity
- `ChatActivityAdapter` — адаптер RecyclerListView
- `ChatMessageCell` — кастомный View для отрисовки сообщений
- Обработка свайпов, нажатий, цитирования

### 4.3. Взаимодействие Плагина и Ядра
Плагин (Python) → Chaquopy Bridge → Java Hook → SendMessagesHelper → TLRPC → ConnectionsManager → TCP Socket

## 5. Полезные ссылки
- [Telegram API](https://core.telegram.org/)
- [DrKLO/Telegram](https://github.com/DrKLO/Telegram)
- [Chaquopy](https://chaquo.com/chaquopy/)
