# Google Cloud Console

https://console.cloud.google.com/

## 同意画面を構成
- API と サービス > 認証情報
- 同意画面を構成ボタンをクリック
- 以下を入力
  - アプリ名：local-keycloak
  - ユーザー サポートメール：（メールアドレス）
  - 対象：内部
  - 連絡先情報：（メールアドレス）
  - ポリシーに同意

<details>

<summary>画面イメージ</summary>

<img alt="image" src="https://github.com/user-attachments/assets/08c0b0f4-549c-4ea9-b430-1a4984383bac" />

<img alt="image" src="https://github.com/user-attachments/assets/450fc0f7-bd7b-4260-948a-c1a68b6b7871" />

<img alt="image" src="https://github.com/user-attachments/assets/5bb50a51-feaa-4af5-83b8-98086f8ead06" />

<img alt="image" src="https://github.com/user-attachments/assets/959e189d-1994-499e-9dc0-a52011456e00" />

<img alt="image" src="https://github.com/user-attachments/assets/99872071-541f-4254-8605-50484e082a9c" />

<img alt="image" src="https://github.com/user-attachments/assets/d9f28dc9-b7df-4bbc-83ab-e80f08fe8e1a" />

</details>

# 設定

Cloud Identity（Google Workspace）を **Identity Provider (IdP)** とし、Keycloak を **Service Provider (SP)**（Keycloakの用語では Identity Provider 設定）として OIDC 連携する手順をまとめます。

Google 側では「OAuth 2.0 クライアント ID」を作成し、Keycloak 側でその情報を登録する流れになります。

---

## 1. Google Cloud Console 側の設定 (IdP)

まずは Google 側で連携用の認証情報を作成します。

1.  **[[Google Cloud Console](https://console.cloud.google.com/)](https://console.cloud.google.com/)** にログインし、対象のプロジェクトを選択します。
2.  **[API とサービス] > [認証情報]** へ移動します。
3.  **[認証情報を作成] > [OAuth クライアント ID]** を選択します。
    * *初回の場合、先に「OAuth 同意画面」の設定を求められます。内部ユーザー限定（Internal）か外部（External）かを選択し、アプリ名などを入力してください。*
4.  **アプリケーションの種類** で「ウェブ アプリケーション」を選択します。
5.  **名前** を入力します（例: `Keycloak-OIDC`）。
6.  **承認済みのリダイレクト URI** に、Keycloak のリダイレクト URL を入力します。
    * 形式: `https://<Keycloakのドメイン>/realms/<レルム名>/broker/google/endpoint`
    * *注: Keycloak 側の設定画面（後述）で表示される「Redirect URI」をコピーして貼り付けるのが確実です。*
7.  **[作成]** をクリックし、表示される **クライアント ID** と **クライアント シークレット** を控えておきます。


<details>

<summary>画面イメージ</summary>

<img alt="image" src="https://github.com/user-attachments/assets/025f9f22-b2c5-4e0f-86d1-8bc29854c283" />

<img alt="image" src="https://github.com/user-attachments/assets/50a7de67-bd37-40c9-b326-753e8651ad22" />

- 承認済みのリダイレクトURI：`https://ahoworld.com/realms/test/broker/google/endpoint`

<img alt="image" src="https://github.com/user-attachments/assets/572a54ba-c35b-4a24-93d5-1e35d3e38854" />

</details>

---

## 2. Keycloak 側の設定 (SP)

次に、Keycloak が Google を信頼するように設定します。

1.  Keycloak 管理コンソールにログインし、対象の **Realm** を選択します。
2.  左メニューの **[Identity Providers]** をクリックします。
3.  **[Add provider]** から **[Google]** を選択します。
    * *汎用の OIDC プロバイダーとしても設定可能ですが、Google 専用のプリセットを使う方が属性マッピングが楽です。*
4.  以下の項目を入力します。
    * **Alias**: `google`（ログイン画面のボタンに表示されます）
    * **Client ID**: Google Cloud で取得した「クライアント ID」
    * **Client Secret**: Google Cloud で取得した「クライアント シークレット」
5.  **(任意) Scopes**: `openid profile email` がデフォルトで入っていることを確認します。
6.  **[Save]** をクリックします。

<details>

<summary>画面イメージ</summary>

<img alt="image" src="https://github.com/user-attachments/assets/6255cee3-4812-49b7-82ce-20b9c7289267" />

</details>

---

## 3. 動作確認

1.  Keycloak が保護しているアプリケーションのログイン画面、または Keycloak の Account Console (`https://<domain>/realms/<realm>/account`) にアクセスします。
2.  ログインフォームの横（または下）に **[Google]** ボタンが表示されているはずです。
3.  ボタンをクリックし、Google のログイン画面へ遷移し、認証後に Keycloak に戻ってこれれば成功です。

<details>

<summary>画面イメージ</summary>

<img alt="image" src="https://github.com/user-attachments/assets/c1f263b9-37ae-452a-882c-f2194f0da1f2" />

</details>

---

## 注意点とTips

* **ドメインの制限**: 特定の Google Workspace ドメインのユーザーのみに制限したい場合、Keycloak の Identity Provider 設定の `Hosted Domain` (hd) フィールドにドメイン名（例: `example.com`）を入力してください。
* **属性マッピング**: Google から取得した `hd` (Hosted Domain) や `picture` などの情報を Keycloak のユーザー属性に反映させたい場合は、Identity Provider 設定内の **[Mappers]** タブから設定を追加できます。
* **HTTPS 必須**: Google Cloud のリダイレクト URI は、`localhost` を除き **HTTPS** である必要があります。



この連携において、Cloudflare Tunnel 等を利用してローカルの Keycloak を外部公開している場合は、Google 側のリダイレクト URI がトンネル経由の公開 URL と一致しているか再確認してください。

具体的なマッピング設定や、特定のレルム設定で躓いている箇所はありますか？


