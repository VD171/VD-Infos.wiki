**Languages:** [English](PRIVACY) | العربية | [Čeština](cs-PRIVACY) | [Deutsch](de-PRIVACY) | [Español](es-PRIVACY) | [فارسی](fa-PRIVACY) | [Français](fr-PRIVACY) | [हिन्दी](hi-PRIVACY) | [Bahasa Indonesia](id-PRIVACY) | [Italiano](it-PRIVACY) | [日本語](ja-PRIVACY) | [한국어](ko-PRIVACY) | [Nederlands](nl-PRIVACY) | [Polski](pl-PRIVACY) | [Português](pt-PRIVACY) | [Русский](ru-PRIVACY) | [Svenska](sv-PRIVACY) | [ไทย](th-PRIVACY) | [Türkçe](tr-PRIVACY) | [Українська](uk-PRIVACY) | [Tiếng Việt](vi-PRIVACY) | [中文](zh-PRIVACY)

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

> **Languages:** [English](ar-PRIVACY) · العربية · [Čeština](ar-PRIVACY) · [Deutsch](ar-PRIVACY) · [Español](ar-PRIVACY) · [فارسی](ar-PRIVACY) · [Français](ar-PRIVACY) · [हिन्दी](ar-PRIVACY) · [Bahasa Indonesia](ar-PRIVACY) · [Italiano](ar-PRIVACY) · [日本語](ar-PRIVACY) · [한국어](ar-PRIVACY) · [Nederlands](ar-PRIVACY) · [Polski](ar-PRIVACY) · [Português](ar-PRIVACY) · [Русский](ar-PRIVACY) · [Svenska](ar-PRIVACY) · [ไทย](ar-PRIVACY) · [Türkçe](ar-PRIVACY) · [Українська](ar-PRIVACY) · [Tiếng Việt](ar-PRIVACY) · [中文](ar-PRIVACY)

---

# الخصوصية

الخصوصية ليست ميزة في VD Infos. إنها الهدف كله. تبيّن هذه الصفحة بالضبط ما يفعله التطبيق
ببياناتك وما لا يفعله، بعبارات واضحة يمكنك التحقق منها.

## الوعد

- **كل شيء يعمل على الجهاز.** لا تُرسَل أي قراءة ولا تُرفَع ولا تُنقَل إلى أي خادم. يعمل
  التطبيق بالكامل مع حجب الإنترنت.
- **لا حساب، لا تسجيل دخول، لا عمل في الخلفية.** يقرأ التطبيق فقط أثناء فتحه، ولا يُبقي
  شيئًا قيد التشغيل في الخلفية، ويغلق نفسه عند تركه خاملًا.
- **لا شيء يتغيّر في نظامك.** VD Infos يقرأ ويقارن فقط؛ ولا يكتب أبدًا إلى حالة جهازك.

## التقرير يبقى معك

لا يغادر تقرير الجهاز **إلا عندما تشاركه أو تحفظه صراحةً**. وحتى ذلك الحين يوجد في مكانين،
كلاهما على الجهاز:

- **على الشاشة**، أثناء فتح التطبيق.
- في **التخزين الخاص** بالتطبيق (`files/last_snapshot.json`)، الذي لا يمكن قراءته إلا
  للتطبيق نفسه أو للـ root. الفحص التالي يكتب فوقه، وهو لا يغادر الجهاز أبدًا. إنه موجود حتى
  تتمكن الأدوات ووكلاء الذكاء الاصطناعي من قراءة النتيجة الكاملة؛ انظر
  [دليل وكلاء الذكاء الاصطناعي](ar-AI-AGENTS).

## الصادرات مُقنَّعة

عندما تشارك تقريرًا أو تحفظه، تُصبح القيم الحاملة للهوية, الأرقام التسلسلية وIMEI وعناوين
MAC ومعرّفات الإعلانات وما شابه, **مُقنَّعة** قبل كتابة التقرير، حتى لا يُسرِّب تقرير تلصقه
في موضوع عام معرّفاتك الخاصة. وتُحفظ الأحكام والبنية؛ ولا تُحجَب إلا القيم الحساسة. النسخة
الخاصة على الجهاز تحتفظ بالقيم الحقيقية لاستخدامك الخاص.

## الأذونات

يبدأ التطبيق دون الحاجة إلى أي إذن. تصبح بعض القراءات متاحة فقط إذا منحت الإذن المطابق (على
سبيل المثال الوصول إلى الاستخدام)، ومنحه خيارك تمامًا؛ وحيث تكون قراءة غير متاحة، يقول
التطبيق ذلك ببساطة.

## تحقّق بنفسك

لست مضطرًا لأخذ أي من هذا على محمل الثقة:

- المصدر عام: <https://github.com/VD171/VD-Infos>.
- الـ manifest موجود في المصدر؛ أكّد أي الأذونات يصرّح بها.
- احجب وصول التطبيق إلى الشبكة بجدار حماية، أو أطفئ الإنترنت، وسيظل يعمل كما هو.

انظر [دليل المستخدم](ar-USER-GUIDE) لمعرفة كيفية قراءة تقرير وما يحتويه التصدير.

<!-- doc-footer -->

---

> _تم إنشاء هذا التوثيق باستخدام Claude (Anthropic) ويتولى صيانته VD171. التصحيحات والتحسينات مرحّب بها؛ راجع [CONTRIBUTING.md](ar-CONTRIBUTING)._
