**Languages:** [English](AI-AGENTS) | [العربية](ar-AI-AGENTS) | Čeština | [Deutsch](de-AI-AGENTS) | [Español](es-AI-AGENTS) | [فارسی](fa-AI-AGENTS) | [Français](fr-AI-AGENTS) | [हिन्दी](hi-AI-AGENTS) | [Bahasa Indonesia](id-AI-AGENTS) | [Italiano](it-AI-AGENTS) | [日本語](ja-AI-AGENTS) | [한국어](ko-AI-AGENTS) | [Nederlands](nl-AI-AGENTS) | [Polski](pl-AI-AGENTS) | [Português](pt-AI-AGENTS) | [Русский](ru-AI-AGENTS) | [Svenska](sv-AI-AGENTS) | [ไทย](th-AI-AGENTS) | [Türkçe](tr-AI-AGENTS) | [Українська](uk-AI-AGENTS) | [Tiếng Việt](vi-AI-AGENTS) | [中文](zh-AI-AGENTS)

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

> **Languages:** [English](cs-AI-AGENTS) · [العربية](cs-AI-AGENTS) · Čeština · [Deutsch](cs-AI-AGENTS) · [Español](cs-AI-AGENTS) · [فارسی](cs-AI-AGENTS) · [Français](cs-AI-AGENTS) · [हिन्दी](cs-AI-AGENTS) · [Bahasa Indonesia](cs-AI-AGENTS) · [Italiano](cs-AI-AGENTS) · [日本語](cs-AI-AGENTS) · [한국어](cs-AI-AGENTS) · [Nederlands](cs-AI-AGENTS) · [Polski](cs-AI-AGENTS) · [Português](cs-AI-AGENTS) · [Русский](cs-AI-AGENTS) · [Svenska](cs-AI-AGENTS) · [ไทย](cs-AI-AGENTS) · [Türkçe](cs-AI-AGENTS) · [Українська](cs-AI-AGENTS) · [Tiếng Việt](cs-AI-AGENTS) · [中文](cs-AI-AGENTS)

---

# VD Infos pro AI agenty

VD Infos je **postaven tak, aby ho četly stroje, nejen lidé**. Ladicí nástroj metod
zařízení produkuje spoustu strukturovaných důkazů, každou hodnotu, přečtenou přes každou
metodu, seřazenou pro porovnání, a tyto důkazy jsou pro agenta mnohem užitečnější jako
data než jako snímek obrazovky. Proto je celý výsledek dostupný jako jeden strojově
čitelný dokument a aplikace je kolem toho navržena od základu.

Pokud jste AI programátorský asistent, LLM nástroj, analytický skript nebo jakákoli
automatizace, která dosáhne na zařízení přes shell, tato stránka je pro vás.

## Proč je přívětivý k agentům

- **Jeden dokument, ne obrazovka.** Celý sken, každá sonda, každá čočka, každý verdikt,
  je jediný objekt JSON. Žádné OCR, žádné škrábání obrazovky, žádné proklikávání sbalených
  karet.
- **Stejná data, jaká má uživatelské rozhraní.** Soubor není souhrn. Je přesně tím, co
  aplikace uchovává interně: obrazovka ukazuje první naměřený údaj sbalené položky, soubor
  má všechny.
- **Deterministický tvar.** Struktura je stabilní a zdokumentovaná (viz
  [EXPORT-FORMAT](cs-EXPORT-FORMAT)), takže jednou napsaný parser dál funguje.
- **Žádná síť, žádný účet, žádný stav ke správě.** Aplikace čte na zařízení a zapisuje
  soubor. Váš agent čte soubor. To je celá smlouva.
- **Offline od základu.** Nepotřebuje internet, takže běží stejně uvnitř uzavřeného nebo
  vzduchově izolovaného prostředí, ve kterém může agent pracovat.

## Čtení jedním příkazem

Každý sken zapíše svou úplnou zprávu do soukromého úložiště aplikace. Poté, co proběhl
sken, přečte agent úplný výsledek jediným příkazem:

```sh
su -c cat /data/data/ru.vd171.vdinfos/files/last_snapshot.json
```

- **Co obsahuje:** každou sondu s jejím verdiktem a hodnotou z každé čočky, ve stejném
  JSON jako tlačítko exportu.
- **Kdy se aktualizuje:** na konci každého skenu. Spusťte nejprve sken, soubor vždy
  obsahuje ten nejnovější.
- **Požadavek:** root, protože soubor leží v soukromém úložišti aplikace. Bez rootu místo
  toho použijte v aplikaci akci **sdílet / uložit jako JSON** a přečtěte soubor, který je
  agentovi předán.

## Typický tok agenta

1. Ujistěte se, že je aplikace nainstalovaná (APK **SDK_35** z
   [Releases](https://github.com/VD171/VD-Infos/releases)).
2. Spusťte sken, člověk klepne na sken, nebo automatizace spustí obrazovku skenu
   aplikace, a počkejte, až skončí.
3. Přečtěte `files/last_snapshot.json` výše uvedeným příkazem.
4. Parsujte ho s [formátem exportu](cs-EXPORT-FORMAT) jako svým schématem: iterujte přes
   sondy, přečtěte `verdict` každé z nich a seřaďte `values` podle čočky.
5. Jednejte podle strukturovaného výsledku ve svém vlastním pracovním postupu.

Agent rozhoduje, co naměřené údaje znamenají pro daný úkol, VD Infos dodává důkazy, čistě
a úplně.

## Co agent dostane a co ne

- Zpráva nese **každý naměřený údaj a každý verdikt**, takže agent má úplný obraz, který
  aplikace sestavila.
- Hodnoty nesoucí identitu (sériová čísla, IMEI, MAC adresy, reklamní ID a podobně) jsou
  **ve sdílené/exportované zprávě maskované**, takže předávaná zpráva zůstává bez osobních
  identifikátorů, přičemž si zachovává své verdikty a strukturu. Soubor
  `last_snapshot.json` **na zařízení**, čitelný jen aplikací nebo rootem, uchovává
  skutečné hodnoty pro místního agenta, který je potřebuje.

## Dokumentace, psaná pro parsování

Tato wiki je strukturována pro strojové čtení stejně jako pro lidi: krátké sekce, stabilní
nadpisy, explicitní názvy polí a vyhrazená stránka [formátu exportu](cs-EXPORT-FORMAT),
kterou agent může brát jako schéma. Pokud stavíte nástroj nad VD Infos, začněte tam.

## Související stránky

- [Formát exportu](cs-EXPORT-FORMAT), schéma JSON, pole po poli.
- [Uživatelská příručka](cs-USER-GUIDE), instalace, skenování a sdílení.
- [Architektura](cs-ARCHITECTURE), jak je aplikace poskládaná.

<!-- doc-footer -->

---

> _Tato dokumentace byla vytvořena pomocí Claude (Anthropic) a spravuje ji VD171. Opravy a vylepšení jsou vítány, viz [CONTRIBUTING.md](cs-CONTRIBUTING)._
