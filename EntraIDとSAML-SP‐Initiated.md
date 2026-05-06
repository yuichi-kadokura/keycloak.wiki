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

<img alt="image" src="https://github.com/user-attachments/assets/545d84b1-24ba-4150-bf9a-0f2a4db0ac32" />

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

# SAML アサーションのサンプル

<details>

```xml
<samlp:Response ID="_a4e8e970-1096-4721-8e42-e6f6595d6643" Version="2.0"
    IssueInstant="2026-04-25T14:12:53.060Z"
    Destination="https://ahoworld.com/realms/test/broker/entraid-sp/endpoint"
    InResponseTo="ID_c533baf9-1fd2-4e3c-8599-58e8d7bd97e4"
    xmlns:samlp="urn:oasis:names:tc:SAML:2.0:protocol">
    <Issuer xmlns="urn:oasis:names:tc:SAML:2.0:assertion">
        https://sts.windows.net/611b6ff7-09b5-4894-b120-7f915564d3a3/</Issuer>
    <samlp:Status>
        <samlp:StatusCode Value="urn:oasis:names:tc:SAML:2.0:status:Success" />
    </samlp:Status>
    <Assertion ID="_beb96101-a8e0-4364-a52e-a71091c70b00" IssueInstant="2026-04-25T14:12:53.054Z"
        Version="2.0" xmlns="urn:oasis:names:tc:SAML:2.0:assertion">
        <Issuer>https://sts.windows.net/611b6ff7-09b5-4894-b120-7f915564d3a3/</Issuer>
        <Signature xmlns="http://www.w3.org/2000/09/xmldsig#">
            <SignedInfo>
                <CanonicalizationMethod Algorithm="http://www.w3.org/2001/10/xml-exc-c14n#" />
                <SignatureMethod Algorithm="http://www.w3.org/2001/04/xmldsig-more#rsa-sha256" />
                <Reference URI="#_beb96101-a8e0-4364-a52e-a71091c70b00">
                    <Transforms>
                        <Transform Algorithm="http://www.w3.org/2000/09/xmldsig#enveloped-signature" />
                        <Transform Algorithm="http://www.w3.org/2001/10/xml-exc-c14n#" />
                    </Transforms>
                    <DigestMethod Algorithm="http://www.w3.org/2001/04/xmlenc#sha256" />
                    <DigestValue>pDUMQJkzefyBjE/ctp5Rr1Gq14ehlDUwHmgv/GMws6Q=</DigestValue>
                </Reference>
            </SignedInfo>
            <SignatureValue>
                OJNXuWxiXeu2wpE/F2oLRe...
            </SignatureValue>
            <KeyInfo>
                <X509Data>
                    <X509Certificate>
                        MIIC8DCCAdigAwIBA...
                    </X509Certificate>
                </X509Data>
            </KeyInfo>
        </Signature>
        <Subject>
            <NameID Format="urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress">
                yuichi.kadokura@gmail.com</NameID>
            <SubjectConfirmation Method="urn:oasis:names:tc:SAML:2.0:cm:bearer">
                <SubjectConfirmationData InResponseTo="ID_c533baf9-1fd2-4e3c-8599-58e8d7bd97e4"
                    NotOnOrAfter="2026-04-25T15:12:52.972Z"
                    Recipient="https://ahoworld.com/realms/test/broker/entraid-sp/endpoint" />
            </SubjectConfirmation>
        </Subject>
        <Conditions NotBefore="2026-04-25T14:07:52.972Z" NotOnOrAfter="2026-04-25T15:12:52.972Z">
            <AudienceRestriction>
                <Audience>https://ahoworld.com/realms/test</Audience>
            </AudienceRestriction>
        </Conditions>
        <AttributeStatement>
            <Attribute Name="http://schemas.microsoft.com/identity/claims/tenantid">
                <AttributeValue>611b6ff7-09b5-4894-b120-7f915564d3a3</AttributeValue>
            </Attribute>
            <Attribute Name="http://schemas.microsoft.com/identity/claims/objectidentifier">
                <AttributeValue>c70e086c-364b-40c8-b3b0-8b66dc52469c</AttributeValue>
            </Attribute>
            <Attribute Name="http://schemas.microsoft.com/identity/claims/displayname">
                <AttributeValue>角倉 優一</AttributeValue>
            </Attribute>
            <Attribute Name="http://schemas.microsoft.com/identity/claims/identityprovider">
                <AttributeValue>live.com</AttributeValue>
            </Attribute>
            <Attribute Name="http://schemas.microsoft.com/claims/authnmethodsreferences">
                <AttributeValue>
                    http://schemas.microsoft.com/ws/2008/06/identity/authenticationmethod/password</AttributeValue>
                <AttributeValue>http://schemas.microsoft.com/claims/multipleauthn</AttributeValue>
                <AttributeValue>
                    http://schemas.microsoft.com/ws/2008/06/identity/authenticationmethod/unspecified</AttributeValue>
            </Attribute>
            <Attribute Name="http://schemas.xmlsoap.org/ws/2005/05/identity/claims/givenname">
                <AttributeValue>優一</AttributeValue>
            </Attribute>
            <Attribute Name="http://schemas.xmlsoap.org/ws/2005/05/identity/claims/surname">
                <AttributeValue>角倉</AttributeValue>
            </Attribute>
            <Attribute Name="http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress">
                <AttributeValue>yuichi.kadokura@gmail.com</AttributeValue>
            </Attribute>
            <Attribute Name="http://schemas.xmlsoap.org/ws/2005/05/identity/claims/name">
                <AttributeValue>
                    yuichi.kadokura_gmail.com#EXT#@yuichikadokuragmail177.onmicrosoft.com</AttributeValue>
            </Attribute>
        </AttributeStatement>
        <AuthnStatement AuthnInstant="2026-04-25T14:12:52.972Z"
            SessionIndex="_beb96101-a8e0-4364-a52e-a71091c70b00">
            <AuthnContext>
                <AuthnContextClassRef>urn:oasis:names:tc:SAML:2.0:ac:classes:Password</AuthnContextClassRef>
            </AuthnContext>
        </AuthnStatement>
    </Assertion>
</samlp:Response>
```

</details>


