**Languages:** [English](EXPORT-FORMAT) | [العربية](ar-EXPORT-FORMAT) | [Čeština](cs-EXPORT-FORMAT) | [Deutsch](de-EXPORT-FORMAT) | [Español](es-EXPORT-FORMAT) | فارسی | [Français](fr-EXPORT-FORMAT) | [हिन्दी](hi-EXPORT-FORMAT) | [Bahasa Indonesia](id-EXPORT-FORMAT) | [Italiano](it-EXPORT-FORMAT) | [日本語](ja-EXPORT-FORMAT) | [한국어](ko-EXPORT-FORMAT) | [Nederlands](nl-EXPORT-FORMAT) | [Polski](pl-EXPORT-FORMAT) | [Português](pt-EXPORT-FORMAT) | [Русский](ru-EXPORT-FORMAT) | [Svenska](sv-EXPORT-FORMAT) | [ไทย](th-EXPORT-FORMAT) | [Türkçe](tr-EXPORT-FORMAT) | [Українська](uk-EXPORT-FORMAT) | [Tiếng Việt](vi-EXPORT-FORMAT) | [中文](zh-EXPORT-FORMAT)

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

> **Languages:** [English](fa-EXPORT-FORMAT) · [العربية](fa-EXPORT-FORMAT) · [Čeština](fa-EXPORT-FORMAT) · [Deutsch](fa-EXPORT-FORMAT) · [Español](fa-EXPORT-FORMAT) · فارسی · [Français](fa-EXPORT-FORMAT) · [हिन्दी](fa-EXPORT-FORMAT) · [Bahasa Indonesia](fa-EXPORT-FORMAT) · [Italiano](fa-EXPORT-FORMAT) · [日本語](fa-EXPORT-FORMAT) · [한국어](fa-EXPORT-FORMAT) · [Nederlands](fa-EXPORT-FORMAT) · [Polski](fa-EXPORT-FORMAT) · [Português](fa-EXPORT-FORMAT) · [Русский](fa-EXPORT-FORMAT) · [Svenska](fa-EXPORT-FORMAT) · [ไทย](fa-EXPORT-FORMAT) · [Türkçe](fa-EXPORT-FORMAT) · [Українська](fa-EXPORT-FORMAT) · [Tiếng Việt](fa-EXPORT-FORMAT) · [中文](fa-EXPORT-FORMAT)

---

# قالب خروجی

گزارشی که VD Infos خروجی می‌گیرد, و `last_snapshot.json` که پس از هر اسکن می‌نویسد,
یک شیء JSON با شکلی پایدار و مستند است. این صفحه طرحواره است. ساختار را
توصیف می‌کند تا یک ابزار بتواند آن را تجزیه کند؛ کاوشگرهای منفرد را فهرست نمی‌کند
و هیچ خوانشی را برای شما تفسیر نمی‌کند.

## سطح بالا: عکس فوری

```json
{
  "takenAt": 1730000000000,
  "appVersion": "2.23",
  "results": [ /* ProbeResult objects */ ]
}
```

| فیلد | نوع | معنا |
|---|---|---|
| `takenAt` | number | زمانی که اسکن گرفته شد، epoch یونیکس به میلی‌ثانیه. |
| `appVersion` | string | نسخهٔ برنامه‌ای که گزارش را تولید کرد. |
| `results` | array | یک `ProbeResult` به‌ازای هر کاوشگر، به ترتیبی که برنامه آن‌ها را نگه می‌دارد. |

## یک نتیجه

هر ورودی در `results` یک کاوشگر با حکم خود و خوانش هر عدسی است.

```json
{
  "spec": { /* ProbeSpec */ },
  "values": [ /* LensValue objects */ ],
  "verdict": "MATCH",
  "detail": null
}
```

