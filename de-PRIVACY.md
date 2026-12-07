**Languages:** [English](PRIVACY) | [العربية](ar-PRIVACY) | [Čeština](cs-PRIVACY) | Deutsch | [Español](es-PRIVACY) | [فارسی](fa-PRIVACY) | [Français](fr-PRIVACY) | [हिन्दी](hi-PRIVACY) | [Bahasa Indonesia](id-PRIVACY) | [Italiano](it-PRIVACY) | [日本語](ja-PRIVACY) | [한국어](ko-PRIVACY) | [Nederlands](nl-PRIVACY) | [Polski](pl-PRIVACY) | [Português](pt-PRIVACY) | [Русский](ru-PRIVACY) | [Svenska](sv-PRIVACY) | [ไทย](th-PRIVACY) | [Türkçe](tr-PRIVACY) | [Українська](uk-PRIVACY) | [Tiếng Việt](vi-PRIVACY) | [中文](zh-PRIVACY)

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

> **Languages:** [English](de-PRIVACY) · [العربية](de-PRIVACY) · [Čeština](de-PRIVACY) · Deutsch · [Español](de-PRIVACY) · [فارسی](de-PRIVACY) · [Français](de-PRIVACY) · [हिन्दी](de-PRIVACY) · [Bahasa Indonesia](de-PRIVACY) · [Italiano](de-PRIVACY) · [日本語](de-PRIVACY) · [한국어](de-PRIVACY) · [Nederlands](de-PRIVACY) · [Polski](de-PRIVACY) · [Português](de-PRIVACY) · [Русский](de-PRIVACY) · [Svenska](de-PRIVACY) · [ไทย](de-PRIVACY) · [Türkçe](de-PRIVACY) · [Українська](de-PRIVACY) · [Tiếng Việt](de-PRIVACY) · [中文](de-PRIVACY)

---

# Datenschutz

Datenschutz ist kein Feature von VD Infos. Er ist der ganze Sinn. Diese Seite erklärt
genau, was die App mit Ihren Daten tut und was nicht, in klaren Worten, die Sie
überprüfen können.

## Das Versprechen

- **Alles läuft auf dem Gerät.** Kein Messwert wird an irgendeinen Server gesendet,
  hochgeladen oder übertragen. Die App funktioniert vollständig bei blockiertem Internet.
- **Kein Konto, keine Anmeldung, keine Hintergrundarbeit.** Die App liest nur, während
  sie geöffnet ist, lässt nichts im Hintergrund laufen und schließt sich selbst, wenn sie
  im Leerlauf bleibt.
- **Nichts ändert sich an Ihrem System.** VD Infos liest und vergleicht nur, es schreibt
  niemals in den Zustand Ihres Geräts.

## Der Bericht bleibt bei Ihnen

Ein Bericht verlässt das Gerät **nur, wenn Sie ihn ausdrücklich teilen oder speichern**.
Bis dahin existiert er an zwei Stellen, beide auf dem Gerät:

- **Auf dem Bildschirm**, während die App geöffnet ist.
- Im **privaten Speicher** der App (`files/last_snapshot.json`), den nur die App selbst
  oder root lesen kann. Der nächste Scan überschreibt ihn, und er verlässt niemals das
  Gerät. Er existiert, damit Werkzeuge und KI-Agenten das vollständige Ergebnis lesen
  können, siehe den [KI-Agenten-Leitfaden](de-AI-AGENTS).

## Exporte sind maskiert

Wenn Sie einen Bericht teilen oder speichern, werden identitätstragende Werte,
Seriennummern, IMEI, MAC-Adressen, Werbe-IDs und dergleichen, **maskiert**, bevor der
Bericht geschrieben wird, damit ein Bericht, den Sie in einen öffentlichen Thread
einfügen, nicht Ihre eigenen Kennungen preisgibt. Die Urteile und die Struktur bleiben
erhalten, nur die sensiblen Werte werden geschwärzt. Die private Kopie auf dem Gerät
behält die echten Werte zu Ihrer eigenen Verwendung.

## Berechtigungen

Die App startet, ohne dass eine Berechtigung erforderlich ist. Einige Messwerte werden
erst verfügbar, wenn Sie die passende Berechtigung erteilen (zum Beispiel
Nutzungszugriff), und sie zu erteilen ist völlig Ihre Wahl, wo ein Messwert nicht
verfügbar ist, sagt die App das einfach.

## Überprüfen Sie es selbst

Sie müssen nichts davon auf Treu und Glauben hinnehmen:

- Der Quellcode ist öffentlich: <https://github.com/VD171/VD-Infos>.
- Das Manifest liegt im Quellcode, bestätigen Sie, welche Berechtigungen es deklariert.
- Blockieren Sie den Netzwerkzugriff der App mit einer Firewall oder schalten Sie das
  Internet aus, und sie funktioniert genauso weiter.

Siehe das [Benutzerhandbuch](de-USER-GUIDE) dafür, wie man einen Bericht liest und was
der Export enthält.

<!-- doc-footer -->

---

> _Diese Dokumentation wurde mit Claude (Anthropic) erstellt und wird von VD171 gepflegt. Korrekturen und Verbesserungen sind willkommen, siehe [CONTRIBUTING.md](de-CONTRIBUTING)._
