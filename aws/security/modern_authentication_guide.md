---
title: "The Complete Guide to Modern Authentication: SSO, SAML, OAuth 2.0, OIDC, Social Login, and AWS Auth"
date: 2026-12-28
tags: [aws, security, authentication]
publish: true
---

# The Complete Guide to Modern Authentication: SSO, SAML, OAuth 2.0, OIDC, Social Login, and AWS Auth

Whether you are integrating an enterprise portal with Shibboleth, enabling Single Sign-On (SSO) across multiple company apps, adding a "Sign in with Google" button to a React app, or calling an AWS REST API from Python, every modern authentication system relies on the exact same core blueprint.

Once you separate the **roles** from the **protocols** and **transport headers**, modern identity architecture stops feeling like alphabet soup.

## 1. What is Single Sign-On (SSO) and How Does It Work?

**Single Sign-On (SSO)** is an authentication capability that lets a user log in **once** with a single set of credentials (such as their corporate username, password, and MFA) and seamlessly access multiple independent applications without re-entering their password.

### The Two-Session Secret Behind SSO

SSO works because there are actually **two layers of browser sessions** at play:

1. **The Central IdP Session:** When you first log into your Identity Provider (like Shibboleth, Okta, or Google), the IdP sets a central session cookie on its own domain (e.g., `sso.example.edu`).
2. **Individual App Sessions:** When you later open a second application (like your HR portal or AWS Console), that app redirects your browser to the IdP. Because your browser already carries the IdP's central session cookie, the IdP skips the password prompt, immediately issues a fresh signed token for the second app, and logs you right in.

## 2. The Universal Blueprint: Two Roles, Many Names

In every identity architecture, two distinct systems split the work:

1. **The Login Server:** Checks the user's password against a directory, handles Multi-Factor Authentication (MFA), manages the central SSO session, and issues a signed digital proof of identity.
2. **Your Application:** Protects your business logic, validates the digital proof from the Login Server, and creates a local session or grants resource access.

Different standards use different vocabulary for these exact same roles:

| Plain English Role | SAML 2.0 Term | OAuth 2.0 / OIDC Term | What It Actually Does |
|---|---|---|---|
| **The Login Server** | **Identity Provider (IdP)** | **Authorization Server / OpenID Provider (OP)** | Talks to LDAP/AD, displays the login screen, and issues signed tokens. |
| **Your Application** | **Service Provider (SP)** | **Client / Relying Party (RP)** | Redirects unauthenticated users, verifies tokens, and grants access. |
| **The User Database** | **User Store / Directory** | **Identity Store** | Holds usernames, hashed passwords, emails, and group memberships. |

> **Why is an SP / Client Required?** An IdP only answers one question: *"Who is this person?"* It knows nothing about your application's internal pages, permissions, or database. The **SP (or OIDC Client)** is a reusable model, often implemented via drop-in libraries or web server modules, that intercepts unauthenticated visitors, handles the cryptographic handshake with the IdP, and translates verified identity claims into a local application session.

## 3. Where User Credentials Live (LDAP & Directories)

A common misconception is that moving from SAML to OAuth 2.0 or OpenID Connect replaces **LDAP** or **Active Directory**. It does not.

- **LDAP / Active Directory stays strictly behind the Login Server (IdP).**
- Your application **never** connects to LDAP, never sees the user's password, and never handles password resets.
- **Client ID & Client Secret are NOT user credentials.** They are your *application's* username and password so the Login Server knows which app is requesting a login. When the human user types their credentials into the Login Server's screen, the Login Server validates them against LDAP behind the scenes.

## 4. App Registration: SAML vs. OAuth 2.0 / OIDC

Before a user can log in, your application must be registered with the Login Server so rogue websites cannot spoof login requests. Only the format of that trust configuration changes across protocols:

| Protocol | How the App is Named | How the App Proves Its Identity | How It Is Registered on the IdP |
|---|---|---|---|
| **SAML 2.0** | **EntityID** (a unique URI/URL) | **X.509 Certificate** (asymmetric public/private keys) | Exchanging **XML Metadata** files |
| **OAuth 2.0 / OIDC** | **Client ID** (a public string) | **Client Secret** (or **PKCE** for mobile/SPAs) | Entering ID/Secret in a JSON/database registry |

## 5. OAuth 2.0 vs. OpenID Connect (OIDC)

OAuth 2.0 and OpenID Connect are almost always mentioned together because **OIDC is a thin identity layer built directly on top of OAuth 2.0**:

