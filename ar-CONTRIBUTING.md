**Languages:** [English](CONTRIBUTING) | العربية | [Čeština](cs-CONTRIBUTING) | [Deutsch](de-CONTRIBUTING) | [Español](es-CONTRIBUTING) | [فارسی](fa-CONTRIBUTING) | [Français](fr-CONTRIBUTING) | [हिन्दी](hi-CONTRIBUTING) | [Bahasa Indonesia](id-CONTRIBUTING) | [Italiano](it-CONTRIBUTING) | [日本語](ja-CONTRIBUTING) | [한국어](ko-CONTRIBUTING) | [Nederlands](nl-CONTRIBUTING) | [Polski](pl-CONTRIBUTING) | [Português](pt-CONTRIBUTING) | [Русский](ru-CONTRIBUTING) | [Svenska](sv-CONTRIBUTING) | [ไทย](th-CONTRIBUTING) | [Türkçe](tr-CONTRIBUTING) | [Українська](uk-CONTRIBUTING) | [Tiếng Việt](vi-CONTRIBUTING) | [中文](zh-CONTRIBUTING)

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

> **Languages:** [English](ar-CONTRIBUTING) · العربية · [Čeština](ar-CONTRIBUTING) · [Deutsch](ar-CONTRIBUTING) · [Español](ar-CONTRIBUTING) · [فارسی](ar-CONTRIBUTING) · [Français](ar-CONTRIBUTING) · [हिन्दी](ar-CONTRIBUTING) · [Bahasa Indonesia](ar-CONTRIBUTING) · [Italiano](ar-CONTRIBUTING) · [日本語](ar-CONTRIBUTING) · [한국어](ar-CONTRIBUTING) · [Nederlands](ar-CONTRIBUTING) · [Polski](ar-CONTRIBUTING) · [Português](ar-CONTRIBUTING) · [Русский](ar-CONTRIBUTING) · [Svenska](ar-CONTRIBUTING) · [ไทย](ar-CONTRIBUTING) · [Türkçe](ar-CONTRIBUTING) · [Українська](ar-CONTRIBUTING) · [Tiếng Việt](ar-CONTRIBUTING) · [中文](ar-CONTRIBUTING)

---

# المساهمة

شكرًا لاهتمامك بـ VD Infos. المساهمات مرحّب بها: قوائم الاكتشاف، والترجمات، وبلاغات
الأخطاء، والتوثيق، والكود. معظم المساهمات لا تحتاج إلى أي Kotlin.

## أسهل مساهمة: القوائم

معظم ما يبحث عنه التطبيق يعيش كـ **قوائم نص عادي** تحت
`VDInfos/app/src/main/assets/data/`، لا ككود. إضافة هدف أو إزالته هي تحرير سطر واحد وفتح
طلب سحب (pull request):

- `*_apps.txt`, اسم حزمة واحد لكل سطر.
- `props.txt`, كتالوج خصائص النظام، `CATEGORY<tab>key`.
- `spoof_keys.txt`, مصفوفة الإعدادات، `key:TYPE`.
- `known_certs.txt`, كتالوج شهادات التوقيع، `SHA-256<tab>owner` (التجزئة الكاملة، مأخوذة
  من APK حقيقي باستخدام `apksigner verify --print-certs`).
- ملفات `.txt` الأخرى, إدخال واحد لكل سطر (أجزاء من أسماء وحدات النواة، وأسماء الملفات،
  وهكذا).

يبدأ `#` تعليقًا وتُتجاهَل الأسطر الفارغة. بعض الملفات تحزم بضعة حقول مفصولة بمسافات أو
علامات جدولة لكل سطر، أو علامات اختيارية؛ حافظ على شكل الأسطر الموجودة بالفعل في الملف.

## القواعد الأساسية

- **VD Infos يقرأ الحقيقة ولا يزيّف شيئًا أبدًا.** يبلّغ بالضبط بما أعادته كل طريقة. لا
  تلطّف قراءة لتبدو أجمل، ولا تضف أي شيء يغيّر قيمة بدلًا من قراءتها.
- **الخصوصية مطلقة.** كل شيء يعمل على الجهاز. لا تضف أبدًا استدعاء شبكة، أو أي شيء يرسل
  قراءة خارج الجهاز.
- **الصادرات تبقى مُقنَّعة.** القيم الحاملة للهوية مُقنَّعة في تقرير مُشارَك. أبقِها كذلك.

## الترجمات

الترجمات مساهمة قيّمة. يُترجَم الـ readme لكل لغة (`README.<lang>.md`)، وسلاسل التطبيق لكل
لغة، وهذا التوثيق تحت `docs/<lang>/`. حافظ على اتساق المصطلحات ضمن اللغة، وطابق النبرة
القائمة، ولا تترجم أبدًا آليًا مصطلحًا تقنيًا لست متأكدًا منه.

## الإبلاغ عن خطأ

افتح مشكلة مع موديل جهازك، وإصدار Android، وإذا كانت عن قراءة، مع **تصدير** مُشارَك (قيمه
الحاملة للهوية مُقنَّعة). التصدير مبني لهذا بالضبط.

## الكود

- ابنِ release، لا debug أبدًا. اختبر على جهاز حقيقي. انظر [البناء](ar-BUILDING).
- أبقِ التعليقات خارج الكود؛ الأسماء تشرح المقصد. الترويسة الوحيدة هي بانر الترخيص في أعلى
  كل ملف مصدري.
- طابق النمط القائم وأبقِ التغييرات مركّزة.

## الترخيص

بالمساهمة توافق على أن مساهمتك مرخّصة بموجب **GNU AGPL-3.0-or-later** الخاصة بالمشروع.

<!-- doc-footer -->

---

> _تم إنشاء هذا التوثيق باستخدام Claude (Anthropic) ويتولى صيانته VD171. التصحيحات والتحسينات مرحّب بها؛ راجع [CONTRIBUTING.md](ar-CONTRIBUTING)._
