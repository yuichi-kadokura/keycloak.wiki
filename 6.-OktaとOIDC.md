# Okta（無料枠）に登録

https://developer.okta.com/signup/

- `Integrator Free Plan` に登録

<details>

<img alt="image" src="https://github.com/user-attachments/assets/2595d8a0-fb78-4f2e-ba41-9b79779e3689" />

</details>

- フリーメール（gmail）は不可
- MFA（多要素認証）として Okta Verify アプリが必要

# Okta 管理コンソール

https://login.okta.com/

## 新しいアプリを作成する
- アプリケーション > アプリケーション > アプリ統合を作成ボタンをクリック

<img alt="image" src="https://github.com/user-attachments/assets/a81d42f7-541c-41ea-b6cd-538c2e567696" />

- OIDC - OpenID Connect にチェック
- Web アプリケーションにチェック

<img alt="image" src="https://github.com/user-attachments/assets/29a68640-c03a-4168-88f3-8205bd99e372" />

- 次へボタンをクリック

- アプリ統合名を入力
  - （例）local-keycloak-oidc
- サインインリダイレクト URI を入力
  - Keycloak の ID プロバイダーの設定の Redirect URI
    - （例）`https://installations-camera-beijing-und.trycloudflare.com/realms/test/broker/okta-oidc/endpoint`
  - または、`*`を有効にする
    - ログインURIリダイレクトのワイルドカード*を許可。にチェック
    - （例）`https://demographic-commissioner-cancelled-liver.trycloudflare.com/*`

<img alt="image" src="https://github.com/user-attachments/assets/0584e8ea-f36d-4cd6-9c56-99e6f924a282" />

- Organizationの​全員に​アクセスを​許可 にチェック
- 保存ボタンをクリック

<img alt="image" src="https://github.com/user-attachments/assets/740967ac-eb55-4054-a77f-29986ba5132a" />

## ディスカバリーエンドポイントの確認

- `{IdPの識別子}/.well-known/openid-configuration` と定められているらしい。
- `https://{{Okta 管理UIドメイン}}/.well-known/openid-configuration
- （例）https://integrator-2581354-admin.okta.com/.well-known/openid-configuration

## クライアント ID とシークレットの確認

- クライアント ID とシークレットをメモ
- クライアント ID
  - （例）`0oa125l5wyysLqlGb698`
- シークレット
  - （例）**************

<img alt="image" src="https://github.com/user-attachments/assets/e57442b1-b7d2-4ad2-9185-e8dde87c3a6f" />

# Keycloak

## ID プロバイダー作成
- Identity providers > Add Provider > OpenID Connect v1.0 をクリック
- Alias を入力
  - （例）`okta-oidc`
- Discovery endpoint にディスカバリーエンドポイント URL を貼り付け
  - （例）https://integrator-2581354-admin.okta.com/.well-known/openid-configuration
- クライアント ID を入力
  - （例）`0oa125l5wyysLqlGb698`
- シークレットを入力
  - （例）**************
- Add ボタンをクリック

<img alt="image" src="https://github.com/user-attachments/assets/df2034b2-7384-4227-b8dd-cacbb9855860" />

## Scopes を設定

- Scopes
  - `openid email`

<img alt="image" src="https://github.com/user-attachments/assets/e708c836-c9ea-48ca-8d46-1deff0f05995" />

## 認証フローの作成
- first login auto link
  - Detect existing broker user
  - Automatically set existing user
- ID プロバイダーの First login flow override に設定

# テスト

- Keycloak にユーザー作成
  - username: test
  - email: 自分のメールアドレス
- Okta にユーザー作成
  - ディレクトリ > ユーザー > ユーザーを追加ボタン
    - 姓：test
    - 名：test
    - ユーザー名：自分のメールアドレス
    - パスワードを設定するにチェック
    - パスワード：
    - ユーザーは​初回の​ログイン時に​パスワードを​変更する​必要が​ありますのチェックを外す
  - アプリケーションを割り当てボタンをクリック

<img alt="oidc-01" src="https://github.com/user-attachments/assets/e53dd548-ad2a-4ab5-ba23-c35f96631dc2" />

  - 作成したアプリケーションの割り当てをクリック

<img alt="oidc-02" src="https://github.com/user-attachments/assets/8cc715d5-a561-4590-8de8-a235ee115399" />

  - 編集して戻るボタンをクリック

<img alt="oidc-03" src="https://github.com/user-attachments/assets/c456b73e-983a-43f8-b067-725196c8dece" />

- テスト実施
  - account-console アクセス
    - （例）https://reporters-michelle-true-tiger.trycloudflare.com/realms/test/account/
  - okta-oidc ボタンをクリック
