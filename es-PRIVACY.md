**Languages:** [English](PRIVACY) | [العربية](ar-PRIVACY) | [Čeština](cs-PRIVACY) | [Deutsch](de-PRIVACY) | Español | [فارسی](fa-PRIVACY) | [Français](fr-PRIVACY) | [हिन्दी](hi-PRIVACY) | [Bahasa Indonesia](id-PRIVACY) | [Italiano](it-PRIVACY) | [日本語](ja-PRIVACY) | [한국어](ko-PRIVACY) | [Nederlands](nl-PRIVACY) | [Polski](pl-PRIVACY) | [Português](pt-PRIVACY) | [Русский](ru-PRIVACY) | [Svenska](sv-PRIVACY) | [ไทย](th-PRIVACY) | [Türkçe](tr-PRIVACY) | [Українська](uk-PRIVACY) | [Tiếng Việt](vi-PRIVACY) | [中文](zh-PRIVACY)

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

> **Languages:** [English](es-PRIVACY) · [العربية](es-PRIVACY) · [Čeština](es-PRIVACY) · [Deutsch](es-PRIVACY) · Español · [فارسی](es-PRIVACY) · [Français](es-PRIVACY) · [हिन्दी](es-PRIVACY) · [Bahasa Indonesia](es-PRIVACY) · [Italiano](es-PRIVACY) · [日本語](es-PRIVACY) · [한국어](es-PRIVACY) · [Nederlands](es-PRIVACY) · [Polski](es-PRIVACY) · [Português](es-PRIVACY) · [Русский](es-PRIVACY) · [Svenska](es-PRIVACY) · [ไทย](es-PRIVACY) · [Türkçe](es-PRIVACY) · [Українська](es-PRIVACY) · [Tiếng Việt](es-PRIVACY) · [中文](es-PRIVACY)

---

# Privacidad

La privacidad no es una funcionalidad de VD Infos. Es el sentido entero. Esta página expresa exactamente
qué hace y qué no hace la aplicación con tus datos, en términos claros que puedes verificar.

## La promesa

- **Todo se ejecuta en el dispositivo.** Ninguna lectura se envía, sube ni transmite a ningún
  servidor. La aplicación funciona por completo con internet bloqueado.
- **Sin cuenta, sin inicio de sesión, sin trabajo en segundo plano.** La aplicación lee solo mientras está abierta,
  no deja nada ejecutándose en segundo plano, y se cierra sola cuando se deja inactiva.
- **Nada cambia en tu sistema.** VD Infos solo lee y compara, nunca escribe
  en el estado de tu dispositivo.

## El informe se queda contigo

Un informe sale del dispositivo **solo cuando lo compartes o lo guardas explícitamente**. Hasta entonces
existe en dos lugares, ambos en el dispositivo:

- **En pantalla**, mientras la aplicación está abierta.
- En el **almacenamiento privado** de la aplicación (`files/last_snapshot.json`), que solo la aplicación
  misma o root pueden leer. El siguiente escaneo lo sobrescribe, y nunca sale del dispositivo.
  Existe para que las herramientas y los agentes de IA puedan leer el resultado completo, consulta la
  [guía para agentes de IA](es-AI-AGENTS).

## Las exportaciones están enmascaradas

Cuando compartes o guardas un informe, los valores que portan identidad, números de serie, IMEI, direcciones
MAC, identificadores de publicidad y similares, están **enmascarados** antes de que el informe se escriba,
para que un informe que pegues en un hilo público no filtre tus propios identificadores. Los
veredictos y la estructura se conservan, solo los valores sensibles se redactan. La
copia privada en el dispositivo conserva los valores reales para tu propio uso.

## Permisos

La aplicación empieza sin requerir ningún permiso. Algunas lecturas quedan disponibles solo si
concedes el permiso correspondiente (por ejemplo acceso de uso), y concederlo es del todo
tu elección, donde una lectura no está disponible, la aplicación simplemente lo dice.

## Verifícalo tú mismo

No tienes que tomarte nada de esto por fe:

- La fuente es pública: <https://github.com/VD171/VD-Infos>.
- El manifiesto está en la fuente, confirma qué permisos declara.
- Bloquea el acceso a la red de la aplicación con un cortafuegos, o apaga internet, y sigue
  funcionando igual.

Consulta la [guía de usuario](es-USER-GUIDE) para saber cómo leer un informe y qué contiene la
exportación.

<!-- doc-footer -->

---

> _Esta documentación se generó con Claude (Anthropic) y la mantiene VD171. Las correcciones y mejoras son bienvenidas, consulta [CONTRIBUTING.md](es-CONTRIBUTING)._
