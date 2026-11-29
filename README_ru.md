# GhostWire

**Anti-DPI protection for Telegram.**

GhostWire — это конфигурируемый прокси-сервер, который преобразует SOCKS5-соединения в трафик Telegram, обеспечивая защиту от анализа трафика (anti-DPI). Библиотека предоставляет FFI C/C++ API для интеграции в проекты на C, C++, Python, Kotlin, Swift и других языках.

---

## Что такое GhostWire?

GhostWire — это **бинарная библиотека**, а не самостоятельное приложение. Она встраивается в ваши проекты и предоставляет:

- **SOCKS5 proxy** — принимает стандартные SOCKS5-соединения
- **Туннель** — преобразует трафик для обхода DPI
- **Статистику в реальном времени** — мониторинг подключений, трафика и ошибок
- **Кроссплатформенность** — Windows, Linux, macOS, Android, iOS

---

## Для кого этот репозиторий?

Репозиторий **GhostWire.dist** — это публичный канал распространения **готовых бинарных артефактов**. Он **не содержит исходный код** библиотеки.

Здесь вы найдёте:

| Раздел | Описание |
|---|---|
| [GitHub Releases](https://github.com/momentics/GhostWire.dist/releases) | Готовые бинарные файлы для всех поддерживаемых платформ |
| [`docs/abi-policy.md`](docs/abi-policy.md) | Полная документация по FFI C/C++ API с примерами для C, C++, Python |
| [`docs/platform-matrix.md`](docs/platform-matrix.md) | Матрица поддерживаемых платформ и архитектур |
| [`docs/LICENSE`](docs/LICENSE) | Лицензионное соглашение |
| [`example/`](example/) | Пример на Python с конфигурацией и библиотеками GhostWire 1.0.12 для Windows и Linux x86_64 |
| [`install/`](install/) | Скрипты для программного скачивания релизов |

---

## Быстрый старт

### 1. Скачайте релиз

Перейдите на страницу [Releases](https://github.com/momentics/GhostWire.dist/releases) и выберите последнюю версию.

Или используйте скрипты автоматической установки:

**PowerShell (Windows):**

```powershell
.\install\fetch.ps1 -Version 1.0.12 -Asset ghostwire-1.0.12-windows-x86_64.zip
```

**Командная оболочка (Linux x86_64)**

```bash
sh ./install/fetch.sh 1.0.12 ghostwire-1.0.12-linux-x86_64.tar.gz
```

Имена архивов и контрольные суммы SHA-256 для всех платформ указаны в
[матрице платформ](docs/platform-matrix.md).

### 2. Подключите библиотеку

Распакуйте архив для вашей платформы. Для C и C++ используйте `include/ghostwire.h` из архива.
Запускайте примеры из каталога с библиотекой и файлом `config.json`.
Для начала можно взять [пример конфигурации](example/config.json).

**C (минимальный пример):**

```c
#include <stdio.h>
#include "ghostwire.h"

int main(void) {
    GwProxy* proxy = ghostwire_proxy_create_from_file("config.json");
    if (!proxy) return 1;

    if (ghostwire_proxy_start(proxy) != 0) {
        ghostwire_proxy_free(proxy);
        return 1;
    }
    puts("Proxy running. Press Enter to stop.");

    getchar();  /* Работает, пока не нажмёте Enter */

    ghostwire_proxy_stop(proxy);
    ghostwire_proxy_free(proxy);
    return 0;
}
```

**Python (ctypes):**

```python
import ctypes
import sys
from pathlib import Path

names = {"win32": "ghostwire.dll", "darwin": "libghostwire.dylib"}
lib = ctypes.CDLL(str(Path.cwd() / names.get(sys.platform, "libghostwire.so")))
lib.ghostwire_proxy_create_from_file.argtypes = [ctypes.c_char_p]
lib.ghostwire_proxy_create_from_file.restype = ctypes.c_void_p
lib.ghostwire_proxy_start.argtypes = [ctypes.c_void_p]
lib.ghostwire_proxy_start.restype = ctypes.c_int
lib.ghostwire_proxy_stop.argtypes = [ctypes.c_void_p]
lib.ghostwire_proxy_stop.restype = None
lib.ghostwire_proxy_free.argtypes = [ctypes.c_void_p]
lib.ghostwire_proxy_free.restype = None

proxy = lib.ghostwire_proxy_create_from_file(b"config.json")
if not proxy:
    raise RuntimeError("Failed to load config.json")

try:
    if lib.ghostwire_proxy_start(proxy) != 0:
        raise RuntimeError("Failed to start the proxy")
    try:
        input("Proxy running. Press Enter to stop.")
    finally:
        lib.ghostwire_proxy_stop(proxy)
finally:
    lib.ghostwire_proxy_free(proxy)
```

Полные примеры для C, C++ и Python — в [`docs/abi-policy.md`](docs/abi-policy.md).

### 3. Настройте Telegram Desktop

После запуска GhostWire:

1. **Telegram Desktop → Settings → Advanced → Connection Type**
2. Выберите **SOCKS5**
3. Укажите:
   - **Server:** `127.0.0.1`
   - **Port:** `1080` (или ваш порт из `config.json`)
   - **Login / Password:** оставьте пустыми
4. Нажмите **Save**

---

## Поддерживаемые платформы

| Платформа | Архитектура | Формат | Статус (1.0.12) |
|---|---|---|---|
| **Windows** | x86_64 | `.dll` | ✅ Windows 7 SP1 и новее |
| **Linux** | x86_64 | `.so` | ✅ glibc 2.30 и новее |
| **macOS** | x86_64 | `.dylib` | ✅ |
| **macOS** | aarch64 (Apple Silicon) | `.dylib` | ✅ |
| **Android** | arm64-v8a | `.so` | ✅ |
| **Android** | armeabi-v7a | `.so` | ⏳ нет в текущем релизе |
| **Android** | x86_64 | `.so` | ⏳ нет в текущем релизе |
| **Android** | x86 | `.so` | ⏳ нет в текущем релизе |
| **iOS** | arm64 (device) | `.a` | ✅ |
| **iOS** | arm64 (simulator) | `.a` | ⏳ нет в текущем релизе |
| **iOS** | x86_64 (simulator) | `.a` | ⏳ нет в текущем релизе |

Подробности — в [`docs/platform-matrix.md`](docs/platform-matrix.md).

---

## API Overview

Библиотека предоставляет **C API** через заголовочный файл `ghostwire.h`:

| Функция | Описание |
|---|---|
| `ghostwire_proxy_create(json)` | Создать прокси из JSON-строки конфигурации |
| `ghostwire_proxy_create_from_file(path)` | Создать прокси из файла конфигурации |
| `ghostwire_proxy_start(proxy)` | Запустить SOCKS5-сервер |
| `ghostwire_proxy_stop(proxy)` | Остановить SOCKS5-сервер |
| `ghostwire_proxy_free(proxy)` | Освободить ресурсы |
| `ghostwire_proxy_get_state(proxy)` | Получить состояние (OFFLINE / ONLINE / DEGRADED) |
| `ghostwire_proxy_get_stats(proxy, &out)` | Получить статистику (подключения, трафик, ошибки) |

Все функции безопасны для вызова из C++ (`extern "C"`).

Полная документация с примерами интеграции для **C**, **C++**, **Python**, **Android (JNI/Kotlin)** и **iOS (Swift)** — в [`docs/abi-policy.md`](docs/abi-policy.md).

---

## Конфигурация

GhostWire работает в связке с файлом `config.json`, который определяет:

- `datacenters` — список дата-центров Telegram: WebSocket-эндпоинты
  (hostname, media hostname, path, порт, протокол) и закреплённые IP-эндпоинты
  с SNI
- `ip_detection` — IP-диапазоны Telegram (CIDR) и сопоставление IP → DC,
  используемое для маршрутизации и проверок доступности

Рабочий пример конфигурации —
[`example/config.json`](example/config.json).

В 1.0.12 таймаут подключения к WebSocket по умолчанию составляет 2 секунды.
Доступность IP оценивается отдельно для каждого дата-центра. [Заметки к релизу](https://github.com/momentics/GhostWire.dist/releases/tag/1.0.12)

---

## Лицензия

Библиотека распространяется **бесплатно** в бинарном виде и может использоваться в личных и коммерных проектах.

**Что разрешено:**

- ✅ Свободно распространять бинарные файлы
- ✅ Использовать в личных и коммерческих проектах без дополнительных отчислений

**Что запрещено:**

- ❌ Реверс-инжиниринг, декомпиляция, дизассемблирование
- ❌ Попытки получения исходного кода
- ❌ Создание производных работ на основе исходного кода

Полный текст лицензии — в [`docs/LICENSE`](docs/LICENSE).

---

## Структура репозитория

```
.
├── README.md                 ← Этот файл
├── README_ru.md              ← Русская версия
├── docs/
│   ├── abi-policy.md         ← Документация по FFI API с примерами
│   ├── platform-matrix.md    ← Матрица платформ
│   └── LICENSE               ← Лицензия
├── example/
│   ├── config.json           ← Рабочий пример конфигурации
│   ├── ghostwire.dll         ← Готовая библиотека (Windows)
│   ├── libghostwire.so       ← Готовая библиотека (Linux)
│   ├── ghostwire.py          ← Полноценный Python-обёртка
│   └── test_proxy.py         ← Запускаемый тест/мониторинг
├── install/
│   ├── fetch.ps1             ← PowerShell-скрипт для скачивания релизов
│   └── fetch.sh              ← Bash-скрипт для скачивания релизов
└── manifests/                ← Метаданные для CI/CD
```

---

## Вопросы и обратная связь

По вопросам лицензирования, баг-репортам и предложениям обращайтесь через [Issues](https://github.com/momentics/GhostWire.dist/issues) или напрямую к @momentics.
