<p align="center">
  <img src="docs/images/logo.png" width="96" alt="Yotsumeuoのロゴ">
</p>

<h1 align="center">Yotsumeuo</h1>

<p align="center">
  GrasshopperのキャンバスにRhinoのビューを表示する無料のプラグインです。<br>
  Windows（x64）版のRhino 7（SR38以降）、Rhino 8（SR38以降）、Rhino 9のGrasshopper 1・Package Managerから導入
</p>

<p align="center">
  <a href="https://yotsumeuo.com/ja/">公式サイト</a> ·
  <a href="https://yotsumeuo.com/ja/install/">導入ガイド</a> ·
  <a href="#不具合の報告要望">不具合の報告</a> ·
  <a href="./README.md">English</a>
</p>

<p align="center">
  <img src="docs/images/hero.webp" width="880" alt="Grasshopperのスライダーを動かすと、キャンバス上のRhinoのビューが更新される">
</p>

> このリポジトリではソースコードを公開していません。配布の案内と、不具合の報告・要望の窓口（Issues）として使います。

## できること

### キャンバスから離れずにモデルを確認

Grasshopperのパラメーターを変えると、定義のすぐ横でRhinoのモデルが更新される様子を確認できます。定義に専用のコンポーネントは追加されません（下の画像は、比べるために左にRhinoのウィンドウを並べています）。

<p><img src="docs/images/live-view.webp" width="760" alt="左はRhinoのウィンドウ、右はGrasshopperのキャンバス上のYotsumeuoのプレビューで、同じモデルが映っている"></p>

### 選択してGumballで編集

NavigateをONにすると、プレビュー内で回転・パン・ズームと、Rhinoオブジェクトの選択ができます。RhinoのGumballを有効にしていれば、Gumballで編集できます。ベイクしていないGrasshopperのプレビューの形状は、選択も編集もできません。

<p><img src="docs/images/gumball.webp" width="560" alt="プレビューの中でRhinoオブジェクトをGumballで動かしている"></p>

### ビューと表示モードの切り替え

ViewでRhinoのビュー（またはActive viewport）を選び、Display modeでWireframe・Shaded・Rendered・Ghostedなどを切り替えられます。

<p><img src="docs/images/display-modes.webp" width="760" alt="プレビューの横に表示モードのメニューが開いている"></p>

### 画像の書き出し

プレビューまたはキャンバスを、Output previewで確かめながら、形式とサイズを選んで保存できます。

<p><img src="docs/images/export.webp" width="560" alt="Output previewのある書き出しの画面"></p>

### 好きな位置に置く

プレビューは移動やサイズ変更ができます。ツールバーは、キャンバスの四隅やプレビューの辺に沿ってドッキングできます。

<p><img src="docs/images/layout-dock.webp" width="760" alt="ツールバーをキャンバスの右上の隅にドッキングしている"></p>

<details>
<summary><b>機能の詳しい説明</b></summary>

- **キャンバス上のRhinoビュー表示**：定義のパラメーターを変えながら、同じキャンバス内でモデルを確認できます。
- **配置とドッキング**：プレビューは移動やサイズ変更ができます。ツールバー（縦向き・横向き）は、キャンバスの四隅やプレビューの辺に表示される印へドッキングできます。
- **視点の操作と編集**：NavigateをONにすると、プレビュー内で回転・パン・ズームと、Rhinoオブジェクトの選択ができます。RhinoのGumballを有効にしていれば、Gumballで編集できます。ベイクしていないGrasshopperのプレビューの形状は、選択も編集もできません。
- **ビューと表示モードの切り替え**：ViewでRhinoのビュー（またはActive viewport）を選び、Display modeでWireframe・Shaded・Rendered・Ghostedなどを切り替えられます。
- **画像の書き出し**：PreviewまたはCanvas（Visible canvas・All objects・Selected area）を選び、形式と寸法（Unit：px／mm）を調整してOutput previewで確認してから保存できます。選べる設定は形式によって異なり、WebPではmmを選べません。Selected areaを使うときは、Export image…を開く前にキャンバスでコンポーネントを選んでおきます。選んだコンポーネントを囲む矩形範囲のため、近くにある未選択のコンポーネントも含まれる場合があります。幅・高さの欄の左の印や、DPIなどのラベルを横にドラッグしても、数値を変えられます。よく使う設定はプリセットとして保存でき、名前の変更・削除・ドラッグでの並べ替えができます。
- **設定**：Settingsで次の項目を設定できます。
  - Display：Background、Viewport guides、Axes size、Preview opacity、Frame rate limit
  - Layout：Preview layer（Front・Back）、Position、Startup layout
  - Shortcuts：操作ごとにショートカットキーやキーの組み合わせを割り当てられます。保存したキーに戻すこともできます。`Keep typing in Grasshopper`（既定でON）がONのときは、GHのキャンバスで打った英数字のキーがRhinoのコマンド欄に届きません。
  - Theme：Settingsのピンの左にある`Theme`のボタンで、ライトとダークを切り替えます。キャンバスと同じ明るさに戻すと、以後はキャンバスに合わせて自動で切り替わります。
- **はじめに**：最初の起動でGet startedのチェックリストが開き、見つけにくい右クリックの操作（プレビューのグリップ・枠の辺・ツールバー）を、Show meで実際に動かしながら確認できます。あとから`Yotsumeuo → Get started`で開き直せます。

</details>

## 対応環境

