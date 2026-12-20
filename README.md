# NUAR Mobile Launcher

Лаунчер для **NUAR Mobile** (CRMP / Black Russia style) на Kotlin.

## Возможности
- Splash + экран запуска с **реальными** проверками: античит, клиент (установлен / актуален), сервер (онлайн, свободные места)
- Ник, авторизация / гость
- Список серверов из JSON по ссылке (+ кеш), **реальные онлайн и пинг**, добавление своих серверов (долгое нажатие удаляет)
- Обновление клиента: скачивание APK, проверка sha256, установка
- Настройки графики (FPS, тени, сглаживание, дальность) передаются клиенту при запуске
- Запуск клиента `com.nuar.client` с ником и сервером; 32-bit и 64-bit

**Худ, кнопки ходьбы/прыжка, мини-карта — не в лаунчере, а в игровом клиенте** (проект `NuarClient`, Godot).
Лаунчер только готовит запуск и стартует клиент.

## Настройка под себя
| Что | Где |
|-----|-----|
| Package клиента | `Anticheat.GAME_PACKAGE` (= `package/unique_name` в export_presets.cfg клиента) |
| Список серверов | `strings.xml` -> `servers_url` (ссылка на JSON) или запасной список в `ServerRepository.kt` |
| Обновления клиента | `strings.xml` -> `update_url` (ссылка на version.json) |
| Discord / новости | `strings.xml` |

**servers.json** (выложи на любой хостинг):
```json
{"servers": [{"id": 1, "name": "NUAR Main", "ip": "1.2.3.4", "port": 7788, "max_players": 64}]}
```
Онлайн и пинг лаунчер узнаёт по UDP на порту **игры + 1** (7789 для 7788): его отвечает сам сервер NUAR.
Открой этот UDP-порт на хостинге вместе с игровым. Нет ответа = сервер показан как оффлайн.

**version.json** (рядом с APK клиента):
```json
{"client_version_code": 2, "client_version_name": "1.1", "client_apk": "https://host/NuarClient.apk", "client_sha256": "<sha256 APK>"}
```
`client_version_code` = `version/code` в export_presets.cfg клиента. Обновление поверх установленного клиента
работает только если APK подписан тем же ключом.

**Запуск клиента:** лаунчер передаёт `command_line_params` = `-- --nick= --ip= --port= --fps= --shadows= --aa= --dist=`;
клиент читает их и сразу входит на сервер.

---

## Сборка APK **БЕЗ ПК** (с телефона)

### 1. Создай репозиторий на GitHub
1. Открой [github.com](https://github.com) в браузере телефона
2. Войди / зарегистрируйся
3. Нажми **+** → **New repository**
4. Название: `NUAR_Launcher`
5. **Create repository**

### 2. Залей проект
**Вариант А — через приложение GitHub:**
- Скачай приложение **GitHub** или **Working Copy** / **MGit**
- Залей все файлы из папки `NUAR_Launcher` в репозиторий

**Вариант Б — через сайт:**
1. На странице репозитория нажми **uploading an existing file**
2. Залей все файлы и папки из архива (можно по частям)
3. Важно: должна быть папка `.github/workflows/build.yml`

### 3. Запусти сборку
1. В репозитории открой вкладку **Actions**
2. Слева выбери **Build APK**
3. Нажми **Run workflow** → **Run workflow**
4. Подожди 3–6 минут (зелёная галочка)

### 4. Скачай APK
1. Открой завершённый workflow (зелёный)
2. Внизу в **Artifacts** скачай **NUAR-Launcher-APK**
3. Распакуй zip → установи `app-debug.apk` на телефон  
   (разреши установку из неизвестных источников)

---

## Сборка на ПК (Android Studio)
1. Открой папку проекта в Android Studio
2. Build → Build Bundle(s) / APK(s) → Build APK(s)
3. APK: `app/build/outputs/apk/debug/app-debug.apk`

minSdk 24 · targetSdk 34 · Kotlin · 32/64-bit
