# IdP Initiated SSO のクライアント URL 名
- IdP Initiated SSO のクライアント URL 名を決める
  - （例）`dummy-client`

# SPデータ取得
- 応答 URL (Assertion Consumer Service URL) の取得
  - Identity providers > Add SAML provider をクリック
  - Alias を入力
    - （例）`entraid`
  - 応答 URL (Assertion Consumer Service URL) の値＋`/clients/`＋IdP Initiated SSO のクライアント URL 名を作成
     - （例）https://reporters-michelle-true-tiger.trycloudflare.com/realms/test/broker/entraid/endpoint/clients/dummy-client

# Microsoft Entra 管理センター

## エンタープライズ アプリ作成

- 左メニューから エンタープライズアプリ > すべてのアプリケーション > 新しいアプリケーション

<img alt="image" src="https://github.com/user-attachments/assets/491db1ef-5ecc-4440-9240-41377ab198c8" />

## 独自のアプリケーションの作成

<img alt="image" src="https://github.com/user-attachments/assets/fd2496c5-50c3-49eb-a840-e4d16d429401" />

## アプリケーションの名前を入力
  - （例）`local-keycloak-idp-initiated`
- ギャラリーに見つからないその他のアプリケーションを統合します（ギャラリー以外）にチェック
- 作成ボタンをクリック

<img alt="image" src="https://github.com/user-attachments/assets/5a832f21-d1fc-4f64-b7f5-0a983d13e4ff" />

## シングルサインオンの設定

- 作業の開始をクリック

<img alt="image" src="https://github.com/user-attachments/assets/fc84e79c-e5ce-44b1-ba29-7fc8dfeecec9" />

- SAML をクリック

<img alt="image" src="https://github.com/user-attachments/assets/d941ff4d-82c8-4324-939c-cbb2bdc3ef16" />

- 基本的な SAML 構成の編集をクリック

<img alt="image" src="https://github.com/user-attachments/assets/c49b9b43-1de5-4286-8d3d-f37ccd59d6ce" />

- 識別子（エンティティID）と応答 URL (Assertion Consumer Service URL) の設定
  - 識別子（エンティティID）：KeycloakのSPデータ取得で作成した 応答 URL (Assertion Consumer Service URL) の値＋`/clients/dummy-client` を設定
  - 応答 URL (Assertion Consumer Service URL) ：同上
    - （例）https://reporters-michelle-true-tiger.trycloudflare.com/realms/test/broker/entraid/endpoint/clients/dummy-client

<img alt="image" src="https://github.com/user-attachments/assets/d944189b-dfab-4685-8e73-222d6b034516" />

## 一意のユーザー識別子に email を設定

- 属性とクレームの編集をクリック

<img alt="image" src="https://github.com/user-attachments/assets/e3120eae-3207-4943-a75e-87175487704c" />

- ソース属性に `user.mail` を指定して保存ボタンをクリック

<img alt="image" src="https://github.com/user-attachments/assets/53aeb9e3-0bc6-43b7-aa15-48bb5d2e1fc2" />

## IdPメタデータのコピー
- SAML 証明書 > アプリのフェデレーション メタデータ URL をクリックしてコピー
  - （またはフェデレーション メタデータ XML をダウンロード）

<img alt="image" src="https://github.com/user-attachments/assets/5732f537-2429-4134-8cd0-cf3b9d4735ae" />

# Keycloak

## ID プロバイダー作成
- Identity providers > Add SAML provider をクリック
- Alias を入力
  - （例）`entraid`
- SAML entity descriptor にアプリのフェデレーション メタデータ URL を貼り付け

<img alt="image" src="https://github.com/user-attachments/assets/29417099-3b50-4ff9-a9b3-f56a020a3713" />

- Add ボタンをクリック

## ID プロバイダーの設定

- NameID policy format を `Unspecified` にする
- （任意）Validate Signatures をオンにする

## 認証フローの作成
- first login auto link
  - Detect existing broker user
  - Automatically set existing user

<img alt="image" src="https://github.com/user-attachments/assets/ead50a74-0176-41ba-9e16-c1db17c2eb50" />

- ID プロバイダーのFirst login flow override に設定

# Keyclaok に クライアントを作成

## SP メタデータのエクスポート
- ID プロバイダーの `SAML 2.0 Service Provider Metadata` リンクを右クリックして保存

## メタデータの修正
- SingleLogoutService の Location の値に `/clients/dummy-client` を追記
- SingleLogoutService を削除
- Entity
```diff
<md:EntityDescriptor xmlns="urn:oasis:names:tc:SAML:2.0:metadata"
    xmlns:md="urn:oasis:names:tc:SAML:2.0:metadata"
    xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion" xmlns:ds="http://www.w3.org/2000/09/xmldsig#"
-    entityID="https://reporters-michelle-true-tiger.trycloudflare.com/realms/test"
+    entityID="https://reporters-michelle-true-tiger.trycloudflare.com/realms/test/broker/entraid/endpoint/clients/dummy-client"
    ID="ID_6e40ff46-17c5-4dd4-a6e9-9c8f79f83e75">
    <md:SPSSODescriptor protocolSupportEnumeration="urn:oasis:names:tc:SAML:2.0:protocol"
        AuthnRequestsSigned="false" WantAssertionsSigned="false">
-        <md:SingleLogoutService Binding="urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect"
-            Location="https://reporters-michelle-true-tiger.trycloudflare.com/realms/test/broker/entraid/endpoint"></md:SingleLogoutService>
-        <md:SingleLogoutService Binding="urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST"
-            Location="https://reporters-michelle-true-tiger.trycloudflare.com/realms/test/broker/entraid/endpoint"></md:SingleLogoutService>
        <md:NameIDFormat>urn:oasis:names:tc:SAML:1.1:nameid-format:unspecified</md:NameIDFormat>
        <md:AssertionConsumerService Binding="urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST"
-            Location="https://reporters-michelle-true-tiger.trycloudflare.com/realms/test/broker/entraid/endpoint"
+            Location="https://reporters-michelle-true-tiger.trycloudflare.com/realms/test/broker/entraid/endpoint/clients/dummy-client"
            isDefault="true" index="1"></md:AssertionConsumerService>
        <md:AssertionConsumerService Binding="urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect"
-            Location="https://reporters-michelle-true-tiger.trycloudflare.com/realms/test/broker/entraid/endpoint"
+            Location="https://reporters-michelle-true-tiger.trycloudflare.com/realms/test/broker/entraid/endpoint/clients/dummy-client"
            index="2"></md:AssertionConsumerService>
        <md:AssertionConsumerService Binding="urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Artifact"
-            Location="https://reporters-michelle-true-tiger.trycloudflare.com/realms/test/broker/entraid/endpoint"
+            Location="https://reporters-michelle-true-tiger.trycloudflare.com/realms/test/broker/entraid/endpoint/clients/dummy-client"
            index="3"></md:AssertionConsumerService>
    </md:SPSSODescriptor>
</md:EntityDescriptor>
```

## クライアントの作成
- 上記で修正した SP メタデータをインポートしてクライアントを作成
- IDP-Initiated SSO URL name に `dummy-client` を設定
- Advanced > Assertion Consumer Service POST Binding URL に `https://www.jwt.io/ja` を設定

# テスト
- Keycloak にユーザー作成
  - username: test
  - email: 自分のメールアドレス
- Entra ID にユーザー作成（不要？）
- テスト実施
  - Entra ID でシングルサインオンをテスト

<img alt="image" src="https://github.com/user-attachments/assets/d38a6770-620f-4018-b63e-b9b7766a06c1" />


