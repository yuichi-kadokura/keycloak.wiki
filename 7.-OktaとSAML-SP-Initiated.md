# Okta 管理コンソール

https://login.okta.com/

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
- 名前IDのフォーマット
  - EmailAddress
- アプリケーションのユーザー名
  - メールアドレス

<img alt="image" src="https://github.com/user-attachments/assets/a98bb4b6-38fe-48bd-bc5d-f355f6ada5dc" />

- 終了をクリック

## IdP メタデータの取得

- 作成したIdP > サインオンタブ
- メタデータのコピー

<img alt="saml-04" src="https://github.com/user-attachments/assets/58682973-0f44-44bf-bcd7-cd72ab1e9488" />

# Keycloak

ID プロバイダーを作成

https://github.com/yuichi-kadokura/keycloak/wiki/EntraID%E3%81%A8SAML-SP%E2%80%90Initiated#keycloak と同様

※ NameID policy format は Email になっているはず（Email で紐づけするので変更しないこと）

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

# SAML アサーションのサンプル

<details>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<saml2p:Response Destination="https://ahoworld.com/realms/test/broker/okta-saml-sp/endpoint"
    ID="id-82619932734774766111427483940" InResponseTo="ID_3931dea2-f0d9-4022-b996-0734e92c2238"
    IssueInstant="2026-04-26T00:06:08.932Z" Version="2.0"
    xmlns:saml2p="urn:oasis:names:tc:SAML:2.0:protocol">
    <saml2:Issuer Format="urn:oasis:names:tc:SAML:2.0:nameid-format:entity"
        xmlns:saml2="urn:oasis:names:tc:SAML:2.0:assertion">http://www.okta.com/exk127usthl5h8dhb698</saml2:Issuer>
    <ds:Signature xmlns:ds="http://www.w3.org/2000/09/xmldsig#">
        <ds:SignedInfo>
            <ds:CanonicalizationMethod Algorithm="http://www.w3.org/2001/10/xml-exc-c14n#" />
            <ds:SignatureMethod Algorithm="http://www.w3.org/2001/04/xmldsig-more#rsa-sha256" />
            <ds:Reference URI="#id-82619932734774766111427483940">
                <ds:Transforms>
                    <ds:Transform Algorithm="http://www.w3.org/2000/09/xmldsig#enveloped-signature" />
                    <ds:Transform Algorithm="http://www.w3.org/2001/10/xml-exc-c14n#" />
                </ds:Transforms>
                <ds:DigestMethod Algorithm="http://www.w3.org/2001/04/xmlenc#sha256" />
                <ds:DigestValue>Uz6gNpGHUYyauHijidLC1/Yzo2xH9UDAq9uNfVMewMw=</ds:DigestValue>
            </ds:Reference>
        </ds:SignedInfo>
        <ds:SignatureValue>
            JfjDR/uNzdiOu8s/sik09NV...</ds:SignatureValue>
        <ds:KeyInfo>
            <ds:X509Data>
                <ds:X509Certificate>MIIDtDCCApygAwIBAgIGAZ23s...</ds:X509Certificate>
            </ds:X509Data>
        </ds:KeyInfo>
    </ds:Signature>
    <saml2p:Status xmlns:saml2p="urn:oasis:names:tc:SAML:2.0:protocol">
        <saml2p:StatusCode Value="urn:oasis:names:tc:SAML:2.0:status:Success" />
    </saml2p:Status>
    <saml2:Assertion ID="id-50172738324984635691895097104" IssueInstant="2026-04-26T00:06:08.932Z"
        Version="2.0" xmlns:saml2="urn:oasis:names:tc:SAML:2.0:assertion">
        <saml2:Issuer Format="urn:oasis:names:tc:SAML:2.0:nameid-format:entity"
            xmlns:saml2="urn:oasis:names:tc:SAML:2.0:assertion">
            http://www.okta.com/exk127usthl5h8dhb698</saml2:Issuer>
        <ds:Signature xmlns:ds="http://www.w3.org/2000/09/xmldsig#">
            <ds:SignedInfo>
                <ds:CanonicalizationMethod Algorithm="http://www.w3.org/2001/10/xml-exc-c14n#" />
                <ds:SignatureMethod Algorithm="http://www.w3.org/2001/04/xmldsig-more#rsa-sha256" />
                <ds:Reference URI="#id-50172738324984635691895097104">
                    <ds:Transforms>
                        <ds:Transform
                            Algorithm="http://www.w3.org/2000/09/xmldsig#enveloped-signature" />
                        <ds:Transform Algorithm="http://www.w3.org/2001/10/xml-exc-c14n#" />
                    </ds:Transforms>
                    <ds:DigestMethod Algorithm="http://www.w3.org/2001/04/xmlenc#sha256" />
                    <ds:DigestValue>mKaZAJBvLzgGxkQlm7JxPmaqGhh8kHRlNcNdYWfjLxA=</ds:DigestValue>
                </ds:Reference>
            </ds:SignedInfo>
            <ds:SignatureValue>
                2KJJ5nms5nSmrkVX...</ds:SignatureValue>
            <ds:KeyInfo>
                <ds:X509Data>
                    <ds:X509Certificate>MIIDtDCCApygAwIBAgIGAZ23sl1I...</ds:X509Certificate>
                </ds:X509Data>
            </ds:KeyInfo>
        </ds:Signature>
        <saml2:Subject xmlns:saml2="urn:oasis:names:tc:SAML:2.0:assertion">
            <saml2:NameID Format="urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress">
                yuichi.kadokura@gmail.com</saml2:NameID>
            <saml2:SubjectConfirmation Method="urn:oasis:names:tc:SAML:2.0:cm:bearer">
                <saml2:SubjectConfirmationData
                    InResponseTo="ID_3931dea2-f0d9-4022-b996-0734e92c2238"
                    NotOnOrAfter="2026-04-26T00:11:08.932Z"
                    Recipient="https://ahoworld.com/realms/test/broker/okta-saml-sp/endpoint" />
            </saml2:SubjectConfirmation>
        </saml2:Subject>
        <saml2:Conditions NotBefore="2026-04-26T00:01:08.932Z"
            NotOnOrAfter="2026-04-26T00:11:08.932Z"
            xmlns:saml2="urn:oasis:names:tc:SAML:2.0:assertion">
            <saml2:AudienceRestriction>
                <saml2:Audience>https://ahoworld.com/realms/test</saml2:Audience>
            </saml2:AudienceRestriction>
        </saml2:Conditions>
        <saml2:AuthnStatement AuthnInstant="2026-04-26T00:06:08.398Z"
            SessionIndex="ID_3931dea2-f0d9-4022-b996-0734e92c2238"
            xmlns:saml2="urn:oasis:names:tc:SAML:2.0:assertion">
            <saml2:AuthnContext>
                <saml2:AuthnContextClassRef>
                    urn:oasis:names:tc:SAML:2.0:ac:classes:PasswordProtectedTransport</saml2:AuthnContextClassRef>
            </saml2:AuthnContext>
        </saml2:AuthnStatement>
    </saml2:Assertion>
