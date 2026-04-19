# Microsoft Entra 管理センター

## エンタープライズ アプリ作成

- 左メニューから エンタープライズアプリ > すべてのアプリケーション > 新しいアプリケーション

<img alt="image" src="https://github.com/user-attachments/assets/491db1ef-5ecc-4440-9240-41377ab198c8" />

## 独自のアプリケーションの作成

<img alt="image" src="https://github.com/user-attachments/assets/fd2496c5-50c3-49eb-a840-e4d16d429401" />

## アプリケーションの名前を入力
  - （例）`local-keycloak-sp-initiated`
- ギャラリーに見つからないその他のアプリケーションを統合します（ギャラリー以外）にチェック
- 作成ボタンをクリック

<img alt="image" src="https://github.com/user-attachments/assets/5a832f21-d1fc-4f64-b7f5-0a983d13e4ff" />

## シングルサインオンの設定

- 作業の開始をクリック

<img alt="image" src="https://github.com/user-attachments/assets/fc84e79c-e5ce-44b1-ba29-7fc8dfeecec9" />

- SAML をクリック

<img alt="image" src="https://github.com/user-attachments/assets/d941ff4d-82c8-4324-939c-cbb2bdc3ef16" />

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
  - （例）`entraid-sp`
- SAML entity descriptor にアプリのフェデレーション メタデータ URL を貼り付け

<img alt="image" src="https://github.com/user-attachments/assets/29417099-3b50-4ff9-a9b3-f56a020a3713" />

- Add ボタンをクリック

## ID プロバイダーの設定

- NameID policy format を `Unspecified` にする
- ~~（任意）Validate Signatures をオンにする~~
  - 不要？オンにすると署名チェックでエラー

## 認証フローの作成
- first login auto link
  - Detect existing broker user
  - Automatically set existing user

<img alt="image" src="https://github.com/user-attachments/assets/ead50a74-0176-41ba-9e16-c1db17c2eb50" />

- ID プロバイダーの First login flow override に設定

## SP メタデータのエクスポート
- ID プロバイダーの `SAML 2.0 Service Provider Metadata` リンクを右クリックして保存

# Entra ID
## SP メタデータのインポート
- メタデータ ファイルをアップロードするをクリック

<img width="2544" height="1336" alt="image" src="https://github.com/user-attachments/assets/545d84b1-24ba-4150-bf9a-0f2a4db0ac32" />

- エクスポートした SP メタデータを指定してアップロード
- 保存

# テスト
- Keycloak にユーザー作成
  - username: test
  - email: 自分のメールアドレス
- Entra ID にユーザー作成（不要？）
- テスト実施
  - account-console アクセス
    - （例）https://reporters-michelle-true-tiger.trycloudflare.com/realms/test/account/
  - entraid-sp ボタンをクリック






