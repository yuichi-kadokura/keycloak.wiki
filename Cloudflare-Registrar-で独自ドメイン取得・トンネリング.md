# cloudflare
Google でログイン

## ドメイン取得の支払いについて
なぜかクレジットカードだとエラーになったので PayPal で支払い
.com ドメイン 年間 $11.51 USD (約 1,900 円)

## ドメイン登録のステップ

- AI に聞いた内容

```
Cloudflare でドメインを新規登録する流れは以下の通りです。
  1. アカウント作成: [Cloudflare](https://www.cloudflare.com/) にログインし、ダッシュボードを開きます。
  2. ドメイン登録画面へ: 左メニューの [ドメイン登録] > [ドメインの登録] をクリックします。
  3. ドメインを検索: 取得したい文字列（例: yourname-iam-test など）を入力して検索します。
  4. カートに追加: 利用可能なドメインが表示されるので、価格を確認して [購入] を選択します。
  5. Whois情報の入力: 住所や電話番号を入力します。
  6. Cloudflare は標準で「Whoisプライバシー（情報公開代行）」が無料適用されるため、あなたの個人情報が公開されることはありません。
  7. 支払い設定: クレジットカードまたは PayPal を登録して決済します。
```

## エンジニア向けの活用メリット（Cloud Identity 連携）

- AI に聞いた内容

```
Cloudflare でドメインを取得すると、その後の Cloud Identity 設定が非常に楽になります。
  - DNS 連携の速さ: Cloud Identity の所有権証明に必要な TXT レコード の設定が Cloudflare のダッシュボード上で完結し、反映も非常に高速です。
  - SSL/TLS 証明書: Cloudflare のプロキシ機能（オレンジの雲マーク）を使えば、ローカルの Keycloak を外部公開する際に、Cloudflare 側の証明書を簡単に利用できます。
  - API 管理: Terraform や Cloudflare API を使って DNS レコードを管理できるため、Infrastructure as Code (IaC) の練習にもなります。
```

# Cloudflare でドメインをローカルPCにトンネリング

- AI に聞いた内容

Cloudflare で取得したドメインを、ローカルで動いている Keycloak やアプリケーションに紐付けるには、**Cloudflare Tunnel (cloudflared)** を使うのが最もスマートでセキュアな方法です。

ルーターのポート開放（穴あけ）や、複雑な SSL 証明書の設定が一切不要になります。エンジニアの方が検証環境を構築する際のデファクトスタンダードと言える構成です。

---

## 🛠️ Cloudflare Tunnel 構築の 3 ステップ

### 1. cloudflared のインストール
ローカル PC にエージェント（`cloudflared`）をインストールします。

* **macOS (Homebrew)**: `brew install cloudflared`
* **Windows (Winget)**: `winget install Cloudflare.cloudflared`
* **Docker**: `docker run cloudflare/cloudflared:latest tunnel --no-autoupdate run --token <TOKEN>`

### 2. トンネルの作成（ダッシュボード推奨）
コマンドラインでも可能ですが、管理のしやすさから Cloudflare のブラウザ画面（Zero Trust ダッシュボード）での設定をおすすめします。

1.  Cloudflare ダッシュボード左メニューの **[Zero Trust]** を選択（初回は無料プランの有効化が必要です）。
2.  **[Networks] > [Tunnels]** に移動し、**[Create a tunnel]** をクリック。
3.  名前（例: `local-keycloak`）を付けて保存。
4.  表示される「Install and run a connector」のコマンドをローカル PC のターミナルで実行して、接続を確立します。

<details>

<summary>画面イメージ</summary>

<img alt="image" src="https://github.com/user-attachments/assets/d9cdd6b2-d678-4f6e-85cb-77903694710a" />

- 以下のメッセージが表示されたときはサービスが競合しているのでアインインストール

<img alt="image" src="https://github.com/user-attachments/assets/1618e51b-251d-4b53-8c34-274c0cf3aaac" />

