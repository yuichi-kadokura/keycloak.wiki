# Google Cloud 上で Cloud Identity を設定

Google Cloud 上で **Cloud Identity** を設定する手順を解説します。
Cloud Identity を導入すると、Google Workspace（Gmail 等）を契約せずに、独自ドメインを使って Google Cloud の「組織（Organization）」やユーザーを一元管理できるようになります。

大きく分けて、**「新規申し込み（Workspace 未契約の場合）」**と**「ドメイン所有権の証明」**の2つのフェーズがあります。

---

## 1. Cloud Identity の申し込み（Workspace 未契約の場合）
Google Workspace を利用していない場合は、以下の手順で新規アカウントを作成します。

1.  **申し込みページへアクセス**
    * [[Cloud Identity Free 申し込みページ](https://workspace.google.com/gcpidentity/signup?sku=identitybasic)](https://workspace.google.com/gcpidentity/signup?sku=identitybasic)（または Premium 版）へ移動します。
2.  **基本情報の入力**
    * **ビジネス名・従業員数・国（日本）**を選択します。
3.  **連絡先情報の入力**
    * 管理者の氏名と、現在利用可能なメールアドレス（確認用）を入力します。
4.  **ドメインの指定**
    * **「会社で作成したドメイン名（例: example.com）」**を入力します。
    * ※ すでに Workspace で使用中のドメインは指定できません。
5.  **管理者アカウントの作成**
    * Google Cloud の「特権管理者」となる最初のユーザー（例: `admin@example.com`）とパスワードを設定します。
6.  **同意して続行**
    * 利用規約に同意すると、Google 管理コンソールへのログインが可能になります。

<details>

<summary>画面イメージ</summary>

<img alt="image" src="https://github.com/user-attachments/assets/0194b6ac-0022-4515-a9c1-e2a0cd1fc3d8" />

<img alt="image" src="https://github.com/user-attachments/assets/09656a4d-14fd-434c-9648-814d096af7cc" />

<img alt="image" src="https://github.com/user-attachments/assets/a772cd4b-6441-4eef-9481-c6b36455ef04" />

<img alt="image" src="https://github.com/user-attachments/assets/8a4d3195-388b-4db5-a9e9-8f0ca0d657c2" />

<img alt="image" src="https://github.com/user-attachments/assets/ab23080e-4da2-40d6-ab60-5d87d986e3c8" />

<img alt="image" src="https://github.com/user-attachments/assets/2383f57a-94dd-493d-8d54-b98f9010a75a" />

</details>

---

## 2. ドメインの所有権を証明する（必須）
アカウント作成直後は、まだドメインの正当な所有者であると確認されていません。この設定を完了しないと、Google Cloud の「組織」リソースが有効になりません。

1.  **管理コンソールにログイン**
    * [[admin.google.com](https://admin.google.com/)](https://admin.google.com) に作成した管理者アカウントでログインします。
2.  **ドメインの保護（検証）を開始**
    * セットアップ ウィザード、または「ドメインの管理」から「ドメインの所有権を証明」を選択します。
3.  **DNS レコードの追加**
    * Google から提供される **TXT レコード**（`google-site-verification=...`）を、お使いのドメイン管理サービス（お名前.com, Route 53 等）の DNS 設定に追加します。
4.  **検証の実行**
    * DNS の反映後、管理コンソールで「ドメインを保護」ボタンをクリックします。
    * ※ 反映には数分〜最大48時間かかる場合があります。


<details>

<summary>画面イメージ</summary>

<img alt="image" src="https://github.com/user-attachments/assets/18d58e13-346d-4098-9921-61755cded3da" />

<img alt="image" src="https://github.com/user-attachments/assets/d2b54c16-b21b-4dab-bee1-75b917948883" />

<img alt="image" src="https://github.com/user-attachments/assets/8e6fc80c-b695-4db4-8add-4d5f09e3a45f" />



</details>

---

## 3. Google Cloud 組織の確認
ドメイン検証が完了すると、Google Cloud コンソール側に自動的に**「組織」**リソースが作成されます。

1.  **Google Cloud コンソールへログイン**
    * [[console.cloud.google.com](https://console.cloud.google.com/)](https://console.cloud.google.com) に管理者アカウントでログインします。
2.  **組織の選択**
    * 画面上部のプロジェクト選択ドロップダウンをクリックすると、ドメイン名に基づいた「組織」が表示されるようになります。

<details>

<summary>画面イメージ</summary>

単なる確認

<img alt="image" src="https://github.com/user-attachments/assets/bc8e56fa-d773-45a6-8397-883bb59fbfea" />

</details>


<details>

<summary>画面イメージ</summary>

<img alt="image" src="https://github.com/user-attachments/assets/e9f8580d-2d09-4b89-a009-ac2e9c23740e" />

<img alt="image" src="https://github.com/user-attachments/assets/b2d7f616-3b11-42e9-a86f-355443225eed" />

<img alt="image" src="https://github.com/user-attachments/assets/095efcfa-2925-4cdb-9163-297fd1a358bb" />

<img alt="image" src="https://github.com/user-attachments/assets/8625664e-5b67-4eb7-8614-25602d1d69d4" />

</details>

---

### 💡 補足ポイント
* **既存の Workspace ユーザーの場合:** 管理コンソールの「お支払い」＞「サービスを追加」から Cloud Identity を追加するだけで OK です。
* **Identity Brokering（ID 連携）:**
    Keycloak や Entra ID (Azure AD) と連携させたい場合は、このセットアップ完了後に「外部 ID プロバイダ (IdP)」の設定を行います。

設定を進める中で、特定の DNS サーバーでの設定方法や、IAM ロールの割り当てなど、さらに詳しく知りたいステップはありますか？


# SAML 連携

## 1. 事前準備：エンドポイントの確定

SAML 連携では「お互いの URL」を正確に登録し合う必要があります。

- Keycloak SP Entity ID: https://<DOMAIN>/realms/<REALM_NAME>
- Keycloak ACS URL: https://<DOMAIN>/realms/<REALM_NAME>/broker/google/endpoint
- Google IdP Entity ID: https://accounts.google.com/o/saml2?idpid=xxxxxxx（Google 側で発行されます）

Tip: ローカル環境で検証する場合、Google 側から Keycloak への POST 送信を受け取るため、ngrok 等で取得したパブリックな HTTPS URL を <DOMAIN> に使用してください。

## 2. Google Cloud Identity (IdP) 側の設定

Google 管理コンソールで Keycloak を「SAML アプリ」として登録します。

- https://admin.google.com/

1. アプリの作成:
    - 管理コンソール ＞ アプリ ＞ ウェブアプリとモバイルアプリ ＞ アプリを追加 ＞ カスタム SAML アプリの追加。
2. IdP メタデータの取得:
    - 「メタデータをダウンロード」 をクリックして XML ファイルを保存します。これが Keycloak 設定のすべてになります。
3. SP 詳細の入力:
    - ACS の URL: 上記の Keycloak ACS URL を入力。
    - エンティティ ID: 上記の Keycloak SP Entity ID を入力。
    - 名前 ID の形式: EMAIL に設定。
4. 属性マッピング:
    - Primary Email → email
    - First Name → firstName
    - Last Name → lastName

    （これらをマップしておくと、Keycloak 側でユーザー名が自動保管されます）
5. 有効化:
   - アプリのステータスを 「オン（全員）」 に設定します。

<details>

<summary>画面イメージ</summary>

<img alt="image" src="https://github.com/user-attachments/assets/3e9a6be1-d3f4-44fe-8c34-65f0b0149d72" />

<img alt="image" src="https://github.com/user-attachments/assets/f04ca727-6ed7-4581-b1df-ee509e799864" />

<img alt="image" src="https://github.com/user-attachments/assets/00c208aa-05e1-4b3c-b7d4-48201803dadb" />

<img alt="image" src="https://github.com/user-attachments/assets/f876def9-3db7-4920-85a8-aa34213e6bcb" />

- ダウンロードした XML をもとに Keycloak の ID プロバイダーを設定する
- 以下を入力
  - ACS の URL
    - ID プロバイダーの Redirect URI
  - エンティティ ID
    - ID プロバイダーの Service provider entity ID

<img alt="image" src="https://github.com/user-attachments/assets/c7b6eafe-e90d-4072-904f-7e8ee4fb4162" />

<img alt="image" src="https://github.com/user-attachments/assets/e5329491-083a-4d23-94b0-8cb7d1b58ed9" />

<img alt="image" src="https://github.com/user-attachments/assets/e550d248-dc2d-4d60-8ece-120ccb3d04eb" />

<img alt="image" src="https://github.com/user-attachments/assets/a0ce327b-9933-416b-8176-981a71b90716" />



</details>

## 4. 検証の実施とトラブルシューティング

設定が完了したら、Keycloak のログイン画面で「google」ボタンをクリックします。

よくあるエラーとチェックポイント

| 現象 | 原因と対策 |
|-|-|
|Google 側でエラー 403 (app_not_configured) | Google 側で SAML アプリのステータスが「オン」になっていないか、エンティティ ID が不一致。|
| Keycloak で "Invalid Request" | Keycloak の Alias と、Google 側に設定した ACS URL のパスが一致しているか確認。|
| 署名検証エラー (Signature validation failed) | Google のメタデータに含まれる証明書が、Keycloak の Identity Provider 設定に正しく反映されているか確認。|
| 無限ループ / ログイン後に戻らない | RelayState が正しく処理されているか確認。Keycloak 側で HTTP-POST バインディングが優先されているかチェック。|