| Standard | Core Purpose | Token Issued | Real-World Analogy |
|---|---|---|---|
| **OAuth 2.0** | **Authorization** (Permissions) | **Access Token**: lets App A call APIs on your behalf (e.g., *"Read Google Calendar"*). Does **not** prove who you are. | A **hotel keycard**: it opens Room 302, even though the door lock has no idea what your name is. |
| **OpenID Connect (OIDC)** | **Authentication** (Login / Identity) | **ID Token (JWT)**: signed JSON proving *who* logged in (`sub`, `name`, `email`). This is the true replacement for SAML. | A **passport / driver's license**: it explicitly proves your identity. |

## 6. Claims, Scopes, and Other Terms Decoded

### What is a Claim?

A **claim** is one statement about the user (or about the token itself), written as a name and a value: `"email": "maria@example.edu"`. It is called a *claim* because the IdP is **asserting** it. Your app believes it only after checking the token's signature, issuer, audience, and expiry.

SAML has the same idea under a different name: an **attribute** inside the assertion.

Here is what the inside (payload) of an ID Token looks like once decoded. Every line is a claim:

```json
{
  "iss": "https://sso.example.edu",
  "sub": "a1b2c3d4",
  "aud": "hr-portal-client-id",
  "iat": 1798488000,
  "exp": 1798491600,
  "nonce": "n-0S6_WzA2Mj",
  "name": "Maria Lopez",
  "email": "maria@example.edu",
  "groups": ["Data-Engineers"]
}
```

| Claim | Meaning | What Your App Does With It |
|---|---|---|
| `iss` (issuer) | Which IdP created the token | Checks it is the IdP you trust |
| `sub` (subject) | The user's stable, unique ID at that IdP | Uses it, together with `iss`, as the key for the user record (emails can change) |
| `aud` (audience) | Which app the token was made for | Rejects the token if it is not your Client ID |
| `iat` / `exp` | Issued-at and expiry times (Unix seconds) | Rejects expired tokens |
| `nonce` | Random value your app sent in the login request | Checks it matches, to block replayed tokens |
| `name`, `email` | Profile details | Displays them or fills in the profile |
| `groups` | Group memberships (a common custom claim, not part of the OIDC standard) | Maps groups to roles in your app |

### Claims vs. Scopes vs. Roles vs. Permissions

These four are easy to mix up:

| Term | Question It Answers | Example |
|---|---|---|
| **Scope** | What is the app *asking for*? | `openid email profile` |
| **Claim** | What does the token *say* about the user? | `"email": "maria@example.edu"` |
| **Role** | What job does the user have *in this system*? | `DataEngineerRole` |
| **Permission** | What exact action is allowed? | `s3:GetObject` |

They connect in order: the app requests the `email` **scope**, the IdP returns the `email` **claim**, and your app (or AWS) maps claims such as `groups` to a **role**, which carries the **permissions**.

### Quick Glossary

| Term | Plain English Meaning |
|---|---|
| **Authentication (AuthN)** | Proving *who you are*. |
| **Authorization (AuthZ)** | Deciding *what you may do*. |
| **Principal** | The identity making a request: a user, an app, or an AWS role. |
| **Assertion** | SAML's signed XML statement about the user. It plays the same part as the ID Token in OIDC. |
| **JWT (JSON Web Token)** | A compact token format with three parts: `header.payload.signature`. Usually signed but **not encrypted**, so anyone holding it can read the claims. |
| **Opaque Token** | A random-looking string with no readable content. The API must ask the IdP what it means. |
| **Access / ID / Refresh Token** | Access: call an API. ID: tell your app who logged in. Refresh: get new tokens without another login. |
| **Authorization Code** | A short-lived, one-time code that the app's backend exchanges for tokens. |
| **Redirect URI / ACS URL** | The pre-registered address the IdP sends the browser back to (OIDC / SAML name for the same idea). |
| **State** | A random value sent with the login request and checked on return, to block forged logins (CSRF). |
| **Front-Channel / Back-Channel** | Front: messages passed through the browser. Back: direct server-to-server calls. |
| **Metadata / Discovery Document** | The IdP's published settings: SAML XML metadata, or OIDC's `/.well-known/openid-configuration`. |
| **JWKS (JSON Web Key Set)** | The IdP's public keys, published at a URL so apps can verify JWT signatures. |
| **Trust Policy** | The part of an AWS IAM Role that says *who may assume it*. Separate permission policies say what the role can do. |
| **Federation** | Trusting another organization's IdP to log users in, instead of creating separate accounts. |
| **SCIM** | A standard for syncing users and groups between systems, so accounts are created and removed automatically. |

