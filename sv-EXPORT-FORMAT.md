**Languages:** [English](EXPORT-FORMAT) | [العربية](ar-EXPORT-FORMAT) | [Čeština](cs-EXPORT-FORMAT) | [Deutsch](de-EXPORT-FORMAT) | [Español](es-EXPORT-FORMAT) | [فارسی](fa-EXPORT-FORMAT) | [Français](fr-EXPORT-FORMAT) | [हिन्दी](hi-EXPORT-FORMAT) | [Bahasa Indonesia](id-EXPORT-FORMAT) | [Italiano](it-EXPORT-FORMAT) | [日本語](ja-EXPORT-FORMAT) | [한국어](ko-EXPORT-FORMAT) | [Nederlands](nl-EXPORT-FORMAT) | [Polski](pl-EXPORT-FORMAT) | [Português](pt-EXPORT-FORMAT) | [Русский](ru-EXPORT-FORMAT) | Svenska | [ไทย](th-EXPORT-FORMAT) | [Türkçe](tr-EXPORT-FORMAT) | [Українська](uk-EXPORT-FORMAT) | [Tiếng Việt](vi-EXPORT-FORMAT) | [中文](zh-EXPORT-FORMAT)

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

> **Languages:** [English](sv-EXPORT-FORMAT) · [العربية](sv-EXPORT-FORMAT) · [Čeština](sv-EXPORT-FORMAT) · [Deutsch](sv-EXPORT-FORMAT) · [Español](sv-EXPORT-FORMAT) · [فارسی](sv-EXPORT-FORMAT) · [Français](sv-EXPORT-FORMAT) · [हिन्दी](sv-EXPORT-FORMAT) · [Bahasa Indonesia](sv-EXPORT-FORMAT) · [Italiano](sv-EXPORT-FORMAT) · [日本語](sv-EXPORT-FORMAT) · [한국어](sv-EXPORT-FORMAT) · [Nederlands](sv-EXPORT-FORMAT) · [Polski](sv-EXPORT-FORMAT) · [Português](sv-EXPORT-FORMAT) · [Русский](sv-EXPORT-FORMAT) · Svenska · [ไทย](sv-EXPORT-FORMAT) · [Türkçe](sv-EXPORT-FORMAT) · [Українська](sv-EXPORT-FORMAT) · [Tiếng Việt](sv-EXPORT-FORMAT) · [中文](sv-EXPORT-FORMAT)

---

# Exportformat

Rapporten VD Infos exporterar, och `last_snapshot.json` den skriver efter varje skanning, är ett
JSON-objekt med en stabil, dokumenterad form. Den här sidan är schemat. Den beskriver strukturen så
att ett verktyg kan tolka den, den listar inte de enskilda sonderna och tolkar inte någon avläsning
åt dig.

## Översta nivån: ögonblicksbilden

```json
{
  "takenAt": 1730000000000,
  "appVersion": "2.27",
  "results": [ /* ProbeResult objects */ ]
}
```

| Fält | Typ | Betydelse |
|---|---|---|
| `takenAt` | number | När skanningen togs, Unix-epok i millisekunder. |
| `appVersion` | string | Appversionen som producerade rapporten. |
| `results` | array | En `ProbeResult` per sond, i den ordning appen håller dem. |

## Ett resultat

Varje post i `results` är en sond med sitt domslut och varje linsavläsning.

```json
{
  "spec": { /* ProbeSpec */ },
  "values": [ /* LensValue objects */ ],
  "verdict": "MATCH",
  "detail": null
}
```

| Fält | Typ | Betydelse |
|---|---|---|
| `spec` | object | Vad som sondades (se nedan). |
| `values` | array | En `LensValue` per metod som läste den. |
| `verdict` | string | Hur avläsningarna förhåller sig (se [Domslut](#domslut)). |
| `detail` | string eller null | En valfri anteckning om resultatet. |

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

| Fält | Typ | Betydelse |
|---|---|---|
| `id` | string | Stabil identifierare för sonden. |
| `title` | string | Människoläsbart namn. |
| `category` | string | En av [kategorierna](#kategori). |
| `lenses` | array | Linserna som denna sond använder. |
| `note` | string eller null | Valfri kontext. |
| `sensitive` | boolean | `true` när värdet är identitetsbärande; sådana värden är **maskerade i den exporterade rapporten** (se [Maskering](#maskering)). |
| `solution` | string eller null | Ett valfritt tipsfält; kan saknas eller vara null. |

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

| Fält | Typ | Betydelse |
|---|---|---|
| `lens` | string | Vilken metod som läste den (se [Lins](#lins)). |
| `source` | string | Det exakta anropet eller sökvägen bakom denna avläsning. |
| `value` | string eller null | Vad den metoden returnerade; `null` om den inte läste något. |
| `error` | string eller null | Närvarande när metoden misslyckades. |
| `elapsedMicros` | number | Hur lång tid avläsningen tog, i mikrosekunder. |
| `compare` | boolean | `true` om denna avläsning deltar i domslutet; `false` om den visas endast som information. |
| `detail` | string eller null | En valfri anteckning om denna avläsning. |

## Uppräkningar

### Domslut

| Värde | Betydelse |
|---|---|
| `MATCH` | Varje jämförbar lins var överens. |
| `MISMATCH` | De jämförbara linserna var inte överens. |
| `SINGLE` | Endast en lins kunde läsa den. |
| `INFO` | Läst för referens, inte röstad om. |
| `EMPTY` | Ingen lins läste ett värde. |
| `ERROR` | Inget värde, och minst en lins gav fel. |

### Lins

| Värde | Etikett |
|---|---|
| `JAVA` | Java / SDK |
| `NATIVE` | Native / JNI |
| `SHELL` | Shell via JVM |
| `SHELL_NATIVE` | Shell via JNI |
| `ATTEST` | TEE / Attestation |

### Kategori

`IDENTITY`, `FINGERPRINT`, `TELEPHONY`, `NETWORK`, `LOCALE`, `BOOT`, `BUILD`,
`HARDWARE`, `DISPLAY`, `SENSORS`, `MEDIA`, `STORAGE`, `PROCESS`, `PACKAGES`,
`ACCOUNTS`, `WEBVIEW`, `SECURITY`, `INTEGRITY`, `EMULATOR`, `SYSTEM`.

## Maskering

När `spec.sensitive` är `true` bär sondens avläsningar ett identitetsbärande värde (ett
serienummer, IMEI, MAC-adress, annons-ID och liknande). I den **delade eller exporterade** rapporten
ersätts de värdena, och deras detaljer, med en redigeringsmarkör så att en rapport som klistras in
på en offentlig plats inte läcker personliga identifierare, sonden, dess domslut och strukturen
bevaras. Kopian på enheten, `last_snapshot.json`, läsbar endast av appen eller av root, behåller de
verkliga värdena.

## Att läsa den

En minimal tolkning: iterera `results`, läs varje `verdict`, och för en fullständig bild ställ upp
`values` efter deras `lens`. Formen ovan är stabil över releaser, tolka mot dessa fältnamn snarare
än skärmpositioner.

Se [AI-agenter](sv-AI-AGENTS) för hur man erhåller filen på enheten.

<!-- doc-footer -->

---

> _Denna dokumentation genererades med Claude (Anthropic) och underhålls av VD171. Rättelser och förbättringar välkomnas, se [CONTRIBUTING.md](sv-CONTRIBUTING)._
