**Languages:** [English](AI-AGENTS) | [العربية](ar-AI-AGENTS) | [Čeština](cs-AI-AGENTS) | [Deutsch](de-AI-AGENTS) | [Español](es-AI-AGENTS) | [فارسی](fa-AI-AGENTS) | [Français](fr-AI-AGENTS) | [हिन्दी](hi-AI-AGENTS) | [Bahasa Indonesia](id-AI-AGENTS) | Italiano | [日本語](ja-AI-AGENTS) | [한국어](ko-AI-AGENTS) | [Nederlands](nl-AI-AGENTS) | [Polski](pl-AI-AGENTS) | [Português](pt-AI-AGENTS) | [Русский](ru-AI-AGENTS) | [Svenska](sv-AI-AGENTS) | [ไทย](th-AI-AGENTS) | [Türkçe](tr-AI-AGENTS) | [Українська](uk-AI-AGENTS) | [Tiếng Việt](vi-AI-AGENTS) | [中文](zh-AI-AGENTS)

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

> **Languages:** [English](it-AI-AGENTS) · [العربية](it-AI-AGENTS) · [Čeština](it-AI-AGENTS) · [Deutsch](it-AI-AGENTS) · [Español](it-AI-AGENTS) · [فارسی](it-AI-AGENTS) · [Français](it-AI-AGENTS) · [हिन्दी](it-AI-AGENTS) · [Bahasa Indonesia](it-AI-AGENTS) · Italiano · [日本語](it-AI-AGENTS) · [한국어](it-AI-AGENTS) · [Nederlands](it-AI-AGENTS) · [Polski](it-AI-AGENTS) · [Português](it-AI-AGENTS) · [Русский](it-AI-AGENTS) · [Svenska](it-AI-AGENTS) · [ไทย](it-AI-AGENTS) · [Türkçe](it-AI-AGENTS) · [Українська](it-AI-AGENTS) · [Tiếng Việt](it-AI-AGENTS) · [中文](it-AI-AGENTS)

---

# VD Infos per gli agenti AI

VD Infos è **costruito per essere letto dalle macchine, non solo dalle persone**. Un debugger dei metodi
del dispositivo produce una grande quantità di prove strutturate, ogni valore, letto attraverso ogni
metodo, allineato per il confronto, e quelle prove sono molto più utili a un agente come
dati che come screenshot. Perciò l'intero risultato è disponibile come un unico documento leggibile
dalle macchine, e l'app è progettata attorno a questo fin dalle fondamenta.

Se sei un assistente di programmazione AI, uno strumento LLM, uno script di analisi o una qualsiasi automazione
che raggiunge il dispositivo attraverso una shell, questa pagina è per te.

## Perché è adatto agli agenti

- **Un documento, non uno schermo.** L'intera scansione, ogni sonda, ogni lente, ogni
  verdetto, è un singolo oggetto JSON. Nessun OCR, nessuno scraping dello schermo, nessun tocco tra
  schede compresse.
- **Gli stessi dati che ha la UI.** Il file non è un riepilogo. È esattamente ciò che l'app
  conserva internamente: lo schermo mostra la prima lettura di un elemento compresso, il file
  le ha tutte.
- **Forma deterministica.** La struttura è stabile e documentata (vedi
  [EXPORT-FORMAT](it-EXPORT-FORMAT)), così un parser scritto una volta continua a funzionare.
- **Nessuna rete, nessun account, nessuno stato da gestire.** L'app legge sul dispositivo e scrive un
  file. Il tuo agente legge il file. Questo è tutto il contratto.
- **Offline per progettazione.** Non ha bisogno di internet, quindi funziona allo stesso modo all'interno di un ambiente
  isolato o air-gapped in cui un agente potrebbe operare.

## La lettura con un solo comando

Ogni scansione scrive il suo report completo nell'archivio privato dell'app. Dopo che una scansione è stata eseguita,
un agente legge il risultato completo con un singolo comando:

```sh
su -c cat /data/data/ru.vd171.vdinfos/files/last_snapshot.json
```

- **Cosa contiene:** ogni sonda con il suo verdetto e il valore di ogni lente,
  nello stesso JSON del pulsante di esportazione.
- **Quando si aggiorna:** alla fine di ogni scansione. Esegui prima una scansione, il file contiene sempre
  l'ultima.
- **Requisito:** root, perché il file risiede nell'archivio privato dell'app. Senza
  root, usa invece l'azione **condividi / salva come JSON** all'interno dell'app e leggi il file che l'agente
  riceve.

## Un tipico flusso di un agente

1. Assicurati che l'app sia installata (l'APK **SDK_35** da
   [Releases](https://github.com/VD171/VD-Infos/releases)).
2. Avvia una scansione, una persona tocca scansiona, o un'automazione lancia la schermata di scansione
   dell'app, e attendi che finisca.
3. Leggi `files/last_snapshot.json` con il comando sopra.
4. Analizzalo con il [formato di esportazione](it-EXPORT-FORMAT) come tuo schema: itera le
   sonde, leggi il `verdict` di ciascuna, e allinea i `values` per lente.
5. Agisci sul risultato strutturato nel tuo flusso di lavoro.

L'agente decide cosa significhino le letture per il compito in questione, VD Infos fornisce le
prove, in modo pulito e completo.

## Cosa ottiene l'agente, e cosa no

- Il report contiene **ogni lettura e ogni verdetto**, così un agente ha il quadro
  completo costruito dall'app.
- I valori che portano un'identità (numeri di serie, IMEI, indirizzi MAC, ID pubblicitari e simili)
  sono **mascherati nel report condiviso/esportato**, così un report che circola resta privo di
  identificatori personali pur mantenendo i suoi verdetti e la sua struttura. Il
  `last_snapshot.json` **sul dispositivo**, leggibile solo dall'app o da root, conserva i valori reali per un
  agente locale che ne ha bisogno.

## Documentazione, scritta per essere analizzata

Questo wiki è strutturato per la lettura automatica tanto quanto per le persone: sezioni brevi,
intestazioni stabili, nomi di campo espliciti, e una pagina dedicata al [formato di esportazione](it-EXPORT-FORMAT)
che un agente può trattare come uno schema. Se stai costruendo uno strumento sopra VD Infos,
parti da lì.

## Pagine correlate

- [Formato di esportazione](it-EXPORT-FORMAT), lo schema JSON, campo per campo.
- [Guida utente](it-USER-GUIDE), installazione, scansione e condivisione.
- [Architettura](it-ARCHITECTURE), come è messa insieme l'app.

<!-- doc-footer -->

---

> _Questa documentazione è stata generata con Claude (Anthropic) ed è gestita da VD171. Correzioni e miglioramenti sono benvenuti, vedi [CONTRIBUTING.md](it-CONTRIBUTING)._