## 7. End-to-End Login Flows (Including the Browser)

In all web-based SSO flows, the **Browser** acts as the courier shuttling redirects between your Application and the Login Server.

### Flow A: SAML 2.0 (100% Browser-Mediated)

1. **User → Browser → App (SP):** User visits the app. The SP sees no local session.
2. **SP → Browser → IdP:** The SP creates an XML **AuthnRequest** (with its **EntityID**) and redirects (`HTTP 302`) the browser to the IdP.
3. **IdP → Browser → User:** The IdP verifies the EntityID against its **XML Metadata** and renders the login page (or skips it if the central IdP SSO cookie is already active).
4. **User → Browser → IdP ↔ LDAP:** User submits credentials. The IdP verifies them against **LDAP / Active Directory** and pulls user attributes.
5. **IdP → Browser:** The IdP creates an XML **SAML Assertion**, signs it with its **Private X.509 Key**, and returns an HTML page with an auto-submitting hidden form.
6. **Browser → SP (Front-Channel POST):** JavaScript in the browser automatically `POST`s the signed XML directly to the SP's Assertion Consumer Service (ACS) URL.
7. **SP → Browser → User:** The SP verifies the XML signature using the IdP's **Public Certificate**, sets a local session cookie, and grants access.

### Flow B: OAuth 2.0 + OIDC (Browser + Secure Back-Channel)

1. **User → Browser → App (Client):** User clicks **Log In**.
2. **App → Browser → IdP (OP):** App redirects (`HTTP 302`) the browser to the IdP with its **Client ID**, `redirect_uri`, and `scope=openid profile email`.
3. **IdP → Browser → User:** IdP validates the **Client ID** and displays the login prompt.
4. **User → Browser → IdP ↔ LDAP:** User enters credentials; IdP verifies them against **LDAP / Active Directory**.
5. **IdP → Browser → App:** IdP sets a central SSO cookie and redirects the browser back to the app's `redirect_uri` with a short-lived, one-time **Authorization Code**.
6. **App ↔ IdP (Direct Server-to-Server Back-Channel):** Invisible to the browser, the app's backend sends the **Authorization Code + Client ID & Client Secret** directly to the IdP's token endpoint. The IdP returns the **ID Token (JWT)** and **Access Token**.
7. **App → Browser → User:** App verifies the JWT signature, reads the user's identity, sets a local session cookie, and loads the dashboard.

### Flow C: Social Login ("Sign in with Google / Amazon / Apple")

When you add **"Sign in with Google"** or **"Login with Amazon"**, you are simply using **OAuth 2.0 + OIDC** where a tech giant acts as the Login Server instead of your internal Shibboleth or LDAP server:

1. **Developer Pre-Setup:** You register your app in the Google Cloud Console or Amazon Developer Portal to get a **Client ID** and **Client Secret**, and whitelist your callback URL.
2. **User → Browser → Your App:** User clicks **"Sign in with Google"**.
3. **Your App → Browser → Google (IdP):** Browser redirects to Google's authorization endpoint carrying your **Client ID** and requested scopes (`openid email profile`).
4. **User → Browser → Google's User Store:** Google checks if the user is already signed into Chrome/Gmail. If not, Google prompts for their Google password and Passkey/2FA (stored in Google's cloud directory, not your LDAP).
5. **Google → Browser (Consent Screen):** If it's the user's first time, Google asks: *"Allow [Your App] to view your email and basic profile?"*
6. **Google → Browser → Your App:** Google redirects the browser back to your `redirect_uri` with an **Authorization Code**.
7. **Your App ↔ Google (Back-Channel):** Your backend swaps the code + **Client Secret** for Google's signed **ID Token (JWT)** and **Access Token**.
8. **Your App → Browser → User:** Your app verifies Google's signature on the JWT, looks up the user in your app's database by the token's stable `sub` claim (creating a new user record if needed, known as **Just-in-Time Provisioning**), and logs the user in.

## 8. AWS SSO (IAM Identity Center) vs. AWS IAM Identity Providers

AWS offers **two distinct ways** to connect external identities into AWS, and both rely on **AWS STS (Security Token Service)** under the hood to generate temporary credentials:

### Option 1: AWS IAM Identity Center (Formerly "AWS SSO")

*Recommended for multi-account and workforce SSO.*