| فیلد | نوع | معنا |
|---|---|---|
| `spec` | object | چه چیزی کاوش شد (پایین‌تر را ببینید). |
| `values` | array | یک `LensValue` به‌ازای هر متدی که آن را خواند. |
| `verdict` | string | خوانش‌ها چگونه به هم مربوط‌اند ([حکم](#حکم) را ببینید). |
| `detail` | string or null | یادداشتی اختیاری دربارهٔ نتیجه. |

### spec (ProbeSpec)

```json
{
  "id": "identity:model",
  "title": "Model",
  "category": "IDENTITY",
  "lenses": ["JAVA", "NATIVE", "SHELL"],
  "note": null,
  "sensitive": false,
  "solution": null
}
```

| فیلد | نوع | معنا |
|---|---|---|
| `id` | string | شناسهٔ پایدار کاوشگر. |
| `title` | string | نام انسان‌خوان. |
| `category` | string | یکی از [دسته‌ها](#دسته). |
| `lenses` | array | عدسی‌هایی که این کاوشگر استفاده می‌کند. |
| `note` | string or null | زمینهٔ اختیاری. |
| `sensitive` | boolean | `true` هنگامی که مقدار هویت‌دار است؛ چنین مقادیری **در گزارش خروجی‌گرفته‌شده پوشانده می‌شوند** ([پوشاندن](#پوشاندن) را ببینید). |
| `solution` | string or null | یک فیلد اشارهٔ اختیاری؛ ممکن است غایب یا null باشد. |

### values (LensValue)

```json
{
  "lens": "JAVA",
  "source": "Build.MODEL",
  "value": "Pixel 9",
  "error": null,
  "elapsedMicros": 42,
  "compare": true,
  "detail": null
}
```

| فیلد | نوع | معنا |
|---|---|---|
| `lens` | string | کدام متد آن را خواند ([عدسی](#عدسی) را ببینید). |
| `source` | string | فراخوانی یا مسیر دقیق پشت این خوانش. |
| `value` | string or null | آنچه آن متد برگرداند؛ اگر چیزی نخواند `null`. |
| `error` | string or null | هنگامی که متد شکست خورد حاضر است. |
| `elapsedMicros` | number | خوانش چقدر طول کشید، به میکروثانیه. |
| `compare` | boolean | `true` اگر این خوانش در حکم شرکت کند؛ `false` اگر تنها برای اطلاعات نشان داده شود. |
| `detail` | string or null | یادداشتی اختیاری دربارهٔ این خوانش. |

## شمارش‌ها

### حکم

| مقدار | معنا |
|---|---|
| `MATCH` | همهٔ عدسی‌های قابل‌مقایسه موافق بودند. |
| `MISMATCH` | عدسی‌های قابل‌مقایسه موافق نبودند. |
| `SINGLE` | تنها یک عدسی توانست آن را بخواند. |
| `INFO` | برای مرجع خوانده شد، نه برای رأی‌گیری. |
| `EMPTY` | هیچ عدسی‌ای مقداری نخواند. |
| `ERROR` | بدون مقدار، و دست‌کم یک عدسی خطا داد. |

### عدسی

| مقدار | برچسب |
|---|---|
| `JAVA` | Java / SDK |
| `NATIVE` | بومی / JNI |
| `SHELL` | شِل از طریق JVM |
| `SHELL_NATIVE` | شِل از طریق JNI |
| `ATTEST` | TEE / گواهی |

### دسته

`IDENTITY`، `FINGERPRINT`، `TELEPHONY`، `NETWORK`، `LOCALE`، `BOOT`، `BUILD`،
`HARDWARE`، `DISPLAY`، `SENSORS`، `MEDIA`، `STORAGE`، `PROCESS`، `PACKAGES`،
`ACCOUNTS`، `WEBVIEW`، `SECURITY`، `INTEGRITY`، `EMULATOR`، `SYSTEM`.

## پوشاندن

هنگامی که `spec.sensitive` برابر `true` است، خوانش‌های کاوشگر یک مقدار هویت‌دار حمل می‌کنند
(یک شماره سریال، IMEI، نشانی MAC، شناسهٔ تبلیغاتی و مانند آن). در گزارش **به‌اشتراک‌گذاشته یا خروجی‌گرفته‌شده**
آن مقادیر، و جزئیاتشان، با یک نشانگر حذف جایگزین می‌شوند تا یک
گزارش که در جایی عمومی چسبانده می‌شود شناسه‌های شخصی را لو ندهد؛ کاوشگر، حکم
آن و ساختار حفظ می‌شوند. فایل `last_snapshot.json` **روی‌دستگاه**،
که تنها به‌دست برنامه یا به‌دست روت خواندنی است، مقادیر واقعی را نگه می‌دارد.

## خواندن آن

یک تجزیهٔ کمینه: روی `results` تکرار کنید، هر `verdict` را بخوانید، و برای تصویری کامل
`values` را بر پایهٔ `lens` آن‌ها کنار هم بچینید. شکل بالا در طول انتشارها پایدار است؛ در برابر
این نام‌های فیلد تجزیه کنید نه موقعیت‌های روی صفحه.

برای اینکه چگونه فایل را روی دستگاه به‌دست آورید [عامل‌های هوش مصنوعی](fa-AI-AGENTS) را ببینید.

<!-- doc-footer -->

---

> _این مستندات با Claude (Anthropic) تولید شده و توسط VD171 نگهداری می‌شود. اصلاحات و بهبودها خوش‌آمد است؛ به [CONTRIBUTING.md](fa-CONTRIBUTING) مراجعه کنید._
