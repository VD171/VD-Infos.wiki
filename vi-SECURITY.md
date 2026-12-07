**Languages:** [English](SECURITY) | [العربية](ar-SECURITY) | [Čeština](cs-SECURITY) | [Deutsch](de-SECURITY) | [Español](es-SECURITY) | [فارسی](fa-SECURITY) | [Français](fr-SECURITY) | [हिन्दी](hi-SECURITY) | [Bahasa Indonesia](id-SECURITY) | [Italiano](it-SECURITY) | [日本語](ja-SECURITY) | [한국어](ko-SECURITY) | [Nederlands](nl-SECURITY) | [Polski](pl-SECURITY) | [Português](pt-SECURITY) | [Русский](ru-SECURITY) | [Svenska](sv-SECURITY) | [ไทย](th-SECURITY) | [Türkçe](tr-SECURITY) | [Українська](uk-SECURITY) | Tiếng Việt | [中文](zh-SECURITY)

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

> **Languages:** [English](vi-SECURITY) · [العربية](vi-SECURITY) · [Čeština](vi-SECURITY) · [Deutsch](vi-SECURITY) · [Español](vi-SECURITY) · [فارسی](vi-SECURITY) · [Français](vi-SECURITY) · [हिन्दी](vi-SECURITY) · [Bahasa Indonesia](vi-SECURITY) · [Italiano](vi-SECURITY) · [日本語](vi-SECURITY) · [한국어](vi-SECURITY) · [Nederlands](vi-SECURITY) · [Polski](vi-SECURITY) · [Português](vi-SECURITY) · [Русский](vi-SECURITY) · [Svenska](vi-SECURITY) · [ไทย](vi-SECURITY) · [Türkçe](vi-SECURITY) · [Українська](vi-SECURITY) · Tiếng Việt · [中文](vi-SECURITY)

---

# Chính sách bảo mật

VD Infos là một công cụ về quyền riêng tư đọc trạng thái nhạy cảm của thiết bị, nên các báo cáo bảo
mật được xem xét nghiêm túc.

## Báo cáo một lỗ hổng

Vui lòng báo cáo các vấn đề bảo mật một cách **riêng tư**, không phải trong một issue công khai:

- Email **vd.priv8@pm.me**.
- Mô tả vấn đề, phiên bản bị ảnh hưởng, và cách tái hiện nó.
- Nếu nó liên quan tới việc lộ dữ liệu, hãy mô tả lớp vấn đề, bạn không cần đính kèm một exploit hoạt
  động được.

Bạn sẽ nhận được phản hồi sớm nhất có thể. Vui lòng cho một khoảng thời gian hợp lý để khắc phục vấn
đề trước bất kỳ công bố công khai nào.

## Điều gì được tính là một vấn đề bảo mật

Vì những gì VD Infos hứa hẹn, những điều này đặc biệt quan trọng:

- Bất cứ điều gì khiến ứng dụng tiếp cận mạng, hoặc gửi bất kỳ lần đọc nào ra khỏi thiết bị.
- Bất cứ điều gì làm rò rỉ một giá trị mang danh tính vào một **bản xuất** được chia sẻ hoặc lưu (một
  số serial, IMEI, địa chỉ MAC, ID quảng cáo và tương tự) bất chấp việc che.
- Bất cứ điều gì cho phép một ứng dụng khác đọc tệp báo cáo riêng vốn chỉ được định là đọc được bởi
  chính ứng dụng hoặc root.

## Điều gì không phải là một vấn đề bảo mật

- Một lần đọc trông có vẻ "sai" nhưng là giá trị trung thực mà một phương thức trả về. VD Infos báo
  cáo những gì mỗi phương thức nói, việc đọc phép so sánh là của bạn. Xem
  [hướng dẫn sử dụng](vi-USER-GUIDE).
- Một lần đọc được đánh dấu là không khả dụng. Điều đó nghĩa là một phương thức không thể đọc giá trị
  đó trên thiết bị của bạn, mà tự nó là một phần của phép so sánh.

## Các phiên bản được hỗ trợ

Chỉ phiên bản phát hành mới nhất được hỗ trợ. Vui lòng tái hiện trên bản dựng mới nhất trước khi báo
cáo.

<!-- doc-footer -->

---

> _Tài liệu này được tạo bằng Claude (Anthropic) và được duy trì bởi VD171. Chúng tôi hoan nghênh các chỉnh sửa và cải tiến, xem [CONTRIBUTING.md](vi-CONTRIBUTING)._