**AWS IAM Identity Center** is AWS's centralized SSO portal and Identity Broker designed to manage human access across **multiple AWS accounts** and cloud applications (like Salesforce, Jira, or Slack) from a single login page.

- **How it connects to your IdP:** You connect your corporate IdP (such as **Shibboleth IdP**, **Okta**, **Microsoft Entra ID**, or **Google Workspace**) to IAM Identity Center *once* via SAML 2.0 (plus optional **SCIM** for automatic user/group syncing).
- **How permissions work (Permission Sets):** Instead of maintaining separate SAML metadata and IAM roles manually inside 50 different AWS accounts, you define **Permission Sets** centrally in IAM Identity Center and assign LDAP/IdP groups to specific AWS accounts.
- **What happens at login:** The user visits the AWS Access Portal, logs in via Shibboleth/Okta, sees a tile list of every AWS account and role they can access, and clicks one. IAM Identity Center has already provisioned a matching IAM Role in that account, and uses **AWS STS** behind the scenes to issue temporary credentials for the Console or AWS CLI (`aws sso login`).

### Option 2: Direct AWS IAM Identity Providers

*Single-account federation and workloads.*

Configured directly inside an individual AWS account's **IAM → Identity Providers** menu, this approach connects that single account directly to an external IdP:

- **SAML 2.0 Identity Providers:** You upload your Shibboleth IdP's **XML Metadata** into IAM (where AWS uses `EntityID` `urn:amazon:webservices`).
- **OpenID Connect (OIDC) Identity Providers:** You register an IdP's Issuer URL and **Client ID** (Audience) in IAM. This is the standard pattern for **GitHub Actions**, **Kubernetes (EKS) IRSA**, and **Google login** to access AWS resources without hardcoded keys.

### How Role Mapping & AWS STS Work Under the Hood

Neither IAM Identity Center nor direct IAM Identity Providers grant permissions directly; both act as a **trust bridge** allowing **AWS STS** to **assume an IAM Role** and issue temporary AWS credentials. The diagram shows the direct IAM SAML path:

```text
[1. Human + Browser] ──(Username/Password)──> [2. Shibboleth IdP] <──> [LDAP / AD]
                                                      │
                                            Signed SAML Assertion
                                            (with Role ARN Attribute)
                                                      ▼
[4. Python / CLI]    <──(Temp STS Keys)───── [3. AWS IAM + STS]
    │ • AccessKeyId (ASIA...)                   (Validates IdP signature,
    │ • SecretAccessKey                          checks Role Trust Policy,
    │ • SessionToken                             handles AssumeRoleWithSAML)
    │
    ▼ (Signs HTTP request with HMAC-SHA256)
[5. AWS REST API (e.g., S3)]
    Headers sent:
    • Authorization: AWS4-HMAC-SHA256 ...
    • x-amz-security-token: <SessionToken>
```

1. **IdP Injects the Mapped Role ARN (Direct IAM SAML):** When a user logs into Shibboleth, it looks up their LDAP groups (e.g., `CN=Data-Engineers`) and injects a SAML attribute (`https://aws.amazon.com/SAML/Attributes/Role`) pairing the **IAM Role ARN** with the **IAM Identity Provider ARN** (`arn:aws:iam::123456789012:role/DataEngineerRole,arn:aws:iam::123456789012:saml-provider/ShibbolethIdP`).
2. **AWS Validates the Trust Policy:** The target IAM Role (`DataEngineerRole`) must have a **Trust Policy** explicitly allowing `sts:AssumeRoleWithSAML` (or `sts:AssumeRoleWithWebIdentity` for OIDC) from that exact IdP ARN.
3. **AWS STS Issues Temporary Keys:** AWS verifies both the IdP's signature and the Role Trust Policy, then returns three temporary credentials valid for 15 minutes to 12 hours (1 hour by default, capped by the role's maximum session duration):
   - `AccessKeyId` (starts with `ASIA...` for temporary session credentials)
   - `SecretAccessKey`
   - `SessionToken`

| Feature | AWS IAM Identity Center (AWS SSO) | Direct AWS IAM Identity Provider |
|---|---|---|
| **Scope** | Organization-wide (dozens/hundreds of AWS accounts + SaaS apps) | Single AWS account per configuration |
| **Primary Use Case** | Human workforce SSO (Console + `aws sso login` CLI) | Workloads (GitHub Actions, EKS OIDC) or single-account SAML |
| **Permission Management** | Centralized **Permission Sets** assigned to groups | Individual **IAM Roles** & Trust Policies per account |
| **Underlying Credential Engine** | **AWS STS** (`ASIA...` temporary credentials) | **AWS STS** (`AssumeRoleWithSAML` / `AssumeRoleWithWebIdentity`) |

