**Languages:** [English](CONTRIBUTING) | [العربية](ar-CONTRIBUTING) | [Čeština](cs-CONTRIBUTING) | [Deutsch](de-CONTRIBUTING) | [Español](es-CONTRIBUTING) | [فارسی](fa-CONTRIBUTING) | [Français](fr-CONTRIBUTING) | [हिन्दी](hi-CONTRIBUTING) | [Bahasa Indonesia](id-CONTRIBUTING) | [Italiano](it-CONTRIBUTING) | [日本語](ja-CONTRIBUTING) | [한국어](ko-CONTRIBUTING) | [Nederlands](nl-CONTRIBUTING) | [Polski](pl-CONTRIBUTING) | [Português](pt-CONTRIBUTING) | [Русский](ru-CONTRIBUTING) | [Svenska](sv-CONTRIBUTING) | [ไทย](th-CONTRIBUTING) | [Türkçe](tr-CONTRIBUTING) | Українська | [Tiếng Việt](vi-CONTRIBUTING) | [中文](zh-CONTRIBUTING)

---

<!--
  ======================================================================
   VD INFOS  ::  method debugger
   Read every device info by every method, then compare.

   Copyright (C) 2026  VD171
   SPDX-License-Identifier: AGPL-3.0-or-later

   Free software under the GNU AGPL v3 or later. NETWORK COPYLEFT: run a
   modified version, even as a service, and you MUST offer its source.

   Site           : https://vd171.ru
   Site           : https://vd.priv8.ru
   Site           : https://vd171.github.io/VD-Modules/
   Source         : https://github.com/VD171/VD-Infos
   GitHub         : @VD171 https://github.com/VD171
   XDA-Developers : @VD171 https://xdaforums.com/m/vd171.4699873/
   XDA thread     : https://xdaforums.com/t/VD-Infos.4097379/
   Telegram       : @VD_Priv8 https://t.me/VD_Priv8
   Channel        : @Priv8_VD https://t.me/Priv8_VD
   Discord        : @VD.Priv8 https://discord.com/users/1296831918989639721
   E-mail         : vd.priv8@pm.me
  ======================================================================
-->

> **Languages:** [English](uk-CONTRIBUTING) · [العربية](uk-CONTRIBUTING) · [Čeština](uk-CONTRIBUTING) · [Deutsch](uk-CONTRIBUTING) · [Español](uk-CONTRIBUTING) · [فارسی](uk-CONTRIBUTING) · [Français](uk-CONTRIBUTING) · [हिन्दी](uk-CONTRIBUTING) · [Bahasa Indonesia](uk-CONTRIBUTING) · [Italiano](uk-CONTRIBUTING) · [日本語](uk-CONTRIBUTING) · [한국어](uk-CONTRIBUTING) · [Nederlands](uk-CONTRIBUTING) · [Polski](uk-CONTRIBUTING) · [Português](uk-CONTRIBUTING) · [Русский](uk-CONTRIBUTING) · [Svenska](uk-CONTRIBUTING) · [ไทย](uk-CONTRIBUTING) · [Türkçe](uk-CONTRIBUTING) · Українська · [Tiếng Việt](uk-CONTRIBUTING) · [中文](uk-CONTRIBUTING)

---

# Внесок

Дякуємо за ваш інтерес до VD Infos. Внески вітаються: списки виявлення, переклади, звіти про
помилки, документація та код. Більшість внесків не потребують Kotlin.

## Найлегший внесок: списки

Більшість того, що шукає застосунок, живе як **списки звичайного тексту** під
`VDInfos/app/src/main/assets/data/`, а не як код. Додавання чи видалення цілі, це редагування
одного рядка та відкриття pull request:

- `*_apps.txt`, одне ім'я пакета на рядок.
- `props.txt`, каталог системних властивостей, `CATEGORY<tab>key`.
- `spoof_keys.txt`, матриця налаштувань, `key:TYPE`.
- `known_certs.txt`, каталог сертифікатів підпису, `SHA-256<tab>owner` (повний хеш, узятий з
  реального APK за допомогою `apksigner verify --print-certs`).
- інші файли `.txt`, один запис на рядок (фрагменти імен модулів ядра, імена файлів тощо).

`#` починає коментар, а порожні рядки ігноруються. Деякі файли пакують кілька розділених пробілами
чи табуляцією полів на рядок або необов'язкові маркери, зберігайте форму рядків, уже наявних у
файлі.

## Основні правила

- **VD Infos зчитує правду й ніколи нічого не підробляє.** Він повідомляє те, що повернув кожен
  метод, точно. Не пом'якшуйте зчитування, щоб воно виглядало приємніше, і не додавайте нічого,
  що змінювало б значення замість того, щоб зчитувати його.
- **Конфіденційність абсолютна.** Усе працює на пристрої. Ніколи не додавайте мережевий виклик чи
  будь-що, що надсилає зчитування за межі пристрою.
- **Експорти лишаються замаскованими.** Значення, що несуть особу, замасковані у поширеному звіті.
  Тримайте це так.

## Переклади

Переклади, цінний внесок. Readme перекладається на кожну мову (`README.<lang>.md`), рядки
застосунку на кожну мову, а ця документація, під `docs/<lang>/`. Тримайте термінологію
узгодженою в межах мови, відповідайте наявному тону й ніколи не перекладайте машинно технічний
термін, в якому ви не впевнені.

## Повідомлення про помилку

Відкрийте задачу з моделлю вашого пристрою, версією Android і, якщо йдеться про зчитування,
поширений **експорт** (його значення, що несуть особу, замасковані). Експорт створено саме для
цього.

## Код

- Збирайте release, ніколи не debug. Тестуйте на реальному пристрої. Див. [Збірка](uk-BUILDING).
- Тримайте коментарі поза кодом, імена пояснюють намір. Єдиний заголовок, це банер ліцензії
  вгорі кожного джерельного файлу.
- Відповідайте наявному стилю й тримайте зміни сфокусованими.

## Ліцензія

Роблячи внесок, ви погоджуєтеся, що ваш внесок ліцензовано за проєктною
**GNU AGPL-3.0-or-later**.

<!-- doc-footer -->

---

> _Ця документація створена за допомогою Claude (Anthropic) і підтримується VD171. Виправлення та покращення вітаються, див. [CONTRIBUTING.md](uk-CONTRIBUTING)._