</saml2p:Response>
```

</details>

# SAML アサーションのプレビュー

- SAML の設定画面からアサーションのプレビューが可能

<details>

- SAML の設定 > 編集 > 次へ > SAML アサーションをプレビュー

<img alt="image" src="https://github.com/user-attachments/assets/b3027a7d-2043-4eb4-a0a3-ae6c825220d7" />

<img alt="image" src="https://github.com/user-attachments/assets/bdd76c7e-5a97-4462-9b88-6368f0fd920b" />

```xml
<?xml version="1.0" encoding="UTF-8"?>
<saml2:Assertion ID="id4367438182302989150995998522" IssueInstant="2026-05-03T07:14:12.435Z" Version="2.0"
    xmlns:saml2="urn:oasis:names:tc:SAML:2.0:assertion">
    <saml2:Issuer Format="urn:oasis:names:tc:SAML:2.0:nameid-format:entity">http://www.okta.com/exk127usthl5h8dhb698</saml2:Issuer>
    <saml2:Subject>
        <saml2:NameID Format="urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress">kadokura-yu@lakeel.com</saml2:NameID>
        <saml2:SubjectConfirmation Method="urn:oasis:names:tc:SAML:2.0:cm:bearer">
            <saml2:SubjectConfirmationData NotOnOrAfter="2026-05-03T07:19:12.436Z" Recipient="https://ahoworld.com/realms/test/broker/okta-saml-sp/endpoint"/>
        </saml2:SubjectConfirmation>
    </saml2:Subject>
    <saml2:Conditions NotBefore="2026-05-03T07:09:12.436Z" NotOnOrAfter="2026-05-03T07:19:12.436Z">
        <saml2:AudienceRestriction>
            <saml2:Audience>https://ahoworld.com/realms/test</saml2:Audience>
        </saml2:AudienceRestriction>
    </saml2:Conditions>
    <saml2:AuthnStatement AuthnInstant="2026-05-03T07:06:52.131Z" SessionIndex="id1777792452435.1024850175">
        <saml2:AuthnContext>
            <saml2:AuthnContextClassRef>urn:oasis:names:tc:SAML:2.0:ac:classes:PasswordProtectedTransport</saml2:AuthnContextClassRef>
        </saml2:AuthnContext>
    </saml2:AuthnStatement>
</saml2:Assertion>
```

</details>