### Where Does Amazon Cognito Fit?

The two options above sign people and workloads in to **AWS**. **Amazon Cognito** solves a different problem: signing customers in to **an app you build**.

A **Cognito User Pool** is AWS's hosted **OpenID Connect provider**. Only the hosting is AWS-specific; the protocol is the same standard OIDC that Google and Okta use. In Flow C, replace Google with Cognito and the steps are the same: redirect to login, get a code, and exchange it for an ID Token and Access Token.

The difference is **whose users they are**. With Google, people sign in with an existing Google account. With Cognito, you get your own private user list, without building sign-up, password storage, password reset, or MFA yourself.

**Example:** you build a recipe app.

1. Maria clicks **Sign up**, and Cognito stores her account and password.
2. When she logs in, Cognito checks the password and gives your app an **ID Token** saying "this is Maria".
3. Your app verifies the token and lets her in.

Your app does not have to run on AWS for this to work. A User Pool can also act as an **Identity Broker**, accepting logins from Google, Apple, Amazon, or any SAML/OIDC provider, while your app only ever deals with Cognito's tokens.

**Cognito Identity Pools** are a separate, optional feature, and this part really is AWS-specific. An Identity Pool is not a login system: it swaps a login token for **temporary AWS keys**, so Maria's phone could, for example, upload a photo straight to S3. If your app never calls AWS services directly from the browser or phone, you can ignore it.

### Who Signs In to What?

| Service | Who Signs In | What They Get Into |
|---|---|---|
| **IAM Identity Center** (formerly AWS SSO) | Your own workforce | Your company's AWS accounts, plus business apps like Salesforce or Slack |
| **IAM Identity Provider** | Mostly software, such as GitHub Actions or EKS workloads; sometimes employees, through SAML | One specific AWS account |
| **Cognito User Pool** | Customers of an app you build | Your app |
| **Cognito Identity Pool** (optional add-on) | Users of your app, after they log in | Specific AWS services, called directly from the browser or phone |

**Example:** Acme runs a recipe app on AWS.

- **Priya, an Acme engineer,** signs in with her Acme Okta login through **IAM Identity Center** to manage Acme's AWS accounts.
- **Acme's GitHub Actions pipeline** uses an **IAM Identity Provider** to deploy the app without stored AWS keys.
- **Maria, a customer,** signs in to the recipe app through **Cognito**. She never sees AWS.

> **"External" does not mean "another company".** In "external identity provider", *external* means the login system is **outside AWS**, such as your company's own Okta or Shibboleth. People from other companies, such as contractors or partners, can be given access to your AWS accounts too, usually by adding them to your identity provider or setting up a cross-account IAM role, but that is a less common case.

## 9. REST APIs & Python `requests` Authentication Headers

Once an application or script holds tokens or STS keys, it attaches them to HTTP calls using one of two distinct header patterns:

### Pattern A: Standard OAuth 2.0 / OIDC REST APIs (`Authorization: Bearer`)

When calling standard web APIs (Google APIs, Microsoft Graph, or a backend protected by Shibboleth OIDC), you pass the **Access Token** directly in the `Authorization` header. The ID Token is meant for your app itself, not for calling APIs.

```python
import requests

headers = {
    "Authorization": f"Bearer {oidc_access_token}",
    "Accept": "application/json"
}
response = requests.get("https://api.example.com/v1/profile", headers=headers)
```

**Why `Bearer`?** Literally *"grant access to the bearer of this token."* The API validates the token, either by checking the IdP's signature (JWT access tokens) or by asking the IdP about it (opaque access tokens), and then processes the request.

### Pattern B: AWS REST APIs (`Authorization: AWS4-HMAC-SHA256` / SigV4)

AWS REST APIs (S3, EC2, DynamoDB) **do not accept `Bearer` tokens**. Instead of sending your `SecretAccessKey` across the wire, AWS requires **Signature Version 4 (SigV4)**:

1. Your client hashes the HTTP request (URL, query parameters, signed headers, timestamp, and payload body).
2. It signs that hash locally via **HMAC-SHA256**, using a key derived from your `SecretAccessKey`.
3. It sends the signature, timestamp, and `SessionToken` in custom headers (automatically generated by `boto3` or `requests-aws4auth`):

