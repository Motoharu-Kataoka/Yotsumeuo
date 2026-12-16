# Yotsumeuoがすること・しないこと

## すること

GrasshopperのキャンバスにRhinoのビューを表示します。プレビューの中で、モデルの確認、視点の操作、Rhinoオブジェクトの選択、表示モードの切り替え、プレビューやキャンバスの画像の書き出しができます。

## しないこと

- Yotsumeuo自体は通信しません。更新はRhinoのPackage Managerから行います。
- モデル、ファイルの場所、ドキュメント名、ユーザー名、PC名を集めません。
- ブラウザーやメールアプリを開くのは、利用者が選んだときだけです（メニューの`Yotsumeuo website`と、Feedbackの画面で下書きを開くとき）。

## PCに保存するもの

- 設定と配置：`%APPDATA%\Yotsumeuo\preferences.xml`
- Yotsumeuoに同梱のWebPエンコーダー（初めてWebPで書き出したときに、プラグインから取り出して保存）：`%LOCALAPPDATA%\Yotsumeuo\bin\<sha256>\cwebp.exe`（使う前にSHA-256で照合します）

## 報告を送るかどうかは利用者が決めます

利用者が操作しない限り、何も送られません。

1. Grasshopperのメニューバーの`Yotsumeuo → Feedback / report a bug…`を選びます。`Show all`で、送る前に報告の全文を確認できます。
2. 送り方を選びます。メール（非公開。ブラウザーのGmailの下書きかメールアプリ）か、GitHubのIssue（公開）です。
3. Yotsumeuoは下書きを開くだけです。メールを送るか、Issueを投稿するかは利用者が決めます。

GitHubのIssueの下書きと、ブラウザーで開くGmailの下書きは、題名と報告の本文がURLに含まれるため、投稿や送信の前でも、ページを開いた時点でGitHubやGoogleに送られます。GitHubで公開されるのは、投稿した後です。報告が長くてURLに入りきらない場合、Gmailやメールアプリの下書きには本文の先頭だけ、GitHubの下書きには題名だけが入ります。報告の全文は常にクリップボードにコピーされます。メールでは下書きの本文を貼り付けた全文で置き換え、GitHubでは本文欄に貼り付けてください。

報告に入る環境の情報：

| 報告 | 入る環境の情報 |
| --- | --- |
| GitHubへの要望（公開） | YotsumeuoのバージョンとビルドID、Rhinoのバージョン、Windowsのバージョン。 |
| 不具合の報告と、メールで送る場合 | 上の項目に加えて、表示の不具合の調査に役立つ次の情報。.NETのランタイム、GPU、ディスプレイと表示倍率、キャンバスのDPI、Rhinoの言語、報告を作った時点のプレビューの設定（表示モード、ビュー、サイズ、背景、ツールバーの配置、割り当てたショートカットキーの数）。 |

モデル、ファイルの場所、ドキュメント名、ユーザー名、PC名、ほかのプラグインの一覧は入りません。返信用に名前を入力した場合、その名前はメールの報告にだけ入り、GitHubの報告には入りません。

ログは自動では送られません。原因の調査に役立つ場合は、`Show all`で開く報告の全文の画面（Report preview）で`Save log…`を押して保存し、自分で添付してください。

## 同梱しているほかのソフトウェア

WebPの書き出しに使うlibwebpの`cwebp`と、GeistとLatoのフォントを同梱しています。ライセンスは、パッケージの`THIRD_PARTY_NOTICES.txt`・`OFL-Geist.txt`・`OFL-Lato.txt`にあります。

## 作者

Motoharu KATAOKA · https://yotsumeuo.com/ja/

## アンインストール方法

作業を保存し、Rhinoの`_PackageManager`を開いて、Installedタブで`yotsumeuo`を選び、`Uninstall`を押してからRhinoを再起動します。

アンインストールしても設定は残ります。すべて消すときは、Rhinoを閉じてから`%APPDATA%\Yotsumeuo`と`%LOCALAPPDATA%\Yotsumeuo`を削除してください。
