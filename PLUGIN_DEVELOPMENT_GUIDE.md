# Руководство по разработке плагинов для ExteraGram

## Введение
Система плагинов ExteraGram позволяет расширять функциональность клиента Telegram, используя язык Python.
Это достигается благодаря интеграции **Chaquopy** (Python SDK для Android) и механизма хуков **Xposed**.

## 1. Структура плагина
Плагин представляет собой один файл с расширением `.plugin` (Python-скрипт).

### Обязательные метаданные
```python
__id__ = "my_unique_plugin_id"
__name__ = "My Plugin Name"
__version__ = "1.0.0"
__author__ = "@your_username"
__description__ = "Short description"
__min_version__ = "11.12.0"
__icon__ = "packname/0"
```

## 2. Основной класс плагина
```python
from base_plugin import BasePlugin

class MyPlugin(BasePlugin):
    LOG_TAG = "[MyPlugin]"

    def on_plugin_load(self):
        super().on_plugin_load()
        self.log(f"{self.LOG_TAG} Loaded!")

    def on_plugin_unload(self):
        self.log(f"{self.LOG_TAG} Unloading...")
```

## 3. Интерфейс настроек (Settings UI)
```python
from ui.settings import Header, Switch, Text, Selector

def create_settings(self):
    return [
        Header("General"),
        Switch(key="is_enabled", text="Enable Plugin", default=True),
        Selector(key="mode", text="Mode", items=["Simple", "Advanced"], default=0),
        Text(text="Click Me", on_click=self.on_click_action)
    ]
```

## 4. Взаимодействие с Telegram API
```python
from org.telegram.messenger import MessagesController, NotificationCenter, UserConfig
from client_utils import run_on_ui_thread
```

## 5. Хуки (Hooks)
### Типы хуков
1. **Сетевые хуки** — перехват запросов/ответов TL-схемы
2. **Хуки отправки сообщений**

```python
def on_send_message_hook(self, account, params):
    if params.message.startswith(".command"):
        return HookResult(strategy=HookStrategy.CANCEL)
    return HookResult()
```

## 6. Меню и Действия
```python
self.add_menu_item(MenuItemData(
    menu_type=MenuItemType.CHAT_ACTION_MENU,
    text="My Action",
    on_click=self.handle_action
))
```

## 7. Практические советы
- **Hot Reload**: файлы плагинов обновляются при сохранении (с Developer Mode)
- **Сеть**: всегда используйте `run_on_queue` для запросов
- **Размер плагина**: не тащите тяжелые библиотеки

## 8. Примеры
### Перехват и модификация сообщения
```python
def on_send_message_hook(self, account, params):
    if "badword" in params.message:
        params.message = params.message.replace("badword", "****")
        return HookResult(strategy=HookStrategy.MODIFY, params=params)
    return HookResult()
```

### Показ уведомления
```python
from ui.bulletin import BulletinHelper
BulletinHelper.show_success("Done!")
BulletinHelper.show_error("Error")
```

### Типы меню
- `MAIN_MENU` — боковое меню
- `CHAT_ACTION_MENU` — меню чата (три точки)
- `MESSAGE_CONTEXT_MENU` — контекстное меню сообщения
- `USER_PROFILE_MENU` — меню профиля
