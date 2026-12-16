# Брошюры KADO (выпуски SIFT 2026)

Здесь разложены печатные и рабочие версии двусторонней листовки A4, подготовленной к форуму **SIFT 2026** (Сириус, 8–9 декабря 2026 года).

## Выпуски в этом репозитории

| Файл | Назначение и статус | Исходник и сборка | Контакты и QR |
|---|---|---|---|
| [sift-2026/kado-sift2026-a4-public.html](sift-2026/kado-sift2026-a4-public.html) | **Редактируемый шаблон** (обезличенная публичная версия фактического печатного выпуска, 6 карточек: ситуации `04, 16, 32/Русклимат, 02, 17, 19`) | Редактируется напрямую в HTML/CSS/SVG; собирается в PDF через headless Chrome (см. ниже) | Только публичный Telegram `@kado_agi` + встроенный векторный QR → `https://t.me/kado_agi?direct` |
| [sift-2026/kado-sift2026-a4-print-final-public.pdf](sift-2026/kado-sift2026-a4-print-final-public.pdf) | **Публичная обезличенная копия печатного выпуска** (2 стр. A4, 6 карточек). Пересобрана из `kado-sift2026-a4-public.html` без личного телефона и почты; поправлены метаданные заголовка | Собран из `kado-sift2026-a4-public.html` | Проверено (2 стр., QR на стр. 2 → `https://t.me/kado_agi?direct`) |
| [sift-2026/kado-sift2026-a4-v3-19-situations.pdf](sift-2026/kado-sift2026-a4-v3-19-situations.pdf) | **Альтернативная компоновка** (в комплекте `KADO-marketing-inputs.zip` называлась `kado-sift2026-a4-v3.pdf`): 7 направлений, **19 ситуаций** с номерами из реестра и **9 примеров** | **Только PDF** (исходник вёрстки в комплект не входил) | Проверено (2 стр., внизу `@kado_agi` и QR на стр. 2 → `https://t.me/kado_agi?direct`, личных контактов нет) |
| [sift-2026/archive/kado-sift2026-a4.pdf](sift-2026/archive/kado-sift2026-a4.pdf) | Ранняя редакция v1 для истории (6 карточек с вводной схемой, Accession в карточке 03, плейсхолдеры контактов) | Архивный PDF (без личных данных) | Плейсхолдеры |
| [sift-2026/archive/kado-sift2026-a4-v2.pdf](sift-2026/archive/kado-sift2026-a4-v2.pdf) | Ранняя редакция v2 для истории (ситуационные заголовки, «Русклимат» в карточке 03, `−50% отходов` в карточке 06, плейсхолдеры) | Архивный PDF (без личных данных) | Плейсхолдеры |
| [sift-2026/next-edition-notes.md](sift-2026/next-edition-notes.md) | Выжимка замечаний из ревью для следующей редакции | Markdown | — |

> **Почему `kado-sift2026-a4-v3.pdf` из комплекта переименован в `kado-sift2026-a4-v3-19-situations.pdf`:** в локальной рабочей папке SIFT под именем `kado-sift2026-a4-v3.pdf` также существовала промежуточная 6-карточная редакция с личными контактами. Явный суффикс `-19-situations` исключает путаницу между двумя разными макетами.

## Как пересобрать печатный PDF из HTML-шаблона

1. Скопируйте [sift-2026/kado-sift2026-a4-public.html](sift-2026/kado-sift2026-a4-public.html) (для локальной печати с личным телефоном или почтой работайте с копией вне Git, чтобы не коммитить личные данные).
2. Обновите карточки (номера, заголовки, механику и проверенные цифры — по [research/situations-register.md](../research/situations-register.md) и [research/printed-cards-evidence.md](../research/printed-cards-evidence.md)).
3. Соберите 2-страничный PDF A4 без служебных колонтитулов браузера:

```bash
# Linux / macOS (Google Chrome или Chromium)
google-chrome --headless=new --disable-gpu --no-pdf-header-footer \
  --print-to-pdf=kado-next-event-a4.pdf \
  "file://$(pwd)/brochures/sift-2026/kado-sift2026-a4-public.html"
```

```powershell
# Windows (PowerShell)
& "C:\Program Files\Google\Chrome\Application\chrome.exe" `
  --headless=new --disable-gpu --no-pdf-header-footer `
  "--print-to-pdf=kado-next-event-a4.pdf" `
  "file:///$( (Resolve-Path brochures\sift-2026\kado-sift2026-a4-public.html).Path.Replace('\','/') )"
```

4. **Параметры печати в типографии:** двусторонняя печать A4, масштаб `100%` (без «по размеру страницы»), матовая бумага `170–250 г/м²` (не бликует и по ней удобно писать ручкой).
5. **Обязательная проверка перед печатью:** визуально проверить обе страницы (ровно 2 стр., нет обрезки нижнего блока, чекбоксы выровнены с текстом) и отсканировать QR-код камерой телефона.

## Оригиналы вне Git и недостающие исходники

Поскольку репозиторий публичный, следующие файлы **не хранятся в Git**:

- `KADO-marketing-inputs.zip` — переданный пакет исходников (хранится локально вне репозитория).
- `kado-sift2026-a4-print-final.pdf` (оригинал с личным телефоном и личной почтой, в метаданных стояло `v2`) и локальный `kado-sift2026-a4.html` с личными контактами — заменены в публичной части обезличенными копиями `kado-sift2026-a4-print-final-public.pdf` и `kado-sift2026-a4-public.html`.
- Локальные промежуточные файлы с личными контактами (`kado-sift2026-a4-print.pdf`, локальная 6-карточная `kado-sift2026-a4-v3.pdf`).
- **Отсутствующий исходник:** редактируемый исходник (HTML/Figma/Python) для 19-ситуационного выпуска `kado-sift2026-a4-v3-19-situations.pdf` (оригинальное имя `kado-sift2026-a4-v3.pdf` в zip) в переданном комплекте отсутствует — доступен только готовый PDF.
