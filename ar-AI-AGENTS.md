**Languages:** [English](AI-AGENTS) | العربية | [Čeština](cs-AI-AGENTS) | [Deutsch](de-AI-AGENTS) | [Español](es-AI-AGENTS) | [فارسی](fa-AI-AGENTS) | [Français](fr-AI-AGENTS) | [हिन्दी](hi-AI-AGENTS) | [Bahasa Indonesia](id-AI-AGENTS) | [Italiano](it-AI-AGENTS) | [日本語](ja-AI-AGENTS) | [한국어](ko-AI-AGENTS) | [Nederlands](nl-AI-AGENTS) | [Polski](pl-AI-AGENTS) | [Português](pt-AI-AGENTS) | [Русский](ru-AI-AGENTS) | [Svenska](sv-AI-AGENTS) | [ไทย](th-AI-AGENTS) | [Türkçe](tr-AI-AGENTS) | [Українська](uk-AI-AGENTS) | [Tiếng Việt](vi-AI-AGENTS) | [中文](zh-AI-AGENTS)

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

> **Languages:** [English](ar-AI-AGENTS) · العربية · [Čeština](ar-AI-AGENTS) · [Deutsch](ar-AI-AGENTS) · [Español](ar-AI-AGENTS) · [فارسی](ar-AI-AGENTS) · [Français](ar-AI-AGENTS) · [हिन्दी](ar-AI-AGENTS) · [Bahasa Indonesia](ar-AI-AGENTS) · [Italiano](ar-AI-AGENTS) · [日本語](ar-AI-AGENTS) · [한국어](ar-AI-AGENTS) · [Nederlands](ar-AI-AGENTS) · [Polski](ar-AI-AGENTS) · [Português](ar-AI-AGENTS) · [Русский](ar-AI-AGENTS) · [Svenska](ar-AI-AGENTS) · [ไทย](ar-AI-AGENTS) · [Türkçe](ar-AI-AGENTS) · [Українська](ar-AI-AGENTS) · [Tiếng Việt](ar-AI-AGENTS) · [中文](ar-AI-AGENTS)

---

# VD Infos لوكلاء الذكاء الاصطناعي

VD Infos **مبني ليُقرأ بواسطة الآلات، لا بواسطة الناس فقط**. يُنتج مُصحِّح طرق الجهاز قدرًا
كبيرًا من الأدلة المنظّمة, كل قيمة، مقروءة عبر كل طريقة، مصفوفة للمقارنة, وهذه الأدلة
أكثر فائدة بكثير للوكيل كبيانات منها كلقطة شاشة. لذلك تكون النتيجة بأكملها متاحة كمستند
واحد قابل للقراءة آليًا، والتطبيق مصمّم حول ذلك من الأساس.

إذا كنت مساعد برمجة ذكاء اصطناعي، أو أداة LLM، أو سكربت تحليل، أو أي أتمتة تصل إلى الجهاز
عبر shell، فهذه الصفحة لك.

## لماذا هو صديق للوكلاء

- **مستند واحد، لا شاشة.** الفحص بأكمله, كل مسبار، كل عدسة، كل حكم, هو كائن JSON واحد. لا
  OCR، ولا كشط شاشة، ولا نقر عبر البطاقات المطوية.
- **نفس البيانات التي تملكها الواجهة.** الملف ليس ملخصًا. إنه بالضبط ما يحتفظ به التطبيق
  داخليًا: تُظهر الشاشة القراءة الأولى لعنصر مطوي، والملف يحوي كلها.
- **شكل حتمي.** البنية مستقرة وموثّقة (انظر [EXPORT-FORMAT](ar-EXPORT-FORMAT))، بحيث يظل
  المحلّل المكتوب مرة واحدة يعمل.
- **لا شبكة، لا حساب، لا حالة للإدارة.** يقرأ التطبيق على الجهاز ويكتب ملفًا. يقرأ وكيلك
  الملف. هذا هو العقد كله.
