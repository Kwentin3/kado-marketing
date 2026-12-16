# Фирменные материалы KADO

Название **KADO** отсылает к японскому инженерному термину `稼働` (*кадо* — «рабочий ход»): полезная работа процесса без холостых потерь.

## Знак и файлы

| Файл | Назначение | Фон |
|---|---|---|
| [kado-mark.svg](kado-mark.svg) | Основной знак (плитка `#132E35`, буква K с терракотовым штрихом `#D46238`) | Светлый |
| [kado-mark-light.svg](kado-mark-light.svg) | Инверсный знак (белая плитка `#FFFFFF`, контур `#132E35`, штрих `#D46238`) | Тёмный |
| [kado-logo.svg](kado-logo.svg) | Горизонтальный логотип со словом `KADO` и дескриптором (`330×68`, надписи переведены в кривые `<path>`, не зависит от установленных шрифтов) | Светлый |
| [kado-telegram-avatar.png](kado-telegram-avatar.png) | Аватар `1024×1024` под круглую обрезку Telegram (только знак) | Сплошной `#132E35` |
| [kado-telegram-avatar-word.png](kado-telegram-avatar-word.png) | Аватар `1024×1024` (знак + слово `KADO`) | Сплошной `#132E35` |
| [kado_telegram_qr.svg](kado_telegram_qr.svg) | Векторный QR-код на [личные сообщения KADO](https://t.me/kado_agi?direct) | Светлый |
| [kado_telegram_qr.png](kado_telegram_qr.png) | Растровый QR-код на [личные сообщения KADO](https://t.me/kado_agi?direct) | Светлый |

### Происхождение знака

- Оригинальный векторный знак (`kado-mark.svg`, `viewBox="0 0 64 64"`) создан 7 декабря 2026 года при подготовке печатных материалов KADO к форуму SIFT 2026.
- Тот же знак без изменения геометрии используется в последующих предложениях и веб-демо:
  - [`rck-kuban/docs/commercial/build_offer.py`](https://github.com/Kwentin3/rck-kuban/blob/main/docs/commercial/build_offer.py) (функция `draw_kado_mark`, ссылка на SIFT 2026) и [`KADO-RCK-demo.html`](https://github.com/Kwentin3/rck-kuban/blob/main/docs/commercial/KADO-RCK-demo.html);
  - инверсный вариант (`kado-mark-light.svg`) взят из тёмного контактного блока печатного макета SIFT 2026 ([`brochures/sift-2026/kado-sift2026-a4-public.html`](../brochures/sift-2026/kado-sift2026-a4-public.html)).

## Цвета

В материалах KADO сложились две родственные палитры на одной базе (тёмный хвойно-морской, тёплая бумага и медно-терракотовый акцент).

### 1. Базовая палитра знака и выставочной печати (SIFT 2026)

| Роль | HEX | Где применяется |
|---|---|---|
| Основной тёмный (знак, заголовки, тёмный блок) | `#132E35` | `kado-mark.svg`, брошюра А4 SIFT 2026 |
| Терракотовый штрих знака | `#D46238` | `kado-mark.svg`, `kado-mark-light.svg`, `buffet-pulse` |
| Акцент текста и цифр в печати | `#C85A32` | Цифры-якоря, чекбоксы, стрелки в брошюре SIFT 2026 |
| Тёплый светлый (знак) | `#F7F5F0` | Элементы буквы K на тёмной плитке |
| Подложка карточек и врезок | `#F6F5F0` | Врезки на белом листе `#FFFFFF` |
| Основной текст | `#161E22` | Текст карточек (высокий контраст, читается и в ч/б) |
| Вторичный текст / линии | `#425057` / `#D6DDE0` | Подписи, профили компаний, разделители |

### 2. Палитра коммерческих предложений и веб-демо (`rck-kuban`, `buffet-pulse`)

| Роль | HEX | Источник |
|---|---|---|
| Глубокий хвойный / текст | `#162821` / `#20382F` | `rck-kuban/docs/commercial/build_offer.py`, `buffet-pulse` |
| Хвойно-зелёный акцент | `#2B654E` | Кнопки и ссылки в PDF-предложениях |
| Медный акцент (общий со знаком) | `#D46238` | `buffet-pulse` PR #3, `KADO-RCK-demo.html` |
| Тёплая бумага / мягкий зелёный | `#F7F6EF` / `#E7EEE4` | Фон страниц и карточек КП |
| Лаймовая подсветка | `#DCE9A8` | Вторичные акценты в демо и КП |

## Шрифты

- **Печатная брошюра SIFT 2026 (HTML → Chrome PDF):** `"Segoe UI", "Inter", -apple-system, BlinkMacSystemFont, "Roboto", "Helvetica Neue", Arial, sans-serif`.
- **Генератор PDF-предложений (`rck-kuban`, `buffet-pulse`, PyMuPDF):** приоритет `Noto Sans` (Linux) → `Segoe UI` (Windows) → `Arial` (запасной), с проверкой наличия кириллических глифов.
- **Интерактивное веб-демо (`KADO-RCK-demo.html`):** `Arial, sans-serif` для интерфейса и `Georgia, serif` для крупного заголовка `H1`.
- **Сборка через ReportLab (`soud`):** `DejaVu Sans`.

## Публичные контакты и проверка QR

- **Публичный канал связи:** Telegram `@kado_agi` — [https://t.me/kado_agi?direct](https://t.me/kado_agi?direct) (прямой переход в сообщения KADO).
- **Проверка QR-кодов (16 декабря 2026, OpenCV `QRCodeDetector`):**
  - `brand/kado_telegram_qr.svg` → `https://t.me/kado_agi?direct` (OK)
  - `brand/kado_telegram_qr.png` → `https://t.me/kado_agi?direct` (OK)
- Личные телефоны и почтовые адреса в этом публичном репозитории не хранятся и подставляются локально перед печатью или отправкой конкретного предложения.
