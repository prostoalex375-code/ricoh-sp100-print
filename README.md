# Ricoh SP 100SU — Android USB Print Project

Скелет Android-приложения (Kotlin) для печати PDF в раскладке **2 вертикальные страницы на лист A4** через USB-OTG на **Ricoh SP 100SU / Aficio SP 100SU**.

## Как получить готовый APK
1. **Через GitHub Actions (без установки Android Studio):** загрузи папку проекта в репозиторий и запусти workflow `Build Debug APK` — в артефактах появится готовый `app-debug.apk`.
2. **Локально в Android Studio:** открой папку проекта → `Build` → `Build Bundle(s) / APK(s)` → `Build APK(s)`.

## Этапы проекта
1. **Этап 1 (текущий):** каркас проекта, `UsbManager` + фильтр VID `0x05CA` (Ricoh), `PdfRenderer` со склейкой 2-на-1, экспорт `.prn` для отладки.
2. **Этап 2:** проверка PID и bulk-эндпоинтов на реальном подключении к Nothing OS.
3. **Этап 3:** доводка `DdstEncoder` под реальный формат DDST/JBIG (сверка с дампом печати из драйвера Ricoh / `pstoricohddst-gdi`).
