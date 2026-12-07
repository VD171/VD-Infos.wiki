**Languages:** [English](CONTRIBUTING) | [العربية](ar-CONTRIBUTING) | [Čeština](cs-CONTRIBUTING) | [Deutsch](de-CONTRIBUTING) | [Español](es-CONTRIBUTING) | [فارسی](fa-CONTRIBUTING) | [Français](fr-CONTRIBUTING) | [हिन्दी](hi-CONTRIBUTING) | [Bahasa Indonesia](id-CONTRIBUTING) | Italiano | [日本語](ja-CONTRIBUTING) | [한국어](ko-CONTRIBUTING) | [Nederlands](nl-CONTRIBUTING) | [Polski](pl-CONTRIBUTING) | [Português](pt-CONTRIBUTING) | [Русский](ru-CONTRIBUTING) | [Svenska](sv-CONTRIBUTING) | [ไทย](th-CONTRIBUTING) | [Türkçe](tr-CONTRIBUTING) | [Українська](uk-CONTRIBUTING) | [Tiếng Việt](vi-CONTRIBUTING) | [中文](zh-CONTRIBUTING)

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

> **Languages:** [English](it-CONTRIBUTING) · [العربية](it-CONTRIBUTING) · [Čeština](it-CONTRIBUTING) · [Deutsch](it-CONTRIBUTING) · [Español](it-CONTRIBUTING) · [فارسی](it-CONTRIBUTING) · [Français](it-CONTRIBUTING) · [हिन्दी](it-CONTRIBUTING) · [Bahasa Indonesia](it-CONTRIBUTING) · Italiano · [日本語](it-CONTRIBUTING) · [한국어](it-CONTRIBUTING) · [Nederlands](it-CONTRIBUTING) · [Polski](it-CONTRIBUTING) · [Português](it-CONTRIBUTING) · [Русский](it-CONTRIBUTING) · [Svenska](it-CONTRIBUTING) · [ไทย](it-CONTRIBUTING) · [Türkçe](it-CONTRIBUTING) · [Українська](it-CONTRIBUTING) · [Tiếng Việt](it-CONTRIBUTING) · [中文](it-CONTRIBUTING)

---

# Contribuire

Grazie per il tuo interesse in VD Infos. I contributi sono benvenuti: liste di rilevamento,
traduzioni, segnalazioni di bug, documentazione e codice. La maggior parte dei contributi non richiede Kotlin.

## Il contributo più semplice: le liste

Gran parte di ciò che l'app cerca risiede come **liste di testo semplice** sotto
`VDInfos/app/src/main/assets/data/`, non come codice. Aggiungere o rimuovere un target è modificare
una riga e aprire una pull request:

- `*_apps.txt`, un nome di pacchetto per riga.
- `props.txt`, il catalogo delle proprietà di sistema, `CATEGORY<tab>key`.
- `spoof_keys.txt`, la matrice delle impostazioni, `key:TYPE`.
- `known_certs.txt`, il catalogo dei certificati di firma, `SHA-256<tab>owner` (l'hash
  completo, preso da un APK reale con `apksigner verify --print-certs`).
- altri file `.txt`, una voce per riga (frammenti di nomi di moduli del kernel, nomi di file,
  e così via).

Un `#` inizia un commento e le righe vuote vengono ignorate. Alcuni file contengono alcuni campi separati da spazi
o tabulazioni per riga, o marcatori facoltativi, mantieni la forma delle righe già
presenti nel file.

## Regole di base

- **VD Infos legge la verità e non falsifica mai nulla.** Segnala ciò che ogni metodo ha
  restituito, esattamente. Non ammorbidire una lettura per farla sembrare più bella, e non aggiungere
  nulla che cambierebbe un valore anziché leggerlo.
- **La privacy è assoluta.** Tutto funziona sul dispositivo. Non aggiungere mai una chiamata di rete, o
  qualsiasi cosa che invii una lettura fuori dal dispositivo.
- **Le esportazioni restano mascherate.** I valori che portano un'identità sono mascherati in un report condiviso. Mantienilo
  così.

## Traduzioni

Le traduzioni sono un contributo prezioso. Il readme è tradotto per lingua
(`README.<lang>.md`), le stringhe dell'app per lingua, e questa documentazione sotto
`docs/<lang>/`. Mantieni la terminologia coerente all'interno di una lingua, corrispondi al tono esistente,
e non tradurre mai automaticamente un termine tecnico di cui non sei sicuro.

## Segnalare un bug

Apri un problema con il modello del tuo dispositivo, la versione di Android, e, se riguarda una lettura, un'
**esportazione** condivisa (i suoi valori che portano un'identità sono mascherati). L'esportazione è costruita per
esattamente questo.

## Codice

- Compila in release, mai in debug. Testa su un dispositivo reale. Vedi [Compilazione](it-BUILDING).
- Tieni i commenti fuori dal codice, i nomi spiegano l'intento. L'unica intestazione è il banner
  della licenza in cima a ciascun file sorgente.
- Corrispondi allo stile esistente e mantieni le modifiche focalizzate.

## Licenza

Contribuendo accetti che il tuo contributo sia concesso in licenza sotto la
**GNU AGPL-3.0-or-later** del progetto.

<!-- doc-footer -->

---

> _Questa documentazione è stata generata con Claude (Anthropic) ed è gestita da VD171. Correzioni e miglioramenti sono benvenuti, vedi [CONTRIBUTING.md](it-CONTRIBUTING)._
