# Refract

**EDIT MORE. WORRY LESS.**
改変でいちばん分かりにくいところは、Refractが引き受けます。

Refract（リフラクト）は、VRChat アバター改変の面倒な調整（ランクや上限、重さ、同期パラメータなど）をまとめて引き受ける Unity ツールです。PC 版にも Quest（Android / iOS）版にも使えます。

> いまはオープンベータ（開発中の公開テスト）です。不具合が残っていることがあるので、使う前にプロジェクトのバックアップを取ってください。

このリポジトリは配布と案内のためのもので、ソースコードは置いていません。

## ダウンロード
- BOOTH：[Refract の商品ページ](https://rinkoutousha.booth.pm/items/9493753)
  無料版と、要望フォーラムに参加できる支援版があります。機能は同じです。
- VCC / ALCOM（VPM）：ベータの間に準備します。用意できたら Discord でお知らせします。

## 対応環境
- Unity 2022.3
- VRChat SDK - Avatars 3.8.1 以降（最新版がおすすめです。動作確認は 3.10.7）
- NDMF 1.15.0 以降（Modular Avatar に含まれています）
- Quest / Android 向けには Android Build Support、iOS 向けには iOS Build Support を Unity Hub で追加してください

## 使い方
1. BOOTH でダウンロードした zip を展開し、中の unitypackage を Unity のプロジェクトに入れます
2. ヒエラルキーでアバターを右クリックし、「Refract」→「アバターに追加」を選びます
3. インスペクターの「Refract を開く」を押して、画面の案内どおりに進みます

くわしい手順は、zip に入っている README をご覧ください。機能の一覧は[説明書](docs/manual.md)にあります（0.53 のころの内容なので、いまの画面と違うところがあります）。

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
Refract is a Unity tool that takes care of the tedious parts of VRChat avatar editing (performance ranks, limits, download size, synced parameters) for both PC and Quest (Android / iOS). It is now in open beta.

- Download: [BOOTH product page](https://rinkoutousha.booth.pm/items/9493753) (free edition, plus supporter editions with the same features)
- Manual (Japanese): see the README in the zip. [docs/manual.md](docs/manual.md) lists the features as of 0.53
- Bug reports: official Discord (https://discord.gg/g76tys6CuT)
- License: MIT License + Commons Clause. Selling Refract itself is not allowed; avatars and outfits converted with it may be sold. See [LICENSE](LICENSE).
- Refract is an unofficial tool made by an individual and is not affiliated with VRChat Inc.
