**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | Čeština | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

---

# Bezpečnostní zásady

VD Infos je nástroj na soukromí, který čte citlivý stav zařízení, takže bezpečnostní
hlášení jsou brána vážně.

## Nahlášení zranitelnosti

Nahlaste prosím bezpečnostní problémy **soukromě**, ne ve veřejném issue:

- E-mail **vd.priv8@pm.me**.
- Popište problém, dotčenou verzi a jak ho reprodukovat.
- Pokud se týká vystavení dat, popište třídu problému; nemusíte přikládat funkční exploit.

Dostanete odpověď co nejdříve. Dejte prosím rozumné okno na opravu problému před jakýmkoli
veřejným zveřejněním.

## Co se počítá jako bezpečnostní problém

Kvůli tomu, co VD Infos slibuje, jsou tyto obzvláště důležité:

- Cokoli, co by přimělo aplikaci dosáhnout na síť nebo odeslat jakýkoli naměřený údaj ze
  zařízení.
- Cokoli, co by i přes maskování nechalo uniknout hodnotu nesoucí identitu do sdíleného
  nebo uloženého **exportu** (sériové číslo, IMEI, MAC adresu, reklamní ID a podobně).
- Cokoli, co umožní jiné aplikaci číst soukromý soubor zprávy, který má být čitelný jen
  aplikací samotnou nebo rootem.

## Co není bezpečnostní problém

- Naměřený údaj, který vypadá "špatně", ale je to poctivá hodnota, kterou metoda vrátila.
  VD Infos hlásí, co každá metoda řekla; čtení porovnání je na vás. Viz
  [uživatelská příručka](cs-USER-GUIDE).
- Naměřený údaj označený jako nedostupný. To znamená, že metoda nedokázala přečíst tu
  hodnotu na vašem zařízení, což je samo o sobě součástí porovnání.

## Podporované verze

Podporována je pouze poslední vydaná verze. Reprodukujte prosím na nejnovějším buildu před
nahlášením.

<!-- doc-footer -->

---

> _Tato dokumentace byla vytvořena pomocí Claude (Anthropic) a spravuje ji VD171. Opravy a vylepšení jsou vítány; viz [CONTRIBUTING.md](cs-CONTRIBUTING)._
