# ReMandre v1.1 — Документация

Библиотека-плагин для Android-плагинов: скачивает и безопасно загружает `.so` (API 29+),
поднимает pip/cffi при необходимости и даёт централизованный доступ через `ReLoad.loaded_modules`.

## Компоненты

| Компонент | Назначение |
|-----------|------------|
| **ReMandreCore** | Точка входа. Читает зависимости, инициирует загрузку и инъекцию |
| **ReLoad** | Синглтон. Хранит loaded_modules и выбор пользователя |
| **ModuleGatekeeper** | Контроль доступа по `__id__` плагина |
| **NativeLinker** | Загрузчик через android_dlopen_ext или ctypes |
| **RePip** | Подготовка окружения, установка зависимостей |
| **SafeDownloader** | Stream-download, проверка сумм, атомарная замена |

## Интеграция в плагин

```python
import ReMandre

class MyPlugin(BasePlugin):
    __ReqRements__ = {
        "libfoo": "https://example.com/libfoo.so - need",
        "libbar": "https://example.com/libbar.so - optional",
    }

    def on_plugin_load(self):
        try:
            ReMandre.ReMandreCore.initialize(self)
            lib = ReMandre.ReLoad.get().loaded_modules["libfoo"]
        except Exception as e:
            pass
```

## Формат __ReqRements__
`"имя_модуля": "url - need|optional"`

- **need** — критически обязательный. Ошибка → ImportError
- **optional** — пользователь может отключить в UI

## Процесс initialize()
1. Ожидание готовности CFFI (`_CFFI_READY`)
2. Чтение и валидация `__ReqRements__`
3. Вызов `DependencyProgressSheet` если файлов нет локально
4. Скачивание через `SafeDownloader` (потоково + атомарно)
5. Линковка через `NativeLinker` → сохранение в `ReLoad._storage`

## Файловая структура
```
files/remandre_modules/
├── libfoo.so
├── libbar.so
├── user_choices.json
├── pip_core/
│   └── wheels/
└── site-packages/
```

## Safe Mode
Если `ExteraConfig.pluginsSafeMode == true`:
- `NativeLinker.load()` — блокируется загрузка нативного кода
- `RePip.bootstrap()` — отменяется установка
- `ReMandreCore.initialize()` — прерывает флоу без ошибок

## Требования
- Android API 29+
- Pip, cffi, pycparser устанавливаются из wheel-файлов
