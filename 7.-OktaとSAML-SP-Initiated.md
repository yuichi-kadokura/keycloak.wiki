# Okta（無料枠）に登録

https://note.com/oak_gi/n/n886eeef1248b

フリーメール（gmail）は不可

# Okta 管理コンソール

https://integrator-2581354-admin.okta.com/admin/home

## 新しいアプリを作成する
- アプリケーション > アプリケーション > アプリ統合を作成ボタンをクリック

- SAML 2.0 を選択
- 次へをクリック

<img alt="saml-01" src="https://github.com/user-attachments/assets/59e2fa18-d76b-4954-a996-e685b6ab4eeb" />

- アプリ名：local-keycloak-saml-sp-initiated
- 次へをクリック

<img alt="saml-02" src="https://github.com/user-attachments/assets/c0d73c1c-e57c-4ef5-8b90-4e0eca79888e" />

- シングルサインオンURL
  - Keycloak ID プロバイダーの Redirect URL（ACS）
  - https://{{Keycloak ドメイン}}/realms/{{レルム}}/broker/{{IdPエイリアス}}/endpoint
  - （例）https://excellence-serum-cell-lbs.trycloudflare.com/realms/test/broker/okta-saml-sp/endpoint
- オーディエンスURI（SPエンティティID）
  - Keycloak ID プロバイダーの Service provider entity ID 
  - https://{{Keycloak ドメイン}}/realms/{{レルム}}
  - （例）https://excellence-serum-cell-lbs.trycloudflare.com/realms/test
- アプリケーションのユーザー名
  - メールアドレス

<img alt="saml-03" src="https://github.com/user-attachments/assets/d5a6d16e-5ad2-4727-ba56-1bcb300dd362" />

- 終了をクリック

## IdP メタデータの取得

- 作成したIdP > サインオンタブ
- メタデータのコピー

<img alt="saml-04" src="https://github.com/user-attachments/assets/58682973-0f44-44bf-bcd7-cd72ab1e9488" />

# Keycloak

ID プロバイダーを作成

https://github.com/yuichi-kadokura/keycloak/wiki/EntraID%E3%81%A8SAML-SP%E2%80%90Initiated#keycloak と同様

# テスト

ユーザーとアプリケーションを紐づけること

https://github.com/yuichi-kadokura/keycloak/wiki/Okta%E3%81%A8OIDC#%E3%83%86%E3%82%B9%E3%83%88 と同様

# トラブルシューティング

## `Login timeout. Please sign in again.` エラーとなったとき

<img width="636" height="316" alt="image" src="https://github.com/user-attachments/assets/938bd23e-b1ff-4d49-ba4e-552f496d7e69" />

- Keycloakのエラーログを確認
- ブラウザの開発者ツールで SAML アサーションを解析
- Entity ID が間違っていないか？
  - Keycloak と IdP の Entity ID は完全一致している必要がある
    - 今回はこれが原因。IdP の設定の URL 末尾に `/` が余計についていた
  - Okta では Entity ID のことを `オーディエンス制限` と呼ぶ

<img alt="image" src="https://github.com/user-attachments/assets/edea5894-ae3c-493f-bca8-435702160426" />

<img alt="image" src="https://github.com/user-attachments/assets/308c7443-3338-4696-bad2-ecc1ec5f1521" />


