# Okta（無料枠）に登録

https://note.com/oak_gi/n/n886eeef1248b

フリーメール（gmail）は不可

# Okta 管理コンソール

https://integrator-2581354-admin.okta.com/admin/home

## 新しいアプリを作成する
- アプリケーション > アプリケーション > アプリ統合を作成ボタンをクリック

- SAML 2.0 を選択
- 次へをクリック

saml-01.png

- アプリ名：local-keycloak-saml-sp-initiated
- 次へをクリック

saml-02.png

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

saml-03.png

- 終了をクリック

## IdP メタデータ

- 作成したIdP > サインオンタブ
- メタデータのコピー

saml-04.png