- **使える環境**：Windows（x64）版のRhino 7（SR38以降）、Rhino 8（SR38以降）、Rhino 9のGrasshopper 1。Rhino 7では、重いモデルのプレビューがRhino 8より遅くなることがあります。
- **使えない環境**：macOS版のRhino、SR37以前のRhino 7・Rhino 8（Windowsはx64のみ対応）
- **表示の言語**：製品内のメニューや設定画面は英語表記です。
- **Grasshopper 2**：今後の版で対応する予定です。時期は未定です。
- **バージョンと価格**：バージョン1.0.2・無料（商用利用可・ソースコードは非公開）。必要なRhinoのライセンスは別途用意してください。

## インストール方法

RhinoのPackage Managerからインストールします。

1. 作業を保存します。Rhino 7か8をお使いの場合は、SR38以降に更新してください。
2. 使いたい版のRhinoのコマンド欄に`_PackageManager`と入力します。Package Managerが、お使いのRhinoに合う版を選びます。
3. `Yotsumeuo`を検索し、作者（Motoharu KATAOKA）とバージョンを確認して`Install`を押します。
4. インストール後、Rhinoを再起動します。
5. Grasshopper 1を開き、`Yotsumeuo`メニューとツールバーが1つずつと、キャンバス上のプレビューが表示されることを確認します。保存した配置がないときは、起動のたびにNavigateがONで、プレビューはGrasshopperのコンポーネントより手前（Front）に表示されます。

最初の操作は、公式サイトの「導入」（[https://yotsumeuo.com/ja/install/](https://yotsumeuo.com/ja/install/)）と、インストールした製品に同梱の`QUICK_START_JA.txt`を参照してください。YotsumeuoはFood4Rhinoにも掲載しています（[https://www.food4rhino.com/en/app/yotsumeuo](https://www.food4rhino.com/en/app/yotsumeuo)）。

## アンインストール方法

作業を保存してRhinoの`_PackageManager`を開き、`Installed`タブでYotsumeuoを選んで`Uninstall`を押し、Rhinoを再起動します。設定（`%APPDATA%\Yotsumeuo`）と、WebPの書き出しに使うキャッシュ（`%LOCALAPPDATA%\Yotsumeuo`）はPCに残ります。消すときは、Rhinoを閉じてから両方のフォルダーを削除してください。

## 既知の問題

[CHANGELOG.md](CHANGELOG.md)の「Known issues」に載せています（英語）。

## 不具合の報告・要望

Yotsumeuoは、利用者が操作しない限り、ネットワークへ情報を自動送信しません。

### 1. Grasshopperのメニューバーから送る（推奨）

不具合の報告など環境情報が必要な連絡は、Grasshopperのメニューバーの`Yotsumeuo → Feedback / report a bug…`から送ってください。

- Yotsumeuo・Rhino・Windowsのバージョンと、画面やGPUの基本情報が自動で入ります（GitHubで公開する要望には、バージョン情報だけが入ります）。送る前に`Show all`で全文を確認できます。
- 送り方は、メール（非公開。Gmailの下書きをブラウザーで開くか、メールアプリで開く）と、GitHubのIssue（公開）から選べます。どちらも下書きを開くだけなので、内容を確認してから送るかどうかを決められます。GitHubの下書きとブラウザーのGmailの下書きは、題名と本文がURLに入るため、ページを開いた時点でGitHubやGoogleに届きます（GitHubで公開されるのは投稿した後です）。報告が長くてURLに入りきらない場合、Gmailやメールアプリの下書きには本文の先頭だけ、GitHubの下書きには題名だけが入ります。報告の全文は常にクリップボードにコピーされます。メールでは下書きの本文を貼り付けた全文で置き換え、GitHubでは本文欄に貼り付けてください。詳しくは[PRIVACY.ja.md](./PRIVACY.ja.md)を参照してください。
- モデル、ファイルの場所、Windowsのユーザー名、メールアドレスが自動で入ることはありません。入力欄に書いた名前（任意）はメールの報告にだけ入り、GitHubのIssueは自分のGitHubのユーザー名で投稿されます。
- 原因の調査にログが役立つ場合は、`Show all`で開く報告の全文の画面で`Save log…`を押して保存し、自分で添付してください。ログが自動で送られることはありません。

### 2. このリポジトリのIssues（公開）

公開してよい不具合の報告や機能要望は、このリポジトリの[Issueの作成画面](https://github.com/Motoharu-Kataoka/Yotsumeuo/issues/new/choose)からも送れます（投稿にはGitHubアカウントが必要です）。

- Issuesに書いた内容は誰でも読めます。
- 非公開のモデル、個人や組織の機密情報、ファイルのフルパスなどは貼らないでください。

### 3. メールで送る（非公開の問い合わせ・Rhinoを開けないとき）

非公開の問い合わせや、Yotsumeuoをインストールできない・Rhinoを開けないときは、[kataokamotoharu@gmail.com](mailto:kataokamotoharu@gmail.com)へ送ってください。

## 利用条件（要約）

以下は、同梱の`LICENSE.txt`に基づく要約です。正式な条件は、製品に同梱の`LICENSE.txt`と公式サイトの「利用条件」（[https://yotsumeuo.com/ja/terms/](https://yotsumeuo.com/ja/terms/)）で確認してください。

- Yotsumeuoは無料で、個人・教育・業務・商用のいずれにも使えます。必要なRhinoなどのライセンスは、利用者が別途用意してください。
- 法令で認められる場合を除き、販売や再配布はできません。自分の組織の端末へ業務や教育のために導入することは、再配布に当たりません。
- ソースコードは公開していません（オープンソースではありません）。
- Yotsumeuoは現状のまま提供されます。法令で認められる範囲で保証はありません。重要なモデルや設定はバックアップを取ってください。

## 作者・商標

- 作者：Motoharu KATAOKA
- RhinoとGrasshopperは、Robert McNeel & Associatesの登録商標です。YotsumeuoはRobert McNeel & Associatesと提携しておらず、同社の承認を受けたものでもありません。
