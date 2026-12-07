**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | Türkçe | [Українська](uk-SECURITY) | [Tiếng Việt](vi-SECURITY) | [中文](zh-SECURITY)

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

> **Languages:** [English](tr-SECURITY) · [العربية](tr-SECURITY) · [Čeština](tr-SECURITY) · [Deutsch](tr-SECURITY) · [Español](tr-SECURITY) · [فارسی](tr-SECURITY) · [Français](tr-SECURITY) · [हिन्दी](tr-SECURITY) · [Bahasa Indonesia](tr-SECURITY) · [Italiano](tr-SECURITY) · [日本語](tr-SECURITY) · [한국어](tr-SECURITY) · [Nederlands](tr-SECURITY) · [Polski](tr-SECURITY) · [Português](tr-SECURITY) · [Русский](tr-SECURITY) · [Svenska](tr-SECURITY) · [ไทย](tr-SECURITY) · Türkçe · [Українська](tr-SECURITY) · [Tiếng Việt](tr-SECURITY) · [中文](tr-SECURITY)

---

# Güvenlik politikası

VD Infos, hassas cihaz durumunu okuyan bir gizlilik aracıdır, bu yüzden güvenlik raporları ciddiye
alınır.

## Bir güvenlik açığını bildirme

Lütfen güvenlik sorunlarını herkese açık bir sorun olarak değil, **özel olarak** bildirin:

- **vd.priv8@pm.me** adresine e-posta gönderin.
- Sorunu, etkilenen sürümü ve nasıl yeniden üretileceğini açıklayın.
- Veri ifşasıyla ilgiliyse, sorunun sınıfını açıklayın, çalışan bir istismar eklemeniz gerekmez.

Mümkün olan en kısa sürede bir yanıt alacaksınız. Lütfen herhangi bir kamuya açıklamadan önce sorunu
düzeltmek için makul bir süre tanıyın.

## Neyin güvenlik sorunu sayıldığı

VD Infos'un vaat ettiği şeyler nedeniyle, bunlar özellikle önemlidir:

- Uygulamanın ağa ulaşmasını veya herhangi bir okumayı cihazdan göndermesini sağlayacak herhangi bir
  şey.
- Maskelemeye rağmen, kimlik taşıyan bir değeri paylaşılan veya kaydedilmiş bir **dışa aktarıma** (bir
  seri numarası, IMEI, MAC adresi, reklam kimliği ve benzeri) sızdıracak herhangi bir şey.
- Yalnızca uygulamanın kendisi veya root tarafından okunabilir olması gereken özel rapor dosyasını başka
  bir uygulamanın okumasına izin veren herhangi bir şey.

## Neyin güvenlik sorunu olmadığı

- "Yanlış" görünen ama bir metodun döndürdüğü dürüst değer olan bir okuma. VD Infos her metodun
  söylediğini bildirir, karşılaştırmayı okumak sizin yapmanız içindir. Bkz. [kullanıcı kılavuzu](tr-USER-GUIDE).
- Kullanılamaz olarak işaretlenmiş bir okuma. Bu, bir metodun o değeri cihazınızda okuyamadığı anlamına
  gelir, ki bu da karşılaştırmanın bir parçasıdır.

## Desteklenen sürümler

Yalnızca en son yayınlanan sürüm desteklenir. Lütfen bildirmeden önce en son derlemede yeniden üretin.

<!-- doc-footer -->

---

> _Bu belgeler Claude (Anthropic) ile oluşturulmuş olup VD171 tarafından yürütülmektedir. Düzeltmeler ve iyileştirmeler memnuniyetle karşılanır, bkz. [CONTRIBUTING.md](tr-CONTRIBUTING)._
