
# モバイルアプリ開発メモ（Flutter / Android 中心）

この Organization は、主に Flutter を使ったスマホアプリ開発のプロジェクトをまとめています。  
現状は Android を中心に運用していますが、iOS 向けも同じ流れで対応できます（後述）。

GoogleDocumentに具体的なコードが一部載せられています。  
[アイコン設定＆リリースファイル作成](https://docs.google.com/document/d/1wfpwc52EHGI_zSqsl0afUNTkqf5O-PmneaaVZSfYTK8/edit?tab=t.mniozi60b7or)  

また、windowsのcmdをpowerShellで行継続の記号が違う（cmd: ^ ,powerShell: ` ）ことに注意してください。  
本ドキュメントでは、powerShell仕様で書いています。どのみちコマンドを打つときに改行なんてせず一行で書いてしまえば何も考えずに済みます。  

---

## 新しく Flutter アプリを作るとき

### 1. プロジェクト作成（Android 中心）

### Android 用だけの Flutter プロジェクトを作る

```bash
flutter create --platforms=android <project_name>

#（iOS も一緒に作りたい場合は --platforms=android,ios のようにカンマ区切りで指定できます）
```

- 既存のテンプレートリポジトリがある場合は、`flutter create` の代わりに  
  「テンプレリポジトリをコピー → パッケージ名やアプリ名を変更」というフローでもOKです。

iOS 対応メモ：  
プラットフォーム指定なしで Flutter プロジェクトを作成すると自動的に `ios/` ディレクトリも作られるので、  
Xcode が使える環境であれば、同じプロジェクトから iOS 用ビルドも行えます。

### 既存プロジェクトに iOS を追加したい場合

Android のみで作成した Flutter プロジェクトに、あとから iOS を追加したい場合は、プロジェクトのルートで次を実行します。

```bash
flutter create --platforms=ios .
#（Android + iOS にしたい場合は --platforms=android,ios . のように複数指定も可能です）
```


### 2. パッケージ名やアプリ ID の変更（Android）

新規プロジェクトを作ったあと、必要に応じて以下を調整してください。

- Android のアプリ ID（`applicationId`）  
- アプリ名、アイコン など

※詳細な手順は、各プロジェクトの README や Wiki に記載している場合があります。


---

## よく使うビルド・実行コマンド

### 開発中の実行

```bash
# 接続中のデバイス／エミュレータで実行
flutter run
```

### Android 用ビルド

```bash
# デバッグビルド（APK）
flutter build apk --debug

# リリースビルド（APK）
flutter build apk --release

# App Bundle（Google Play 配布用）
flutter build appbundle --release
```
本番リリース用のビルドには、下記にある[keystoreの作成](#-リリース用-keystore-作成コマンド（Android-本番用）)が必要です。  
（iOS 対応メモ：  
iOS 向けには、macOS＋Xcode 環境で以下のようなコマンドを利用します）

```bash
# iOS 実機 / シミュレータ向けビルド
flutter build ios --release
```

※ iOS の署名・配布設定は、各自の Apple 開発者アカウント設定に依存します。


---

## 便利・頻出コマンド集

### プロジェクトの状態確認

```bash
# 接続中デバイスの確認
flutter devices

# Flutter / Dart の環境確認
flutter doctor
```

### パッケージ関連

```bash
# 依存パッケージのインストール
flutter pub get

# 依存パッケージのアップグレード
flutter pub upgrade
```

### クリーンビルド

ビルド周りで不具合が出た場合は、以下を実行してからビルドし直してください。

```bash
flutter clean
flutter pub get
```

---

### リリース用 keystore 作成コマンド（Android 本番用）

```bash
# Mac / Linux の例
keytool -genkey -v \
  -keystore ./android/app/release-key.jks \
  -keyalg RSA -keysize 2048 -validity 10000 \
  -alias release

# Windows の例（パスは好みで調整）
keytool -genkey -v `
  -keystore android\app\release-key.jks `
  -storetype JKS -keyalg RSA -keysize 2048 -validity 10000 `
  -alias release
```

- `release-key.jks` がリリース署名に使う鍵ファイル。プロジェクト内だと `android/app/` に置いておくパターンが多い。
- 対話式で「名前」「組織」「パスワード」などを聞かれるので、忘れないようにメモ必須。
このあと、`android/key.properties` を作って、こんな感じで設定するのが定番：

```properties
storePassword=ここにさっき決めたパスワード
keyPassword=ここにさっき決めたパスワード
keyAlias=release
storeFile=android/app/release-key.jks
```

そして `android/app/build.gradle.kts` の `android {}` ブロックに `signingConfigs` を追加する流れ、って感じ。

***

### Firebase 等で使う debug keystore の SHA-1 を取るコマンド

よく Firebase の設定で聞かれるやつ用：

```bash
# debug.keystore の SHA-1 を取得（Mac / Linux）
keytool -list -v \
  -alias androiddebugkey \
  -keystore ~/.android/debug.keystore \
  -storepass android -keypass android
```

- Windows の場合は `C:\Users\<ユーザー名>\.android\debug.keystore` になることが多い。
- プロジェクトごとのリリース keystore から SHA-1 を取りたい場合は、こんな感じ：

```bash
keytool -list -v `
  -alias release `
  -keystore android/app/release-key.jks
```

（パスワードを聞かれるので、作成時と同じものを入力）

### リリース鍵まわりの注意書き


#### リリース用 keystore の注意

- `android/app/release-key.jks` や `key.properties` など、**秘密情報を含むファイルは絶対に Git にコミットしないでください。**
- これらのファイルは各自のローカル or セキュアなストレージ（パスワードマネージャー等）で管理してください。
- keystore のパスワード・alias も同様に、Issue や Slack の公開チャンネルには書かないようにしてください。


***

### JKS → PKCS#12（.p12）への変換コマンド

例えば、証明書を PKCS#12 形式にして端末インストールしたい場合など：
（PKCS12のほうが良いって注意文を見たのでやってみる場合）
```bash
# JKS → PKCS#12（.p12）に変換
keytool -importkeystore `
  -srckeystore android/app/release-key.jks `
  -srcstoretype JKS `
  -destkeystore android/app/release-key.p12 `
  -deststoretype PKCS12

# - `release-key.jks` → `release-key.p12` のように変換される。
# - パスワードは JKS と同じにしておくと後で分かりやすい。


# JKS の中身を PKCS#12で上書き変換
# `-srckeystore` と `-destkeystore` に同じファイル名を指定して実行します。
keytool -importkeystore `
  -srckeystore android/app/release-key.jks `
  -destkeystore android/app/release-key.jks `
  -srcstoretype JKS `
  -deststoretype PKCS12

# パスワードは同じものになります。

```

***

### PKCS#12（.p12）証明書を Android 実機にインストールする流れメモ

GUI 操作だから README ではざっくり手順だけ：

```md
1. 作成した `.p12` ファイルを端末にコピーする（メール添付／USB／クラウドストレージなど）。
2. Android 端末側で  
   「設定」 → 「セキュリティ」 → 「暗号化と認証情報」 → 「証明書のインストール」  
   （端末によって表記は多少異なります）を開く。
3. 「端末ストレージからインストール」を選び、コピーした `.p12` ファイルを選択する。
4. インストール時にパスワードを聞かれるので、作成時に設定したパスワードを入力する。
5. 証明書の名前と用途（Wi-Fi / VPN など）を指定して完了。
```

※ ここはあくまで「やり方メモ」なので、実際の用途（社内 VPN / テスト用 CA など）は各プロジェクトのドキュメント側で補足。

***

### 実機テストで既に入っているアプリをアンインストールするコマンド

ビルド設定や DB まわりをクリーンにしたいとき用：

```bash
# パッケージ名を指定してアンインストール
adb uninstall <package_name>
```

- 例：`com.example.app` なら

```bash
adb uninstall com.example.app
```

- すでにインストール済みで署名やビルド設定が変わったときは、このコマンドで一度アンインストールしてから再インストールするとトラブルを減らせる。 

```md
※ すでに端末に同じアプリが入っていて、署名やビルド設定を変えた場合などは、
一度 `adb uninstall <package_name>` でアンインストールしてから再インストールしてください。
```

***

## この Organization 内の運用メモ

- リポジトリごとの詳細なルール（ブランチ運用、PR の出し方など）は、各リポジトリの `README.md` を参照してください。
- 共通の開発ルール（Flutter のバージョン、Lint 設定など）が増えてきた場合は、このページに追記していきます。

