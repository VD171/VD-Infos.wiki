**Languages:** [English](CONTRIBUTING) | [العربية](ar-CONTRIBUTING) | [Čeština](cs-CONTRIBUTING) | [Deutsch](de-CONTRIBUTING) | [Español](es-CONTRIBUTING) | [فارسی](fa-CONTRIBUTING) | [Français](fr-CONTRIBUTING) | [हिन्दी](hi-CONTRIBUTING) | [Bahasa Indonesia](id-CONTRIBUTING) | [Italiano](it-CONTRIBUTING) | 日本語 | [한국어](ko-CONTRIBUTING) | [Nederlands](nl-CONTRIBUTING) | [Polski](pl-CONTRIBUTING) | [Português](pt-CONTRIBUTING) | [Русский](ru-CONTRIBUTING) | [Svenska](sv-CONTRIBUTING) | [ไทย](th-CONTRIBUTING) | [Türkçe](tr-CONTRIBUTING) | [Українська](uk-CONTRIBUTING) | [Tiếng Việt](vi-CONTRIBUTING) | [中文](zh-CONTRIBUTING)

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

> **Languages:** [English](ja-CONTRIBUTING) · [العربية](ja-CONTRIBUTING) · [Čeština](ja-CONTRIBUTING) · [Deutsch](ja-CONTRIBUTING) · [Español](ja-CONTRIBUTING) · [فارسی](ja-CONTRIBUTING) · [Français](ja-CONTRIBUTING) · [हिन्दी](ja-CONTRIBUTING) · [Bahasa Indonesia](ja-CONTRIBUTING) · [Italiano](ja-CONTRIBUTING) · 日本語 · [한국어](ja-CONTRIBUTING) · [Nederlands](ja-CONTRIBUTING) · [Polski](ja-CONTRIBUTING) · [Português](ja-CONTRIBUTING) · [Русский](ja-CONTRIBUTING) · [Svenska](ja-CONTRIBUTING) · [ไทย](ja-CONTRIBUTING) · [Türkçe](ja-CONTRIBUTING) · [Українська](ja-CONTRIBUTING) · [Tiếng Việt](ja-CONTRIBUTING) · [中文](ja-CONTRIBUTING)

---

# コントリビューション

VD Infos に関心を持っていただきありがとうございます。コントリビューションは歓迎します。検出
リスト、翻訳、バグ報告、ドキュメント、コード。ほとんどのコントリビューションに Kotlin は不要です。

## 最も簡単なコントリビューション: リスト

アプリが探すもののほとんどは、コードではなく
`VDInfos/app/src/main/assets/data/` 配下の **プレーンテキストリスト** として存在します。対象の
追加や削除は、1 行を編集してプルリクエストを開くことです。

- `*_apps.txt`, 1 行につき 1 つのパッケージ名。
- `props.txt`, システムプロパティのカタログ、`CATEGORY<tab>key`。
- `spoof_keys.txt`, 設定のマトリクス、`key:TYPE`。
- `known_certs.txt`, 署名証明書のカタログ、`SHA-256<tab>owner` (実際の APK から
  `apksigner verify --print-certs` で取得したフルハッシュ)。
- その他の `.txt` ファイル, 1 行につき 1 エントリ (カーネルモジュール名の断片、ファイル名
  など)。

`#` でコメントが始まり、空行は無視されます。一部のファイルは 1 行につきスペースまたはタブ区切り
のフィールドをいくつか、あるいは任意のマーカーを詰めています。ファイルに既にある行の形を保って
ください。

## 基本ルール

- **VD Infos は真実を読み取り、決して偽装しません。** 各メソッドが返したものを、そのまま正確に
  報告します。見栄えを良くするために読み取りを和らげたり、値を読み取るのではなく変更するような
  ものを追加したりしないでください。
- **プライバシーは絶対です。** すべてがデバイス上で動作します。ネットワーク呼び出しや、読み取り
  をデバイス外へ送信するものを決して追加しないでください。
- **エクスポートはマスクされたままにします。** ID を含む値は共有されるレポートではマスクされ
  ます。その状態を保ってください。

## 翻訳

翻訳は価値あるコントリビューションです。readme は言語ごと (`README.<lang>.md`)、アプリの文字列は
言語ごと、そしてこのドキュメントは `docs/<lang>/` 配下に翻訳されます。1 つの言語の中で用語を
一貫させ、既存のトーンに合わせ、確信が持てない技術用語を決して機械翻訳しないでください。

## バグの報告

デバイスのモデル、Android のバージョン、そして読み取りに関するものであれば共有された
**エクスポート** (その ID を含む値はマスクされます) を添えて issue を開いてください。エクスポート
はまさにこのために作られています。

## コード

- release をビルドし、決して debug をビルドしないでください。実機でテストしてください。
  [ビルド](ja-BUILDING) を参照してください。
- コードにコメントを入れないでください。名前が意図を説明します。唯一のヘッダーは各ソース
  ファイルの先頭にあるライセンスバナーです。
- 既存のスタイルに合わせ、変更を集中させてください。

## ライセンス

コントリビューションすることで、あなたのコントリビューションがプロジェクトの
**GNU AGPL-3.0-or-later** の下でライセンスされることに同意するものとします。

<!-- doc-footer -->

---

> _このドキュメントは Claude (Anthropic) で生成され、VD171 によって保守されています。修正や改善を歓迎します。[CONTRIBUTING.md](ja-CONTRIBUTING) を参照してください。_
