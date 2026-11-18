**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | Svenska | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

---

# Säkerhetspolicy

VD Infos är ett integritetsverktyg som läser känsligt enhetstillstånd, så säkerhetsrapporter tas på
allvar.

## Rapportera en sårbarhet

Rapportera säkerhetsproblem **privat**, inte i ett offentligt ärende:

- E-posta **vd.priv8@pm.me**.
- Beskriv problemet, den berörda versionen, och hur man återskapar det.
- Om det gäller dataexponering, beskriv problemklassen; du behöver inte bifoga en fungerande exploit.

Du får ett svar så snart som möjligt. Ge ett rimligt tidsfönster att åtgärda problemet innan någon
offentlig avslöjning.

## Vad som räknas som ett säkerhetsproblem

På grund av vad VD Infos lovar är dessa särskilt viktiga:

- Allt som skulle få appen att nå nätverket, eller skicka någon avläsning av enheten.
- Allt som skulle läcka ett identitetsbärande värde till en delad eller sparad **export** (ett
  serienummer, IMEI, MAC-adress, annons-ID och liknande) trots maskeringen.
- Allt som låter en annan app läsa den privata rapportfilen som är tänkt att vara läsbar endast av
  appen själv eller root.

## Vad som inte är ett säkerhetsproblem

- En avläsning som ser "fel" ut men är det ärliga värdet en metod returnerade. VD Infos rapporterar
  vad varje metod sa; att läsa jämförelsen är ditt att göra. Se [användarguiden](sv-USER-GUIDE).
- En avläsning markerad otillgänglig. Det betyder att en metod inte kunde läsa det värdet på din
  enhet, vilket i sig är en del av jämförelsen.

## Stödda versioner

Endast den senaste släppta versionen stöds. Återskapa på det senaste bygget innan du rapporterar.

<!-- doc-footer -->

---

> _Denna dokumentation genererades med Claude (Anthropic) och underhålls av VD171. Rättelser och förbättringar välkomnas; se [CONTRIBUTING.md](sv-CONTRIBUTING)._
