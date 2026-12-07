**Languages:** [English](AI-AGENTS) | [العربية](ar-AI-AGENTS) | [Čeština](cs-AI-AGENTS) | [Deutsch](de-AI-AGENTS) | [Español](es-AI-AGENTS) | [فارسی](fa-AI-AGENTS) | [Français](fr-AI-AGENTS) | [हिन्दी](hi-AI-AGENTS) | [Bahasa Indonesia](id-AI-AGENTS) | [Italiano](it-AI-AGENTS) | [日本語](ja-AI-AGENTS) | [한국어](ko-AI-AGENTS) | [Nederlands](nl-AI-AGENTS) | [Polski](pl-AI-AGENTS) | [Português](pt-AI-AGENTS) | [Русский](ru-AI-AGENTS) | Svenska | [ไทย](th-AI-AGENTS) | [Türkçe](tr-AI-AGENTS) | [Українська](uk-AI-AGENTS) | [Tiếng Việt](vi-AI-AGENTS) | [中文](zh-AI-AGENTS)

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

> **Languages:** [English](sv-AI-AGENTS) · [العربية](sv-AI-AGENTS) · [Čeština](sv-AI-AGENTS) · [Deutsch](sv-AI-AGENTS) · [Español](sv-AI-AGENTS) · [فارسی](sv-AI-AGENTS) · [Français](sv-AI-AGENTS) · [हिन्दी](sv-AI-AGENTS) · [Bahasa Indonesia](sv-AI-AGENTS) · [Italiano](sv-AI-AGENTS) · [日本語](sv-AI-AGENTS) · [한국어](sv-AI-AGENTS) · [Nederlands](sv-AI-AGENTS) · [Polski](sv-AI-AGENTS) · [Português](sv-AI-AGENTS) · [Русский](sv-AI-AGENTS) · Svenska · [ไทย](sv-AI-AGENTS) · [Türkçe](sv-AI-AGENTS) · [Українська](sv-AI-AGENTS) · [Tiếng Việt](sv-AI-AGENTS) · [中文](sv-AI-AGENTS)

---

# VD Infos för AI-agenter

VD Infos är **byggd för att läsas av maskiner, inte bara av människor**. En metoddebugger för
enheter producerar en mängd strukturerade bevis, varje värde, läst genom varje metod, uppställt
för jämförelse, och de bevisen är långt mer användbara för en agent som data än som en skärmbild.
Så hela resultatet är tillgängligt som ett maskinläsbart dokument, och appen är utformad kring det
från grunden.

Om du är en AI-kodassistent, ett LLM-verktyg, ett analysskript eller någon automation som når
enheten genom ett skal, är den här sidan för dig.

## Varför den är agentvänlig

- **Ett dokument, inte en skärm.** Hela skanningen, varje sond, varje lins, varje domslut, är
  ett enda JSON-objekt. Ingen OCR, ingen skärmskrapning, inget tryckande genom hopfällda kort.
- **Samma data som gränssnittet har.** Filen är inte en sammanfattning. Den är exakt vad appen
  håller internt: skärmen visar den första avläsningen av ett hopfällt objekt, filen har dem alla.
- **Deterministisk form.** Strukturen är stabil och dokumenterad (se
  [EXPORT-FORMAT](sv-EXPORT-FORMAT)), så en parser som skrivs en gång fortsätter fungera.
- **Inget nätverk, inget konto, inget tillstånd att hantera.** Appen läser på enheten och skriver
  en fil. Din agent läser filen. Det är hela kontraktet.
- **Offline av design.** Den behöver inget internet, så den körs likadant inuti en nedlåst eller
  luftgapad miljö som en agent kan arbeta i.

## Läsningen med ett kommando

Varje skanning skriver sin fullständiga rapport till appens privata lagring. Efter att en skanning
har körts läser en agent det fullständiga resultatet med ett enda kommando:

```sh
su -c cat /data/data/ru.vd171.vdinfos/files/last_snapshot.json
```

- **Vad den innehåller:** varje sond med sitt domslut och värdet från varje lins, i samma JSON som
  exportknappen.
- **När den uppdateras:** i slutet av varje skanning. Kör en skanning först, filen håller alltid
  den senaste.
- **Krav:** root, eftersom filen bor i appens privata lagring. Utan root, använd åtgärden **dela /
  spara som JSON** i appen istället och läs filen som agenten lämnas.

## Ett typiskt agentflöde

1. Säkerställ att appen är installerad (**SDK_35**-APK:n från
   [Releases](https://github.com/VD171/VD-Infos/releases)).
2. Utlös en skanning, en person trycker på skanna, eller en automation startar appens
   skanningsskärm, och vänta på att den slutförs.
3. Läs `files/last_snapshot.json` med kommandot ovan.
4. Tolka den med [exportformatet](sv-EXPORT-FORMAT) som ditt schema: iterera sonderna, läs varje
   ens `verdict`, och ställ upp per-lins-`values`.
5. Agera på det strukturerade resultatet i ditt eget arbetsflöde.

Agenten avgör vad avläsningarna betyder för uppgiften i fråga, VD Infos tillhandahåller bevisen,
rent och fullständigt.

## Vad agenten får, och vad den inte får

- Rapporten bär **varje avläsning och varje domslut**, så en agent har hela bilden som appen
  byggde.
- Identitetsbärande värden (serienummer, IMEI, MAC-adresser, annons-ID:n och liknande) är
  **maskerade i den delade/exporterade rapporten**, så att en rapport som skickas runt förblir fri
  från personliga identifierare samtidigt som den behåller sina domslut och sin struktur. **Kopian
  på enheten**, `last_snapshot.json`, läsbar endast av appen eller root, behåller de verkliga
  värdena för en lokal agent som behöver dem.

## Dokumentation, skriven för att tolkas

Den här wikin är strukturerad för maskinläsning lika mycket som för människor: korta avsnitt,
stabila rubriker, explicita fältnamn, och en dedikerad [exportformat](sv-EXPORT-FORMAT)-sida som en
agent kan behandla som ett schema. Om du bygger ett verktyg ovanpå VD Infos, börja där.

## Relaterade sidor

- [Exportformat](sv-EXPORT-FORMAT), JSON-schemat, fält för fält.
- [Användarguide](sv-USER-GUIDE), installera, skanna och dela.
- [Arkitektur](sv-ARCHITECTURE), hur appen är uppbyggd.

<!-- doc-footer -->

---

> _Denna dokumentation genererades med Claude (Anthropic) och underhålls av VD171. Rättelser och förbättringar välkomnas, se [CONTRIBUTING.md](sv-CONTRIBUTING)._
