**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | Deutsch | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

---

# Sicherheitsrichtlinie

VD Infos ist ein Datenschutzwerkzeug, das sensiblen Gerätezustand liest, daher werden
Sicherheitsmeldungen ernst genommen.

## Eine Schwachstelle melden

Bitte melden Sie Sicherheitsprobleme **privat**, nicht in einem öffentlichen Issue:

- E-Mail **vd.priv8@pm.me**.
- Beschreiben Sie das Problem, die betroffene Version und wie man es reproduziert.
- Wenn es Datenoffenlegung betrifft, beschreiben Sie die Art des Problems; Sie müssen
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
  zurückgab. VD Infos meldet, was jede Methode sagte; das Lesen des Vergleichs ist Ihre
  Sache. Siehe das [Benutzerhandbuch](de-USER-GUIDE).
- Ein Messwert, der als nicht verfügbar markiert ist. Das bedeutet, dass eine Methode
  diesen Wert auf Ihrem Gerät nicht lesen konnte, was selbst Teil des Vergleichs ist.

## Unterstützte Versionen

Nur die zuletzt veröffentlichte Version wird unterstützt. Bitte reproduzieren Sie auf dem
neuesten Build, bevor Sie melden.

<!-- doc-footer -->

---

> _Diese Dokumentation wurde mit Claude (Anthropic) erstellt und wird von VD171 gepflegt. Korrekturen und Verbesserungen sind willkommen; siehe [CONTRIBUTING.md](de-CONTRIBUTING)._
