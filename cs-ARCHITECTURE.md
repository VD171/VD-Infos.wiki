**Languages:** [English](ARCHITECTURE) | [العربية](ar-ARCHITECTURE) | Čeština | [Deutsch](de-ARCHITECTURE) | [Español](es-ARCHITECTURE) | [فارسی](fa-ARCHITECTURE) | [Français](fr-ARCHITECTURE) | [हिन्दी](hi-ARCHITECTURE) | [Bahasa Indonesia](id-ARCHITECTURE) | [Italiano](it-ARCHITECTURE) | [日本語](ja-ARCHITECTURE) | [한국어](ko-ARCHITECTURE) | [Nederlands](nl-ARCHITECTURE) | [Polski](pl-ARCHITECTURE) | [Português](pt-ARCHITECTURE) | [Русский](ru-ARCHITECTURE) | [Svenska](sv-ARCHITECTURE) | [ไทย](th-ARCHITECTURE) | [Türkçe](tr-ARCHITECTURE) | [Українська](uk-ARCHITECTURE) | [Tiếng Việt](vi-ARCHITECTURE) | [中文](zh-ARCHITECTURE)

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

> **Languages:** [English](cs-ARCHITECTURE) · [العربية](cs-ARCHITECTURE) · Čeština · [Deutsch](cs-ARCHITECTURE) · [Español](cs-ARCHITECTURE) · [فارسی](cs-ARCHITECTURE) · [Français](cs-ARCHITECTURE) · [हिन्दी](cs-ARCHITECTURE) · [Bahasa Indonesia](cs-ARCHITECTURE) · [Italiano](cs-ARCHITECTURE) · [日本語](cs-ARCHITECTURE) · [한국어](cs-ARCHITECTURE) · [Nederlands](cs-ARCHITECTURE) · [Polski](cs-ARCHITECTURE) · [Português](cs-ARCHITECTURE) · [Русский](cs-ARCHITECTURE) · [Svenska](cs-ARCHITECTURE) · [ไทย](cs-ARCHITECTURE) · [Türkçe](cs-ARCHITECTURE) · [Українська](cs-ARCHITECTURE) · [Tiếng Việt](cs-ARCHITECTURE) · [中文](cs-ARCHITECTURE)

---

# Architektura

Toto je mapa vysoké úrovně toho, jak je VD Infos poskládán. Popisuje tvar aplikace, ne
katalog toho, co čte: smyslem ladicího nástroje metod je položit každý naměřený údaj před
vás, a jejich čtení je na vás, na vašem vlastním zařízení.

## Cíle návrhu

- **Jedna hodnota, každá metoda.** Pro každou informaci ji přečtěte přes každou metodu,
  která ji umí přečíst, a seřaďte naměřené údaje. Ladicí nástroj vynáší důkazy na povrch;
  nevynáší soud.
- **Na zařízení a tiše.** Žádná síť, žádný účet, žádná práce na pozadí. Aplikace běží jen,
  když je otevřená.
- **Čitelné stroji.** Celý výsledek je jeden strojově čitelný dokument, takže nástroj
  dostane stejný obraz jako člověk. Viz [AI agenti](cs-AI-AGENTS).
- **Malé tam, kde na tom záleží.** Nativní komponenta je držena záměrně drobná a
  jednoduchá.

## Čočky

*Čočka* je jeden způsob čtení hodnoty. Stejná hodnota je čtena přes několik, aby bylo
možné je porovnat:

| Čočka | Co to je |
|---|---|
| **Java / SDK** | Platformové API, které volá běžná aplikace. |
| **Nativní / JNI** | Stejná hodnota čtená z nativního kódu. |
| **Shell přes JVM** | Příkaz shellu spuštěný JVM. |
| **Shell přes JNI** | Stejný příkaz spuštěný z nativního kódu. |
| **TEE / Atestace** | Hardwarově podložená atestace klíčů, kde se uplatňuje. |

Seřazení čoček je celá myšlenka: aplikace ukazuje, kde se čtení shodují a kde se liší. Co
znamená rozdíl pro danou hodnotu, na daném zařízení, je na vás, abyste si přečetli.

## Jak sken probíhá

```
core/model      immutable domain: Lens, Category, Verdict, ProbeSpec, ProbeResult
probe/          the probes and the bridges they use (JNI, reflection, data lists)
engine/         ProbeEngine: parallel fan-out, streams results as they land
data/           SnapshotStore (persist the report), Exporter (share as JSON / text)
ui/             Jetpack Compose, Material 3, dynamic colour, live progress
cpp/            native_probes.cpp: the native lens, dependency-free
```

- **Paralelismus.** Sondy se rozvětví napříč dispatcherem s omezeným počtem povolení;
  výsledky streamují do uživatelského rozhraní, jak se dokončují, s živým ukazatelem
  postupu.
- **Nic na pozadí.** Žádné služby a žádné naplánované skeny. Aplikace čte jen, když je
  otevřená, a sama se zavře, když je ponechána nečinná.
- **Nativní vrstva.** Jedna malá `.so` bez závislostí, vázaná podle názvu přes
  `RegisterNatives`, držená záměrně drobná a jednoduchá.

## Zpráva

Každý sken produkuje `Snapshot`: čas, kdy byl pořízen, verzi aplikace a seznam výsledků,
jeden na sondu, každý s naměřenými údaji z každé čočky a verdiktem o tom, jak spolu
souvisejí. Aplikace to po každém skenu uchová do soukromého úložiště a může exportovat
stejná data. Struktura je zdokumentována jako [formát exportu](cs-EXPORT-FORMAT).

## Rozšiřování

Většina toho, co aplikace hledá, žije jako **seznamy prostého textu** pod
`assets/data/`, ne jako kód. Přidání nebo odebrání cíle je úprava jednoho řádku. Viz
[Přispívání](cs-CONTRIBUTING).

## Co VD Infos nikdy nedělá

- Nikdy nemění nic na vašem systému. Pouze čte a porovnává.
- Nikdy nemluví se sítí. Funguje plně offline.
- Nikdy neběží na pozadí, neplánuje sken ani neudržuje službu naživu.
- Nikdy neodesílá naměřený údaj nikam. Zpráva opustí zařízení jen, když ji sdílíte nebo
  uložíte, s maskovanými hodnotami nesoucími identitu.

<!-- doc-footer -->

---

> _Tato dokumentace byla vytvořena pomocí Claude (Anthropic) a spravuje ji VD171. Opravy a vylepšení jsou vítány, viz [CONTRIBUTING.md](cs-CONTRIBUTING)._
