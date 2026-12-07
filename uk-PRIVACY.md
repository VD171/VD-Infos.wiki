**Languages:** [English](PRIVACY) | [العربية](ar-PRIVACY) | [Čeština](cs-PRIVACY) | [Deutsch](de-PRIVACY) | [Español](es-PRIVACY) | [فارسی](fa-PRIVACY) | [Français](fr-PRIVACY) | [हिन्दी](hi-PRIVACY) | [Bahasa Indonesia](id-PRIVACY) | [Italiano](it-PRIVACY) | [日本語](ja-PRIVACY) | [한국어](ko-PRIVACY) | [Nederlands](nl-PRIVACY) | [Polski](pl-PRIVACY) | [Português](pt-PRIVACY) | [Русский](ru-PRIVACY) | [Svenska](sv-PRIVACY) | [ไทย](th-PRIVACY) | [Türkçe](tr-PRIVACY) | Українська | [Tiếng Việt](vi-PRIVACY) | [中文](zh-PRIVACY)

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

> **Languages:** [English](uk-PRIVACY) · [العربية](uk-PRIVACY) · [Čeština](uk-PRIVACY) · [Deutsch](uk-PRIVACY) · [Español](uk-PRIVACY) · [فارسی](uk-PRIVACY) · [Français](uk-PRIVACY) · [हिन्दी](uk-PRIVACY) · [Bahasa Indonesia](uk-PRIVACY) · [Italiano](uk-PRIVACY) · [日本語](uk-PRIVACY) · [한국어](uk-PRIVACY) · [Nederlands](uk-PRIVACY) · [Polski](uk-PRIVACY) · [Português](uk-PRIVACY) · [Русский](uk-PRIVACY) · [Svenska](uk-PRIVACY) · [ไทย](uk-PRIVACY) · [Türkçe](uk-PRIVACY) · Українська · [Tiếng Việt](uk-PRIVACY) · [中文](uk-PRIVACY)

---

# Конфіденційність

Конфіденційність не є функцією VD Infos. Вона є його цілим сенсом. Ця сторінка точно стверджує,
що застосунок робить і чого не робить із вашими даними, простими словами, які ви можете перевірити.

## Обіцянка

- **Усе працює на пристрої.** Жодне зчитування не надсилається, не вивантажується й не
  передається на жоден сервер. Застосунок повністю працює із заблокованим інтернетом.
- **Жодного облікового запису, жодного входу, жодної фонової роботи.** Застосунок зчитує лише
  доки він відкритий, нічого не тримає запущеним у фоні та закриває себе, коли його лишають без
  діла.
- **Нічого не змінюється у вашій системі.** VD Infos лише зчитує й порівнює, він ніколи не
  записує у стан вашого пристрою.

## Звіт лишається з вами

Звіт покидає пристрій **лише тоді, коли ви явно поширюєте чи зберігаєте його**. До того він існує
у двох місцях, обидва на пристрої:

- **На екрані**, доки застосунок відкритий.
- У **приватному сховищі** застосунку (`files/last_snapshot.json`), яке може прочитати лише сам
  застосунок або root. Наступне сканування перезаписує його, і він ніколи не покидає пристрій.
  Він існує, щоб інструменти та ШІ-агенти могли прочитати повний результат, див.
  [посібник для ШІ-агентів](uk-AI-AGENTS).

## Експорти замасковані

Коли ви поширюєте чи зберігаєте звіт, значення, що несуть особу, серійні номери, IMEI, MAC-адреси,
рекламні ідентифікатори тощо, **замасковані** перед тим, як звіт записано, тож звіт, який ви
вставляєте в публічну гілку, не витікає ваших власних ідентифікаторів. Присуди та структура
збережені, редагуються лише чутливі значення. Приватна копія на пристрої зберігає справжні
значення для вашого власного вжитку.

## Дозволи

Застосунок стартує без потреби в будь-якому дозволі. Деякі зчитування стають доступними лише якщо
ви надаєте відповідний дозвіл (наприклад, доступ до використання), і надавати його, цілком ваш
вибір, там, де зчитування недоступне, застосунок просто так і каже.

## Перевірте самі

Вам не доведеться приймати нічого з цього на віру:

- Джерельний код публічний: <https://github.com/VD171/VD-Infos>.
- Маніфест є у джерельному коді, підтвердьте, які дозволи він оголошує.
- Заблокуйте доступ застосунку до мережі файрволом або вимкніть інтернет, і він продовжить
  працювати так само.

Див. [посібник користувача](uk-USER-GUIDE) про те, як читати звіт і що містить експорт.

<!-- doc-footer -->

---

> _Ця документація створена за допомогою Claude (Anthropic) і підтримується VD171. Виправлення та покращення вітаються, див. [CONTRIBUTING.md](uk-CONTRIBUTING)._