`cloudflared service is already installed` というメッセージは、過去にインストールした `cloudflared` のサービス設定が残っており、今回新しく追加しようとしたトークンや設定と競合していることを示しています。

トンネルを **HEALTHY** にするための、最も確実なクリーンアップ手順を解説します。

---

### 1. 既存サービスのアンインストール
まずは、現在中途半端に残っている古いサービス設定を削除します。**管理者権限**でターミナル（PowerShell またはコマンドプロンプト）を開き、以下のコマンドを実行してください。

```powershell
cloudflared service uninstall
```

### 2. トンネルの再接続（手動実行で確認）
サービスとして登録する前に、まず**コマンド単体でトンネルが立ち上がるか**を確認します。Cloudflare Zero Trust のダッシュボードに表示されている `cloudflared.exe tunnel run --token <YOUR_TOKEN>` をそのままコピーして実行してください。

```powershell
.\cloudflared.exe tunnel run --token <ここにお使いのトークンを貼り付け>
```

* **ここでログを確認**: `INF Connected to NRT`（成田エッジ）や `INF Registered tunnel connector` と表示されれば、ダッシュボード上のステータスが **HEALTHY** に変わります。
* **エラーが出る場合**: 他の `cloudflared` プロセスが既に動いている可能性があります。タスクマネージャーで `cloudflared` を探し、すべて終了させてから再試行してください。

### 3. 改めてサービスとして登録（自動起動したい場合）
手動実行で HEALTHY になることが確認できたら、PC 起動時に自動で立ち上がるようにサービス登録し直します。

```powershell
cloudflared service install <YOUR_TOKEN>
```

---

### 💡 それでも HEALTHY にならない場合のチェックリスト

1.  **トークンの再発行**: 
    もし何度も失敗している場合は、一旦ダッシュボードでその Tunnel を削除し、新しく作り直してフレッシュなトークンを取得するのも手です。
2.  **プロキシ/ファイアウォール**: 
    社内環境やセキュリティソフトが Cloudflare のエッジへの外部通信（ポート 7844 / UDP/QUIC）をブロックしていないか確認してください。
    * *対策*: `-no-autoupdate` オプションを付けたり、`protocol: http2` を試すと通ることがあります。
3.  **多重起動の確認**: 
    「already installed」と出るのは、Windows のサービス一覧（`services.msc`）に既に **Cloudflared** という名前のサービスが存在しているからです。手動で「停止」してからアンインストールを試みてください。

### 次のステップ
ターミナルで `INF Connected` と出て、ダッシュボードが **HEALTHY** になったら、ブラウザから `https://sso.yourdomain.com` を叩いてみてください。

もし **502 Bad Gateway** が出る場合は、トンネル自体は繋がっていますが、その先の `localhost:8080` (Keycloak) が起動していないか、ポートが間違っている状態です。状況はいかがでしょうか？

<img alt="image" src="https://github.com/user-attachments/assets/deebf3e5-af59-4756-b0cf-40de64bd097f" />

</details>

### 3. ルーティングの設定（Public Hostnames）
トンネルが「HEALTHY」になったら、外部公開する URL を紐付けます。

* **Public Hostname**: `sso.yourdomain.com` （取得したドメイン）
* **Service**:
    * Type: `HTTPS` (または `HTTP`)
    * URL: `localhost:8080` （Keycloak 等が動いているポート）

<details>

<summary>画面イメージ</summary>

<img alt="image" src="https://github.com/user-attachments/assets/e335d16a-6af9-4634-93cf-ac14c05aa236" />

- 作成時にメッセージが出るが無視

<details>

<img alt="image" src="https://github.com/user-attachments/assets/0e547e8c-f6cc-45c7-9c0c-b896e6673e83" />

そのメッセージが表示されても、**通常の「Public Hostname（インターネット公開）」の設定であれば、基本的には無視して（そのまま進めて）大丈夫です。**

