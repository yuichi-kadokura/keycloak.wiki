# SPデータ取得
- 応答 URL (Assertion Consumer Service URL) の取得
  - Identity providers > Add SAML provider をクリック
  - Alias を入力
    - （例）`entraid`
  - 応答 URL (Assertion Consumer Service URL) の値＋`/clients/dummy-client` を作成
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
  - 両方ともKeycloakのSPデータ取得で作成した 応答 URL (Assertion Consumer Service URL) の値＋`/clients/dummy-client` を設定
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

<img width="2544" height="1336" alt="image" src="https://github.com/user-attachments/assets/5732f537-2429-4134-8cd0-cf3b9d4735ae" />

# Keycloak

## ID プロバイダー作成
- Identity providers > Add SAML provider をクリック
- Alias を入力
  - （例）`entraid`
- SAML entity descriptor にアプリのフェデレーション メタデータ URL を貼り付け

<img width="2544" height="1336" alt="image" src="https://github.com/user-attachments/assets/29417099-3b50-4ff9-a9b3-f56a020a3713" />

- Add ボタンをクリック

## ID プロバイダーの設定

- NameID policy format を `Unspecified` にする
- （任意）Validate Signatures をオンにする

## 認証フローの作成
- first login auto link
  - Detect existing broker user
  - Automatically set existing user

<img width="2544" height="1336" alt="image" src="https://github.com/user-attachments/assets/ead50a74-0176-41ba-9e16-c1db17c2eb50" />

- ID プロバイダーのFirst login flow override に設定





