# Agent Status v1.7.2

### How to install or update
1. Download **`Antigravity-Agent-Status-Installer.zip`** below.
2. Extract the archive to any folder.
3. Run **`INSTALL.bat`** and click **Install / Update** — the installer will automatically update the plugin and relaunch Antigravity (all your custom presets and settings are preserved).

---

## v1.7.x — Адаптация под Antigravity 2.36.0–2.38.0, умный автопатчер и фикс отмены
- **v1.7.2 (проверено на Antigravity 2.38.0):** Усилена защита от зависания статуса «Думаю…» при отмене задачи: поиск уведомления об отмене переведён на `TreeWalker` (находит текст в любом теге), добавлено отслеживание клика по SVG-кнопке Stop в композере и клавиши `Escape`, а также DOM-Watchdog отсутствия активности (автоматически переводит панель в `idle`, если в чате исчезли все индикаторы генерации и кнопка Stop). Подтверждена полная совместимость с **Antigravity 2.38.0** (автопатчер автоматически восстановил `app.asar` после обновления).
- **v1.7.1 (проверено на Antigravity 2.37.0):** Исправлено зависание статуса «Думаю…» после ручной отмены выполнения агента пользователем («Пользователь отменил выполнение агента.» / «User cancelled…»): добавлен мгновенный DOM-детектор отмены (по появлению нового уведомления об отмене в чате и клику по кнопке Stop) и эндпоинт `POST /activity-status` в `server.mjs` для синхронного сброса `status.json` в `idle`. Подтверждена полная совместимость с **Antigravity 2.37.0** (автопатчер автоматически восстановил `app.asar` после обновления).
- **v1.7.0:** Проверена и адаптирована совместимость с **Antigravity 2.36.0** (`dist/preload.js`, обновление SHA256-блоков `integrity` в `app.asar`). Добавлен автономный **автопатчер (`auto-patcher.mjs`)**: автоматически обнаруживает сброс `app.asar` после обновлений Antigravity, восстанавливает загрузчик (с уведомлением в трее Windows), а если файл заблокирован запущенной IDE (`EBUSY`/`EPERM`), тихо ждёт закрытия Antigravity и патчит `app.asar` сразу после выхода. В `patch-asar.mjs` добавлен автопоиск `app.asar` по запущенному процессу `Antigravity.exe` и динамический поиск `preload.js` на случай будущих изменений структуры ASAR.