- **دون اتصال بالتصميم.** لا يحتاج إلى إنترنت، فيعمل كما هو داخل بيئة مغلقة أو معزولة عن
  الشبكة قد يعمل فيها وكيل.

## القراءة بأمر واحد

كل فحص يكتب تقريره الكامل إلى التخزين الخاص بالتطبيق. بعد أن يكون فحص قد جرى، يقرأ الوكيل
النتيجة الكاملة بأمر واحد:

```sh
su -c cat /data/data/ru.vd171.vdinfos/files/last_snapshot.json
```

- **ما يحتويه:** كل مسبار بحكمه وقيمته من كل عدسة، في نفس الـ JSON الخاص بزر التصدير.
- **متى يتحدّث:** في نهاية كل فحص. شغّل فحصًا أولًا؛ الملف يحتفظ دائمًا بأحدث واحد.
- **المتطلب:** root، لأن الملف يقع في التخزين الخاص بالتطبيق. من دون root، استخدم بدلًا من
  ذلك إجراء **مشاركة / حفظ بصيغة JSON** داخل التطبيق واقرأ الملف الذي يُسلَّم للوكيل.

## سير عمل نموذجي للوكيل

1. تأكد من أن التطبيق مثبّت (ملف APK **SDK_35** من
   [Releases](https://github.com/VD171/VD-Infos/releases)).
2. شغّل فحصًا, شخص ينقر على الفحص، أو أتمتة تشغّل شاشة الفحص في التطبيق, وانتظر حتى
   ينتهي.
3. اقرأ `files/last_snapshot.json` بالأمر أعلاه.
4. حلّله باستخدام [صيغة التصدير](ar-EXPORT-FORMAT) كمخطَّطك: كرّر على المسابير، واقرأ
   `verdict` كل واحد، وصفّ قيم `values` لكل عدسة.
5. تصرّف بناءً على النتيجة المنظّمة في سير عملك الخاص.

يقرّر الوكيل ما تعنيه القراءات للمهمة المطروحة؛ VD Infos يوفّر الأدلة، نظيفة وكاملة.

## ما يحصل عليه الوكيل، وما لا يحصل عليه

- يحمل التقرير **كل قراءة وكل حكم**، بحيث يملك الوكيل الصورة الكاملة التي بناها التطبيق.
- القيم الحاملة للهوية (الأرقام التسلسلية وIMEI وعناوين MAC ومعرّفات الإعلانات وما شابه)
  تكون **مُقنَّعة في التقرير المشارك/المُصدَّر**، بحيث يبقى التقرير المتداول خاليًا من
  المعرّفات الشخصية مع احتفاظه بأحكامه وبنيته. ملف `last_snapshot.json` **الموجود على
  الجهاز**، القابل للقراءة فقط بواسطة التطبيق أو الـ root، يحتفظ بالقيم الحقيقية لوكيل محلي
  يحتاجها.

## توثيق، مكتوب ليُحلَّل

هذه الويكي منظّمة للقراءة الآلية بقدر ما هي للناس: أقسام قصيرة، وعناوين مستقرة، وأسماء حقول
صريحة، وصفحة [صيغة تصدير](ar-EXPORT-FORMAT) مخصّصة يمكن للوكيل أن يعاملها كمخطَّط. إذا كنت
تبني أداة فوق VD Infos، فابدأ هناك.

## صفحات ذات صلة

- [صيغة التصدير](ar-EXPORT-FORMAT), مخطَّط الـ JSON، حقلًا بحقل.
- [دليل المستخدم](ar-USER-GUIDE), التثبيت والفحص والمشاركة.
- [البنية](ar-ARCHITECTURE), كيف يُركَّب التطبيق.

<!-- doc-footer -->

---

> _تم إنشاء هذا التوثيق باستخدام Claude (Anthropic) ويتولى صيانته VD171. التصحيحات والتحسينات مرحّب بها؛ راجع [CONTRIBUTING.md](ar-CONTRIBUTING)._
