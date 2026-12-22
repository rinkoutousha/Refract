# Refract

**EDIT MORE. WORRY LESS.**
改変でいちばん分かりにくいところは、Refractが引き受けます。

Refract（リフラクト）は、VRChat アバター改変の面倒な調整（ランクや上限、重さ、同期パラメータなど）をまとめて引き受ける Unity ツールです。PC 版にも Quest（Android / iOS）版にも使えます。

> いまはオープンベータ（開発中の公開テスト）の準備中です。不具合が残っているので、使う前にプロジェクトのバックアップを取ってください。

このリポジトリは配布と案内のためのもので、ソースコードは置いていません。

## ダウンロード
- BOOTH：https://rinkoutousha.booth.pm/ （商品ページは公開準備中です）
  0円版と、要望フォーラムに参加できる有料版を用意します。機能は同じです。
- VCC / ALCOM（VPM）：ベータの間に準備します。用意できたら Discord でお知らせします。

## 対応環境
- Unity 2022.3
- VRChat SDK - Avatars 3.8.1 以降
- NDMF 1.15.0 以降（Modular Avatar に含まれています）
- Quest / Android 向けには Android Build Support、iOS 向けには iOS Build Support を Unity Hub で追加してください

## 使い方
[説明書](docs/manual.md)をご覧ください。

## 見つかっている不具合
[既知の不具合一覧](docs/known-issues.md)にまとめています。報告の前にのぞいてみてください。

## 公式版かどうか確かめる
変換ログの「integrity:」の値を、[公式版の指紋](docs/fingerprints.md)と照らしてください。

## 不具合の報告・お知らせ
公式 Discord（https://discord.gg/g76tys6CuT）
- 不具合は「不具合報告」チャンネルへ。どなたからでも受け付けています
- 新しい版は「お知らせ」チャンネルでお知らせします
- BOOTH のメッセージは、購入や配布のお問い合わせ用です

## ライセンス
MIT License に Commons Clause（Refract の販売を禁止する条件）を加えたライセンスです。Refract で変換・改変したアバターや衣装は販売できます。くわしくは [LICENSE](LICENSE) をご覧ください。

Refract は無保証です。Refract は個人が作った非公式のツールで、VRChat Inc. とは関係ありません。

## 作者
ほたる

---

### English
Refract is a Unity tool that takes care of the tedious parts of VRChat avatar editing (performance ranks, limits, download size, synced parameters) for both PC and Quest (Android / iOS). The open beta is being prepared.

- Download: BOOTH (https://rinkoutousha.booth.pm/, product page coming soon)
- Manual (Japanese): [docs/manual.md](docs/manual.md)
- Bug reports: official Discord (https://discord.gg/g76tys6CuT)
- License: MIT License + Commons Clause. Selling Refract itself is not allowed; avatars and outfits converted with it may be sold. See [LICENSE](LICENSE).
- Refract is an unofficial tool made by an individual and is not affiliated with VRChat Inc.