```http
GET /report.pdf HTTP/1.1
Host: my-bucket.s3.us-west-2.amazonaws.com
x-amz-content-sha256: <SHA256_Hash_of_Payload>
x-amz-date: 20261228T201600Z
x-amz-security-token: <Temporary_STS_SessionToken>
Authorization: AWS4-HMAC-SHA256 Credential=ASIA.../20261228/us-west-2/s3/aws4_request, SignedHeaders=host;x-amz-content-sha256;x-amz-date;x-amz-security-token, Signature=<Computed_HMAC_Hash>
```

### Header Formats at a Glance

| System / Protocol | HTTP Header Used | What Goes Inside |
|---|---|---|
| **OAuth 2.0 / OIDC APIs** | `Authorization: Bearer <token>` | The raw **Access Token** from your IdP/Google. |
| **SAML 2.0 (Browser)** | *No API Header* (uses `Cookie`) | Browser sends SAML XML via `POST`; SP sets a local session `Cookie`. |
| **AWS REST APIs (SigV4)** | `Authorization: AWS4-HMAC-SHA256 ...`<br>`x-amz-security-token: <token>` | A cryptographic **HMAC signature** of the request + your temporary **STS SessionToken** (never the raw secret key). |
| **AWS API Gateway (JWT Authorizer)** | `Authorization: Bearer <token>` | When configured with an **OIDC/JWT Authorizer**, AWS API Gateway accepts standard OAuth `Bearer` tokens directly. |

## 10. Critical Security & Architecture Nuances

- **Public Clients & PKCE (Mobile & Single-Page Apps):** A React frontend or iOS app runs on the user's device, meaning a **Client Secret** cannot be kept secret. Modern OIDC solves this using **PKCE (Proof Key for Code Exchange)**: the app generates a random secret on the fly for every login attempt, proving to the IdP that the app exchanging the code is the exact same app that initiated the login.
- **Single Logout (SLO) is Hard:** Logging out of an application only clears that app's local cookie. Because the user still has an active session cookie on the **IdP**, clicking "Log In" again will immediately log them back in without a password. True Single Logout requires coordinated back-channel or front-channel logout calls across every open app.
- **Token Lifetimes & Refresh Tokens:** ID Tokens and Access Tokens are intentionally short-lived (often 5 to 60 minutes) so stolen tokens expire quickly. In OAuth/OIDC, apps use a long-lived **Refresh Token** on the backend to silently request fresh Access Tokens without interrupting the user.
- **Identity Federation (Brokering):** Many enterprises place an Identity Broker (like **Keycloak**, **Okta**, **Auth0**, or **AWS IAM Identity Center**) in front of their apps. The app only speaks OIDC or SAML to the broker, while the broker bridges multiple backends, letting employees log in via **Shibboleth/LDAP** and external partners log in via **Google or Microsoft Entra ID**.

## 11. Real-World Tech Stack & Provider Ecosystem

| Layer | Open-Source / Self-Hosted | Commercial / Cloud SaaS |
|---|---|---|
| **Enterprise IdP / OP** | **Shibboleth IdP** (SAML + OIDC plugin), **Keycloak**, **Authentik**, **Gluu** | **Okta**, **Microsoft Entra ID** (Azure AD), **Auth0**, **Ping Identity**, **OneLogin**, **Amazon Cognito User Pools** (customer logins) |
| **Social IdPs (OIDC/OAuth)** | — | **Google Identity**, **Login with Amazon (LwA)**, **Sign in with Apple**, **GitHub** |
| **Cloud SSO / Identity Brokers** | **Keycloak**, **Dex** | **AWS IAM Identity Center (AWS SSO)**, **Amazon Cognito User Pools**, **Okta**, **Microsoft Entra ID** |
| **User Directories** | **OpenLDAP**, **FreeIPA**, **Samba AD** | **Microsoft Active Directory**, **JumpCloud**, **Google Cloud Identity** |
| **SAML SP Middleware** | **Shibboleth SP** (Apache/IIS), **mod_auth_mellon** | Built natively into SaaS platforms (Salesforce, Zoom, Slack, AWS IAM) |
| **App-Level Libraries** | **Spring Security** (Java), **Passport.js** (Node), **Authlib** (Python), **NextAuth / Auth.js** | **Okta SDKs**, **Auth0 SDKs**, **Firebase Auth**, **AWS Amplify** (for Cognito) |
| **AWS REST / Auth SDKs** | `requests-aws4auth` (Python), `aws4` (Node.js) | **AWS SDK (`boto3`)**, **AWS CLI (`aws sso login`)**, **AWS STS** |
