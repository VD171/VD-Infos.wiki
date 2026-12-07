**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | Deutsch | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](de-SECURITY) · [العربية](de-SECURITY) · [Čeština](de-SECURITY) · Deutsch · [Español](de-SECURITY) · [فارسی](de-SECURITY) · [Français](de-SECURITY) · [हिन्दी](de-SECURITY) · [Bahasa Indonesia](de-SECURITY) · [Italiano](de-SECURITY) · [日本語](de-SECURITY) · [한국어](de-SECURITY) · [Nederlands](de-SECURITY) · [Polski](de-SECURITY) · [Português](de-SECURITY) · [Русский](de-SECURITY) · [Svenska](de-SECURITY) · [ไทย](de-SECURITY) · [Türkçe](de-SECURITY) · [Українська](de-SECURITY) · [Tiếng Việt](de-SECURITY) · [中文](de-SECURITY)

---

# Sicherheitsrichtlinie

VD Infos ist ein Datenschutzwerkzeug, das sensiblen Gerätezustand liest, daher werden
Sicherheitsmeldungen ernst genommen.

## Eine Schwachstelle melden

Bitte melden Sie Sicherheitsprobleme **privat**, nicht in einem öffentlichen Issue:

- E-Mail **vd.priv8@pm.me**.
- Beschreiben Sie das Problem, die betroffene Version und wie man es reproduziert.
- Wenn es Datenoffenlegung betrifft, beschreiben Sie die Art des Problems, Sie müssen
  keinen funktionierenden Exploit beifügen.

Sie erhalten so bald wie möglich eine Antwort. Bitte geben Sie ein angemessenes
Zeitfenster, um das Problem zu beheben, bevor es öffentlich bekannt gemacht wird.

## Was als Sicherheitsproblem zählt

Wegen dessen, was VD Infos verspricht, sind diese besonders wichtig:

- Alles, was die App dazu bringen würde, das Netzwerk zu erreichen oder irgendeinen
  Messwert vom Gerät zu senden.
- Alles, was einen identitätstragenden Wert trotz der Maskierung in einen geteilten oder
  gespeicherten **Export** gelangen ließe (eine Seriennummer, IMEI, MAC-Adresse, Werbe-ID
  und dergleichen).
- Alles, was einer anderen App erlaubt, die private Berichtsdatei zu lesen, die nur von
  der App selbst oder root lesbar sein soll.

## Was kein Sicherheitsproblem ist

- Ein Messwert, der "falsch" aussieht, aber der ehrliche Wert ist, den eine Methode
  zurückgab. VD Infos meldet, was jede Methode sagte, das Lesen des Vergleichs ist Ihre
  Sache. Siehe das [Benutzerhandbuch](de-USER-GUIDE).
- Ein Messwert, der als nicht verfügbar markiert ist. Das bedeutet, dass eine Methode
  diesen Wert auf Ihrem Gerät nicht lesen konnte, was selbst Teil des Vergleichs ist.

## Unterstützte Versionen

Nur die zuletzt veröffentlichte Version wird unterstützt. Bitte reproduzieren Sie auf dem
neuesten Build, bevor Sie melden.

<!-- doc-footer -->

---

> _Diese Dokumentation wurde mit Claude (Anthropic) erstellt und wird von VD171 gepflegt. Korrekturen und Verbesserungen sind willkommen, siehe [CONTRIBUTING.md](de-CONTRIBUTING)._
