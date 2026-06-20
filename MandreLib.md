# MandreLib — Универсальная библиотека для exteraGram

Готовые решения для разработки плагинов: сохранение данных, UI, команды, планировщик и многое другое.

## Быстрый старт

```python
from mandre_lib import Mandre, MandreData, MandreUI
from base_plugin import BasePlugin

class MyPlugin(BasePlugin):
    def on_plugin_load(self):
        Mandre.use_persistent_storage(self)
        Mandre.register_command(self, "hello", self.cmd_hello)
        Mandre.register_command(self, "device", self.cmd_device)
        self.log("Плагин загружен!")
```

## Основные возможности

### 💾 Персистентное хранилище
Автоматическое сохранение данных на диск с поддержкой JSON.
```python
Mandre.use_persistent_storage(self)
count = self.get_setting("counter", 0)
self.set_setting("counter", count + 1)
```

### 🗄️ SQL KV-хелперы
Быстрое хранилище ключ-значение в БД приложения.
```python
Mandre.sql_init_kv(plugin_id, "my_table")
Mandre.sql_kv_set(plugin_id, "key", "value", "my_table")
value = Mandre.sql_kv_get(plugin_id, "key", "my_table")
count = Mandre.sql_kv_get_int(plugin_id, "counter", 0, "my_table")
Mandre.sql_kv_delete_prefix(plugin_id, "prefix_", "my_table")
```

### 🔔 Системные уведомления
```python
Mandre.Notification.show_simple("Title", "Message")
```

### 🧩 PIP-менеджер
Установка Python-пакетов в Android-окружении.

### 🕸️ Веб-рендеринг
Рендеринг HTML в PNG через WebView.

### 🎨 UI компоненты
```python
from mandre_lib import MandreUI

# Диалог с выбором
MandreUI.show(
    title="Выберите действие",
    items=["Первое", "Второе", "Третье"],
    on_select=lambda index, text: handle_select(index, text)
)

# Ripple эффект
MandreUI.ripple(vibrate=True)

# Селектор чатов
MandreUI.select_chat(
    title="Выберите чат",
    on_select=lambda chat_info: handle_chat(chat_info)
)

# Навигационная панель
MandreUI.setup_settings_bottom_bar(
    plugin_instance=self,
    items=[{"text": "Основные", "icon": "msg_settings", "on_click": lambda: toggle(0)}],
    active_index_key="current_tab",
    bg_color=some_color,
    active_color=some_color,
    inactive_color=some_color
)
```

### ⚡ Система команд
```python
Mandre.register_command(self, "hello", self.cmd_hello)

def cmd_hello(self, plugin, args, params):
    """Команда .hello"""
    MandreUI.show(title="Привет!", items=["Option 1", "Option 2"], on_select=...)
    return None  # сообщение не отправится

def on_send_message_hook(self, params):
    return Mandre.handle_outgoing_command(params) or HookResult()
```

### ⏰ Планировщик задач
```python
Mandre.schedule_task(self, "task_name", interval_seconds=30, callback=self.my_task)

def my_task(self):
    self.log("Task executed")

def on_plugin_unload(self):
    Mandre.cancel_task(self, "task_name")
```

### 📱 MandreDevice
```python
info = Mandre.Device.get_simple_info()
params["message"] = f"📱 {info}"
```

### 🔗 Deep Linking
Пользовательские ссылки tg://

### 📤 MandreShare
Отправка текста и файлов через системный диалог Android.

### 🔐 Аутентификация
Запрос подтверждения личности.

### 🌍 Локализация
Автоматический перевод на язык пользователя.

## Синтетические каналы (Synthetic Channels)
```python
Mandre.register_synthetic_channel(
    channel_id=777777777,
    title="Уведомления плагина",
    megagroup=False,
    broadcast=True
)
```

## Файловая структура
Все файлы сохраняются в:
```
/storage/emulated/0/Android/data/org.telegram.messenger/files/exteraGram/plugins_data/<plugin_id>/
```
