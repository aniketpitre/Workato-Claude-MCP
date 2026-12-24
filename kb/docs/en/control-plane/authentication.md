---
url: https://docs.workato.com/en/control-plane/authentication.md
description: >-
  Configure how collaborators sign in to Control plane, including SAML-based SSO
  authentication through your identity provider.
---

# Authentication

Collaborators sign in to Control plane separately from your workspaces, with their email address and password by default. You can enable SAML-based SSO to require collaborators to authenticate through your identity provider (IdP) for all domains or selected domains. You can combine SAML-based SSO with [JIT provisioning](/en/control-plane/jit-provisioning) to automatically create user accounts for collaborators the first time they sign in to Control plane.

## Set up a SAML-SSO provider

Complete the following steps to set up a SAML-SSO provider:

> **NOT FOR WORKFLOW APPS SAML-BASED SSO**
> 
> This documentation is specific to Control plane. Refer to [SAML-based single sign-on authentication](/en/workflow-apps/saml) to configure SAML authentication for [Workflow apps](/en/workflow-apps).

1. Sign in to your Workato account.
   
2. Expand the workspaces menu.
   
3. Click **Control plane**.
   
4. Sign in using your Control plane credentials or SSO.
   
5. Go to **Control plane settings > Authentication**.
   
6. Enable the **SAML-based SSO authentication** toggle.
   
7. Click **\+ Set up identity provider**.
   
   ![Click + Set up identity provider](/assets/setup-identity-provider.DWZkbpZh.png)_Click **\+ Set up identity provider**_
   
8. Enter a name to identify the IdP in the **Identity provider (IdP) name** field.
   
9. Go to the **Enforce SAML authentication for** section and select either **All domains** or **Selected domains**. You must enter multiple domains separated by commas in the **Specify domains** field if you choose **Selected domains**.
   
10. Go to the **SP Entity ID** field and click **Copy**. You must add this value to your IdP to configure SAML SSO.
    
11. Go to the **ACS (Reply) URL** field and click **Copy**. You must add this value to your IdP to configure SAML SSO.
    
12. Go to the **Do you have your identity provider metadata URL?** section and select the option that applies to you.
    
    **Yes: You have your identity provider metadata URL**
    
    1. Select **Yes**.
       
    2. Paste your metadata URL into the **IdP metadata URL** field. Workato uses this URL to automatically import your SAML configuration.
       
       You can find this URL in your IdP's SAML setup:
       
       - **Okta**: Go to your app's **Sign On** tab and scroll to **Metadata URL**. It typically follows this format: `https://{your-okta-domain}/app/{app-name}/{app-id}/sso/saml/metadata`
       - **Microsoft Entra ID**: Go to your app's **Single sign-on** settings and scroll to **SAML Certificates**. The URL is labeled **App Federation Metadata URL** and typically follows this format: `https://login.microsoftonline.com/{tenant-id}/federationmetadata/2007-06/federationmetadata.xml?appid={app-id}`
       - **Google Workspace**: Go to your app's **SSO Configuration** and scroll to **IDP metadata**. Click **Download metadata** to get the XML file, or use the URL directly if your Google admin has published it.
    
    **No: You don't have your identity provider metadata URL**
    
    1. Select **No**.
       
    2. Paste your IdP SSO URL into the **Identity provider single sign-on URL** field.
       
    3. Provide your IdP unique identifier in the **Identity provider issuer** field. This is the Entity ID your IdP uses to identify itself and must match exactly what your IdP is configured to send in SAML assertions.
       
       You can find this value in your IdP's SAML setup instructions:
       
       - **Okta**: Go to your app's **Sign On** tab and click **View SAML setup instructions**. The value is listed as **Identity Provider Issuer** and typically uses the following format: `http://www.okta.com/examplekey123`
       - **Microsoft Entra ID (Azure AD)**: Go to your app's **Single sign-on** settings. The value is listed as **Microsoft Entra Identifier** and typically uses the following format: `https://sts.windows.net/{tenant-id}/`
       - **Google Workspace**: Go to **Apps > Web and mobile apps**, select your app, and open **SSO Configuration**. The value is listed as **Entity ID** and typically uses the following format: `https://accounts.google.com/o/saml2?idpid={idp-id}`
    4. Paste your IdP X509 certificate, including the `-----BEGIN CERTIFICATE-----` and `-----END CERTIFICATE-----` lines in the **X.509 certificate** field. This is the public certificate Workato uses to validate that SAML responses genuinely came from your IdP.
       
       You can find your X509 certificate in your IdP app:
       
       - **Google Workspace**: Go to **Apps > Web and mobile apps**, select your app, and open **SSO Configuration**. Go to the **SSO certificate** section and click **Download certificate**. Open the downloaded `.pem` file in your text editor to copy the certificate.
       - **Microsoft Entra ID**: Go to your Microsoft Entra ID app's **Single sign-on** section. Go to the **SAML Certificates** section and download the **Certificate (Base64)** file. Open the downloaded `.cer` or `.pem` file in your text editor to copy the certificate.
       - **Okta**: Go to your Okta app's **Sign On** tab and scroll to **SAML Signing Certificates**. Click **Actions** next to the active certificate and click **Download certificate**. Open the downloaded `.cer` or `.pem` file in your text editor to copy the certificate.
       - **OneLogin**: Go to the **SSO** section and click **More Actions**. Right-click **SAML Metadata** and select **Copy link address**.
    
13. Click **Setup**.
    

## Configure IdP user access

You must configure your IdP to send the required user attributes in SAML assertions after you complete the SAML-based SSO configuration. Control plane uses these attributes to populate user profiles and manage group memberships.

> **DIRECT SIGN-IN FROM IDP UNSUPPORTED**
> 
> You can't sign in to Workato directly from your IdP. Authentication is only supported when initiated through a conversation in your connected LLM.

Add the following attributes to your IdP's SAML attribute statements:

| Name | Value | Description |
| --- | --- | --- |
| `workato_end_user_name` | `user.displayName` | Maps the user's display name from your IdP to their Control plane profile. |
| `workato_end_user_groups` | `appuser.workato_ end_user_groups` | Maps the user's group memberships from your IdP to Control plane. Required only if you plan to enable [user group syncing](/en/workato-identity/user-group-syncing#enable-user-group-syncing). |

Refer to the following IdP guides for a step-by-step guide on how to configure SAML and SAML attribute statements:

- [Google Workspace](/en/workato-identity/google-workspace-saml-configuration)
- [Microsoft Entra ID](/en/workato-identity/microsoft-entra-id-saml-configuration)
- [Okta SAML configuration](/en/workato-identity/identity-provider-user-access)
- [OneLogin](/en/workato-identity/onelogin-saml-configuration)

### Group role mapping

Map the following group names in your IdP to Control plane roles:

| Group name | Control plane role | Description |
| --- | --- | --- |
| `admin` | Workato Control Plane **Admin** | Grants administrative access to Control plane. |
| `policy admin` | Workato Control Plane **Policy admin** | Grants access to manage policies in Control plane. |
| `auditor` | Workato Control Plane **Auditor** | Grants read-only access to audit information in Control plane. |

## More resources

- [Troubleshoot Microsoft Entra ID errors](/en/workato-identity/saml-sso#group-claims.md)
