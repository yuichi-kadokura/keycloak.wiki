# Okta（無料枠）に登録

https://note.com/oak_gi/n/n886eeef1248b

フリーメール（gmail）は不可

# Okta 管理コンソール

https://integrator-2581354-admin.okta.com/admin/home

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
  - （例）`https://demographic-commissioner-cancelled-liver.trycloudflare.com/*`

<img alt="image" src="https://github.com/user-attachments/assets/0584e8ea-f36d-4cd6-9c56-99e6f924a282" />

- Organizationの​全員に​アクセスを​許可 にチェック
- 保存ボタンをクリック

<img alt="image" src="https://github.com/user-attachments/assets/740967ac-eb55-4054-a77f-29986ba5132a" />

## ディスカバリーエンドポイント

- https://{{Okta 管理UIドメイン}}
https://[integrator-2581354-admin.okta.com/.well-known/openid-configuration](https://integrator-2581354-admin.okta.com/.well-known/openid-configuration)

