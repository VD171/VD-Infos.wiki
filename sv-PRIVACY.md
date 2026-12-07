**Languages:** [English](PRIVACY) | [العربية](ar-PRIVACY) | [Čeština](cs-PRIVACY) | [Deutsch](de-PRIVACY) | [Español](es-PRIVACY) | [فارسی](fa-PRIVACY) | [Français](fr-PRIVACY) | [हिन्दी](hi-PRIVACY) | [Bahasa Indonesia](id-PRIVACY) | [Italiano](it-PRIVACY) | [日本語](ja-PRIVACY) | [한국어](ko-PRIVACY) | [Nederlands](nl-PRIVACY) | [Polski](pl-PRIVACY) | [Português](pt-PRIVACY) | [Русский](ru-PRIVACY) | Svenska | [ไทย](th-PRIVACY) | [Türkçe](tr-PRIVACY) | [Українська](uk-PRIVACY) | [Tiếng Việt](vi-PRIVACY) | [中文](zh-PRIVACY)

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

> **Languages:** [English](sv-PRIVACY) · [العربية](sv-PRIVACY) · [Čeština](sv-PRIVACY) · [Deutsch](sv-PRIVACY) · [Español](sv-PRIVACY) · [فارسی](sv-PRIVACY) · [Français](sv-PRIVACY) · [हिन्दी](sv-PRIVACY) · [Bahasa Indonesia](sv-PRIVACY) · [Italiano](sv-PRIVACY) · [日本語](sv-PRIVACY) · [한국어](sv-PRIVACY) · [Nederlands](sv-PRIVACY) · [Polski](sv-PRIVACY) · [Português](sv-PRIVACY) · [Русский](sv-PRIVACY) · Svenska · [ไทย](sv-PRIVACY) · [Türkçe](sv-PRIVACY) · [Українська](sv-PRIVACY) · [Tiếng Việt](sv-PRIVACY) · [中文](sv-PRIVACY)

---

# Integritet

Integritet är inte en funktion i VD Infos. Det är hela poängen. Den här sidan anger exakt vad appen
gör och inte gör med dina data, i enkla termer som du kan verifiera.

## Löftet

- **Allt körs på enheten.** Ingen avläsning skickas, laddas upp eller överförs till någon server.
  Appen fungerar fullt ut med internet blockerat.
- **Inget konto, ingen inloggning, inget bakgrundsarbete.** Appen läser endast medan den är öppen,
  håller ingenting igång i bakgrunden, och stänger sig själv när den lämnas inaktiv.
- **Ingenting ändras på ditt system.** VD Infos bara läser och jämför, den skriver aldrig till din
  enhets tillstånd.

## Rapporten stannar hos dig

En rapport lämnar enheten **endast när du uttryckligen delar eller sparar den**. Fram till dess finns
den på två platser, båda på enheten:

- **På skärmen**, medan appen är öppen.
- I appens **privata lagring** (`files/last_snapshot.json`), som endast appen själv eller root kan
  läsa. Nästa skanning skriver över den, och den lämnar aldrig enheten. Den finns så att verktyg och
  AI-agenter kan läsa det fullständiga resultatet, se [guiden för AI-agenter](sv-AI-AGENTS).

## Exporter är maskerade

När du delar eller sparar en rapport är identitetsbärande värden, serienummer, IMEI, MAC-adresser,
annons-ID:n och liknande, **maskerade** innan rapporten skrivs, så att en rapport som du klistrar in
i en offentlig tråd inte läcker dina egna identifierare. Domsluten och strukturen bevaras, endast de
känsliga värdena redigeras bort. Den privata kopian på enheten behåller de verkliga värdena för din
egen användning.

## Behörigheter

Appen startar utan att någon behörighet krävs. Vissa avläsningar blir tillgängliga endast om du
beviljar den matchande behörigheten (till exempel användningsåtkomst), och att bevilja den är helt
ditt val, där en avläsning är otillgänglig säger appen helt enkelt det.

## Verifiera det själv

Du behöver inte ta något av detta på tro:

- Källan är offentlig: <https://github.com/VD171/VD-Infos>.
- Manifestet finns i källan, bekräfta vilka behörigheter den deklarerar.
- Blockera appens nätverksåtkomst med en brandvägg, eller stäng av internet, och den fortsätter
  fungera likadant.

Se [användarguiden](sv-USER-GUIDE) för hur man läser en rapport och vad exporten innehåller.

<!-- doc-footer -->

---

> _Denna dokumentation genererades med Claude (Anthropic) och underhålls av VD171. Rättelser och förbättringar välkomnas, se [CONTRIBUTING.md](sv-CONTRIBUTING)._
