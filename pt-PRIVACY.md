**Languages:** [English](PRIVACY) | [العربية](ar-PRIVACY) | [Čeština](cs-PRIVACY) | [Deutsch](de-PRIVACY) | [Español](es-PRIVACY) | [فارسی](fa-PRIVACY) | [Français](fr-PRIVACY) | [हिन्दी](hi-PRIVACY) | [Bahasa Indonesia](id-PRIVACY) | [Italiano](it-PRIVACY) | [日本語](ja-PRIVACY) | [한국어](ko-PRIVACY) | [Nederlands](nl-PRIVACY) | [Polski](pl-PRIVACY) | Português | [Русский](ru-PRIVACY) | [Svenska](sv-PRIVACY) | [ไทย](th-PRIVACY) | [Türkçe](tr-PRIVACY) | [Українська](uk-PRIVACY) | [Tiếng Việt](vi-PRIVACY) | [中文](zh-PRIVACY)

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

> **Languages:** [English](pt-PRIVACY) · [العربية](pt-PRIVACY) · [Čeština](pt-PRIVACY) · [Deutsch](pt-PRIVACY) · [Español](pt-PRIVACY) · [فارسی](pt-PRIVACY) · [Français](pt-PRIVACY) · [हिन्दी](pt-PRIVACY) · [Bahasa Indonesia](pt-PRIVACY) · [Italiano](pt-PRIVACY) · [日本語](pt-PRIVACY) · [한국어](pt-PRIVACY) · [Nederlands](pt-PRIVACY) · [Polski](pt-PRIVACY) · Português · [Русский](pt-PRIVACY) · [Svenska](pt-PRIVACY) · [ไทย](pt-PRIVACY) · [Türkçe](pt-PRIVACY) · [Українська](pt-PRIVACY) · [Tiếng Việt](pt-PRIVACY) · [中文](pt-PRIVACY)

---

# Privacidade

Privacidade não é um recurso do VD Infos. É o ponto inteiro. Esta página declara exatamente
o que o app faz e o que não faz com seus dados, em termos simples que você pode verificar.

## A promessa

- **Tudo roda no dispositivo.** Nenhuma leitura é enviada, carregada ou transmitida a nenhum
  servidor. O app funciona totalmente com a internet bloqueada.
- **Sem conta, sem login, sem trabalho em segundo plano.** O app lê apenas enquanto está aberto,
  não mantém nada rodando em segundo plano e se fecha quando deixado ocioso.
- **Nada muda no seu sistema.** O VD Infos apenas lê e compara, ele nunca escreve
  no estado do seu dispositivo.

## O relatório fica com você

Um relatório sai do dispositivo **apenas quando você compartilha ou salva explicitamente**. Até lá, ele
existe em dois lugares, ambos no dispositivo:

- **Na tela**, enquanto o app está aberto.
- No **armazenamento privado** do app (`files/last_snapshot.json`), que só o próprio app
  ou o root pode ler. A próxima varredura o sobrescreve, e ele nunca sai do dispositivo.
  Ele existe para que ferramentas e agentes de IA possam ler o resultado completo, veja o
  [guia para agentes de IA](pt-AI-AGENTS).

## As exportações são mascaradas

Quando você compartilha ou salva um relatório, os valores que carregam identidade, números de série, IMEI, endereços
MAC, IDs de publicidade e afins, são **mascarados** antes de o relatório ser escrito,
para que um relatório que você cole em uma thread pública não vaze seus próprios identificadores. Os
vereditos e a estrutura são preservados, apenas os valores sensíveis são redigidos. A
cópia privada no dispositivo mantém os valores reais para seu próprio uso.

## Permissões

O app começa sem nenhuma permissão exigida. Algumas leituras só ficam disponíveis se você
conceder a permissão correspondente (por exemplo, acesso de uso), e concedê-la é totalmente
sua escolha, onde uma leitura está indisponível, o app simplesmente diz isso.

## Verifique você mesmo

Você não precisa aceitar nada disto por confiança:

- O código-fonte é público: <https://github.com/VD171/VD-Infos>.
- O manifesto está no código-fonte, confirme quais permissões ele declara.
- Bloqueie o acesso à rede do app com um firewall, ou desligue a internet, e ele continua
  funcionando igual.

Veja o [guia do usuário](pt-USER-GUIDE) para saber como ler um relatório e o que a exportação
contém.

<!-- doc-footer -->

---

> _Esta documentação foi gerada com o Claude (Anthropic) e é mantida por VD171. Correções e melhorias são bem-vindas, veja [CONTRIBUTING.md](pt-CONTRIBUTING)._