混乱を招きやすいポイントなのですが、Cloudflare Tunnel には大きく分けて2つの使い方があり、今回の用途ではそのメッセージに該当しない可能性が高いからです。

---

### 1. なぜ無視していいのか？
表示されている警告は、**「Cloudflare One（WARPクライアント）」を使って社内ネットワークに接続する（プライベートルーティング）** 場合の設定に関するものです。

* **今の目的**: `sso.yourdomain.com` を**インターネットに公開**し、Google (Cloud Identity) からアクセスできるようにする。
* **メッセージの内容**: あなたのPCに **WARP（VPNアプリ）** を入れている場合に、そのアプリ経由でローカルIP（100.64.x.xなど）に通信を通すための設定。

Google からの SAML 認証レスポンスを受け取るための「Public Hostname」設定であれば、この警告設定を行わなくても、外部のブラウザからあなたの Keycloak にアクセスできます。

---

### 2. もしアクセスできない場合に確認すること
もし `https://sso.yourdomain.com` にアクセスしてエラーが出る場合は、警告の内容よりも以下の **「Public Hostname」タブの設定** を見直してください。

* **Service Type & URL**: 
    * `HTTP` または `HTTPS` になっていますか？
    * `localhost:8080` (Keycloakのポート) になっていますか？
* **HTTP Host Header (重要)**:
    * [Additional application settings] > [HTTP Settings] の **HTTP Host Header** に `sso.yourdomain.com` を入力しましたか？（これがないと、ローカルの Keycloak がリクエストを拒否することがあります）

---

### 3. メッセージが消えない・気になる場合
このメッセージは、Tunnel の設定画面で「Private Network」の設定が有効になっていたり、特定のルーティング設定が残っていたりすると表示されることがあります。

エンジニアとして検証を進める上では、まずは **ブラウザから `https://sso.yourdomain.com` を叩いて、Keycloak の Welcome 画面が出るか** を最優先で確認してください。

もし画面が出ない（502 や 504 エラーになる）場合は、ローカルで実行している `cloudflared` のログを見てみてください。そこに `Connection refused` と出ていれば、Cloudflare 側ではなく、ローカルの Keycloak との接続の問題（ポート番号間違いなど）です。

次は、ブラウザから無事に Keycloak が見えましたでしょうか？

</details>

</details>

---

## 💡 Keycloak 検証時の重要ポイント

Keycloak をトンネル経由で公開する場合、以下の設定を行わないと「リダイレクトループ」や「不正なコンテキストパス」のエラーに悩まされることになります。

### ① Proxy 認可の設定
Keycloak 側で、Cloudflare からのプロキシヘッダー（`X-Forwarded-For` など）を信頼するように設定してください。
* **Keycloak 26 等の設定例**:
    起動時引数または環境変数に `KC_PROXY_HEADERS=xforwarded`（あるいは `edge`）を追加します。

### ② ホスト名の固定
Keycloak が自分自身の URL を正しく認識できるようにします。
* `KC_HOSTNAME=sso.yourdomain.com`

---

## 🔒 セキュリティのヒント
検証用とはいえ、インターネットに公開するのが不安な場合は、Cloudflare Zero Trust の **[Access]** 機能を使うのがおすすめです。

* **Access Policy**: 「特定のメールアドレス（Cloud Identity の自分など）でログインした時だけ、Keycloak の画面を表示させる」という前段の認証を 1 分でかけられます。

これで、ローカルの Keycloak が `https://sso.yourdomain.com` という世界で唯一の SSL 化された URL でアクセス可能になります。Cloud Identity 側の ACS URL にこのドメインを指定すれば、SSO のテストが開始できます。

構築中に `cloudflared` がコネクトしない、あるいは Keycloak で 404/502 エラーが出るなどの問題があれば、ログの内容と一緒に教えてください。

