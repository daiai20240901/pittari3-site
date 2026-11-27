# ぴったり3組 - 数字パズル 公式サイト

開発者：Daiki Kawai
iOS / iPhone・iOS 17以降 / バージョン表記：1.0
Bundle ID：com.daiki.pittari3
お問い合わせ：dai.apps.support+pittari3@gmail.com

アプリ紹介、サポート、プライバシーポリシーの静的サイトです。HTML/CSSのみ。JavaScript、外部フレームワーク、外部フォント、解析、サイト広告、独自Cookie、問い合わせフォームは使用しません。

## 公開URL・App Store Connectへの入力

| 項目 | URL |
| --- | --- |
| サポートURL | https://daiai20240901.github.io/pittari3-site/support.html |
| マーケティングURL / 開発者Webサイト | https://daiai20240901.github.io/pittari3-site/ |
| プライバシーポリシーURL | https://daiai20240901.github.io/pittari3-site/privacy.html |
| app-ads.txt（共通ホスト直下） | https://daiai20240901.github.io/app-ads.txt |

App Store URLは未確定のためダウンロードリンクを置いていません。公開後に確定したURLを追加してください。

## ファイル

- index.html：紹介、遊び方、CLEAN/コンボ/タイム、自己ベストと記録
- support.html：基本操作、FAQ、不具合報告とメール窓口。「ながらノート」の独立したサポート構成を踏襲
- privacy.html：情報の取扱い、広告・同意、保存と削除
- assets/style.css：アプリのGameStyleに合わせたネイビー・ミント・イエロー・コーラル
- assets/AppIcon.png：正式アイコン（1024px PNG / sRGB / RGB）
- assets/play.jpg・score.jpg・records.jpg：提供済みストア用画像の縮小JPEG版。元の構成は変更なし
- .nojekyll：HTML/CSSをそのまま配信

このPublicリポジトリはサイトと公開画像だけを管理します。アプリのソース、署名、認証情報、プレイ記録、デバイス識別子、ローカル検証ログを追加しないでください。

## app-ads.txtは既存のホスト直下を再利用

既存Publicリポジトリ daiai20240901/daiai20240901.github.io で公開されている次の行を再利用します。

```text
google.com, pub-3981482543088414, DIRECT, f08c47fec0942fa0
```

指定値と既存ファイル、アプリのAdMob App ID/広告ユニットのパブリッシャー部分が一致しています。既存サイト・ルートリポジトリは変更していません。重複管理を避けるため、このプロジェクト配下に別のapp-ads.txtは置きません。プロジェクト配下への配置だけではクロール先を満たしません。

開発者Webサイトに上記マーケティングURLを設定すると、ホスト直下がクロール先になります。AdMob管理画面での登録先・認証ステータス・再クロール結果は別途確認してください。管理画面への登録操作は行っていません。

公式：[app-ads.txtの設定](https://support.google.com/admob/answer/9363762)、[クロールの確認](https://support.google.com/admob/answer/9679128)。

## ローカル確認

```sh
python3 -m http.server 8766 --bind 127.0.0.1
```

http://127.0.0.1:8766/ を開きます。公開前に3ページの内部リンク、mailto、画像、狭い幅、文字拡大、キーボード操作を確認してください。

## GitHub Pagesで公開・更新

Settings → Pages → Build and deploymentで「Deploy from a branch」、main、/(root)を選択して保存。HTTPSを有効にします。以後はmainへcommit/pushすると再公開されます。

```sh
git add index.html support.html privacy.html assets README.md .nojekyll .gitignore
git commit -m "docs: update support website"
git push origin main
```

URLを変更する場合はcanonical/OG URLとApp Store Connectの入力も揃えてください。既存のながらノート・筋トレログ＋・ホスト直下app-ads.txtはこのリポジトリの更新対象ではありません。

## プライバシー内容の確認根拠と公開前の手動確認

2026-11-27にアプリ実装・依存パッケージ・同梱Privacy ManifestとGoogle公式資料を確認。

- Google Mobile Ads 13.13.0 / UMP 3.1.0。SDK設定は広告パーソナライズ無効、npa=1、Publisher first-party ID無効、権限由来の自動概略位置収集無効。
- ATT要求・アプリ自身のIDFA直接取得処理なし。これは他の識別子・情報送信がないという意味ではありません。
- UMPは毎起動同意情報更新、canRequestAdsを確認、必要なフォーム・ホームのプライバシー設定に対応。
- Apple StoreKitによる検証済みアプリ配布情報（Bundle ID/配布環境）の参照は広告ID切替用。課金機能はありません。
- プレイ記録はApplication Support内JSONと旧UserDefaults、設定はUserDefaults。独自サーバー・独自同期・ユーザー登録・Firebase/独立Analytics SDKなし。広告SDK自体の測定・分析は別。
- GMA Manifestには端末識別子（tracking用途を含む）、概略位置、広告・操作情報、クラッシュ・性能・診断情報の宣言があります。UMPは概略位置・性能・操作情報をアプリ機能目的で宣言。
- Googleの[データ開示資料](https://developers.google.com/admob/ios/privacy/data-disclosure)、[IDFA/ATT](https://developers.google.com/admob/ios/privacy/idfa)、[UMP](https://developers.google.com/admob/ios/privacy)を参照。実際のSDK Manifestと配信設定も照合してください。
- App Store ConnectのApp Privacy申告内容、AdMobの地域別メッセージ/配信設定・パブリッシャー登録情報は、このサイトの作成だけでは確定できません。ATT未要求や非パーソナライズを理由に「データ収集なし」と断定せず、提出するビルド・実際の配信設定と本ポリシーを照合してください。
- メールアドレスは開発者が指定したものです。受信テストやメール送信は行っていません。宛先の受信可否をご自身で確認してください。
- SDK・同意・送信項目・保存方法を変更した場合はprivacy.htmlと更新日も更新してください。

© 2026 Daiki Kawai
