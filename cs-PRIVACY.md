**Languages:** [English](PRIVACY) | [العربية](ar-PRIVACY) | Čeština | [Deutsch](de-PRIVACY) | [Español](es-PRIVACY) | [فارسی](fa-PRIVACY) | [Français](fr-PRIVACY) | [हिन्दी](hi-PRIVACY) | [Bahasa Indonesia](id-PRIVACY) | [Italiano](it-PRIVACY) | [日本語](ja-PRIVACY) | [한국어](ko-PRIVACY) | [Nederlands](nl-PRIVACY) | [Polski](pl-PRIVACY) | [Português](pt-PRIVACY) | [Русский](ru-PRIVACY) | [Svenska](sv-PRIVACY) | [ไทย](th-PRIVACY) | [Türkçe](tr-PRIVACY) | [Українська](uk-PRIVACY) | [Tiếng Việt](vi-PRIVACY) | [中文](zh-PRIVACY)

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

> **Languages:** [English](cs-PRIVACY) · [العربية](cs-PRIVACY) · Čeština · [Deutsch](cs-PRIVACY) · [Español](cs-PRIVACY) · [فارسی](cs-PRIVACY) · [Français](cs-PRIVACY) · [हिन्दी](cs-PRIVACY) · [Bahasa Indonesia](cs-PRIVACY) · [Italiano](cs-PRIVACY) · [日本語](cs-PRIVACY) · [한국어](cs-PRIVACY) · [Nederlands](cs-PRIVACY) · [Polski](cs-PRIVACY) · [Português](cs-PRIVACY) · [Русский](cs-PRIVACY) · [Svenska](cs-PRIVACY) · [ไทย](cs-PRIVACY) · [Türkçe](cs-PRIVACY) · [Українська](cs-PRIVACY) · [Tiếng Việt](cs-PRIVACY) · [中文](cs-PRIVACY)

---

# Soukromí

Soukromí není funkce VD Infos. Je to celý smysl. Tato stránka přesně uvádí, co aplikace s
vašimi daty dělá a co ne, v jasných pojmech, které si můžete ověřit.

## Slib

- **Vše běží na zařízení.** Žádný naměřený údaj se neodesílá, nenahrává ani nepřenáší na
  žádný server. Aplikace funguje plně se zablokovaným internetem.
- **Žádný účet, žádné přihlášení, žádná práce na pozadí.** Aplikace čte jen, když je
  otevřená, nenechává nic běžet na pozadí a sama se zavře, když je ponechána nečinná.
- **Nic se nemění na vašem systému.** VD Infos pouze čte a porovnává, nikdy nezapisuje do
  stavu vašeho zařízení.

## Zpráva zůstává u vás

Zpráva opustí zařízení **jen tehdy, když ji výslovně sdílíte nebo uložíte**. Do té doby
existuje na dvou místech, obou na zařízení:

- **Na obrazovce**, zatímco je aplikace otevřená.
- V **soukromém úložišti** aplikace (`files/last_snapshot.json`), které může číst jen
  aplikace sama nebo root. Následující sken ho přepíše a nikdy neopustí zařízení. Existuje
  proto, aby nástroje a AI agenti mohli číst úplný výsledek, viz
  [průvodce AI agenty](cs-AI-AGENTS).

## Exporty jsou maskované

Když zprávu sdílíte nebo uložíte, hodnoty nesoucí identitu, sériová čísla, IMEI, MAC
adresy, reklamní ID a podobně, jsou **maskované** před tím, než je zpráva zapsána, aby
zpráva, kterou vložíte do veřejného vlákna, neunikla vaše vlastní identifikátory. Verdikty
a struktura jsou zachovány, začerní se jen citlivé hodnoty. Soukromá kopie na zařízení
uchovává skutečné hodnoty pro vaše vlastní použití.

## Oprávnění

Aplikace se spouští bez jakéhokoli potřebného oprávnění. Některé naměřené údaje se stanou
dostupnými, až když udělíte odpovídající oprávnění (například přístup k využití), a udělit
ho je zcela vaše volba, kde je naměřený údaj nedostupný, aplikace to prostě řekne.

## Ověřte si to sami

Nemusíte nic z toho brát na víru:

- Zdrojový kód je veřejný: <https://github.com/VD171/VD-Infos>.
- Manifest je ve zdrojovém kódu, potvrďte, která oprávnění deklaruje.
- Zablokujte aplikaci přístup k síti firewallem nebo vypněte internet, a funguje dál
  stejně.

Viz [uživatelská příručka](cs-USER-GUIDE) pro to, jak číst zprávu a co export obsahuje.

<!-- doc-footer -->

---

> _Tato dokumentace byla vytvořena pomocí Claude (Anthropic) a spravuje ji VD171. Opravy a vylepšení jsou vítány, viz [CONTRIBUTING.md](cs-CONTRIBUTING)._
