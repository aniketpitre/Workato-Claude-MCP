---
url: 'https://docs.workato.com/en/api-mgmt/custom-domain.md'
description: >-
  Add a custom domain to route Workato API platform endpoints through your
  subdomain, with a Workato-managed or self-managed TLS certificate.
---

# Custom domain for API endpoints

You can use a custom domain to serve your Workato API endpoints from your own subdomain, so API clients call a URL that carries your company name.

For example:

- **Original API URL**: `https://apim.workato.com/boltco/sales-api/get-invoice`
- **Custom domain URL**: `https://api.boltcompany.com/sales-api/get-invoice`

The original URL keeps working alongside the custom domain. You can also choose a Workato-managed or self-managed TLS certificate for the domain. Refer to [Choose a certificate type](#certificate-for-tls) for more information.

Custom domain names in Workato aren't case-sensitive. To serve the API developer portal from your own domain, refer to [Custom domain for the API developer portal](/en/api-mgmt/custom-domain-portal).

> **FEATURE AVAILABILITY**
> 
> API platform custom domains aren't supported in the China data center. This reflects local regulatory requirements and applies to our multi-tenant and [Virtual Private Workato (VPW)](/en/cloud-hosting-editions/hosting-editions#virtual-private-workato) offerings.

## Choose a certificate type

Workato serves your custom domain over HTTPS with a TLS certificate. You choose who issues and renews the certificate when you add the domain. You can [change the certificate type](#change-the-certificate) later without removing the domain.

| Detail | Workato-managed | Self-managed |
| --- | --- | --- |
| Issued by | Workato, through [Let's Encrypt](https://letsencrypt.org/) | A certificate authority of your choice |
| Setup | Enter the domain in Workato, then verify the DNS record at your domain host. | Enter the domain in Workato, upload a certificate and private key as PEM files, then verify the DNS record at your domain host. |
| Renewal | Automatic, one month before the expiration date | Replace the certificate before it expires |
| Choose it if | Your DNS allows Let's Encrypt to issue certificates for your domain | Your security policy doesn't allow third-party certificate authorities (CAs) to issue certificates for your domain |

### Workato-managed certificates

Workato creates a certificate automatically when you add a custom domain and verify its DNS record. Certificates renew automatically one month before the expiration date.

> **CERTIFICATE AUTHORITY AUTHORIZATION (CAA) RECORD**
> 
> Add a CAA record for `letsencrypt.org` if your DNS restricts which certificate authorities can issue certificates for your domain. Refer to the [Let's Encrypt CAA documentation](https://letsencrypt.org/docs/caa) for more information. Alternatively, use a [self-managed certificate](#self-managed-certificates).

### Self-managed certificates

You provide a self-managed certificate as two PEM files:

- **Certificate**: The certificate for your custom domain. Include any intermediate certificates in the same file.
- **Private key**: The private key for that certificate.

## Add a custom domain for API endpoints

Adding a custom domain for API endpoints consists of two parts. Add the domain in Workato, then verify it with a CNAME record at your domain host. Each workspace and environment, such as DEV, TEST, and PROD, has its own custom domain. Managed workspaces under an Automation HQ admin workspace don't inherit the admin workspace's domain.

> **VIRTUAL PRIVATE WORKATO (VPW) CUSTOMERS**
> 
> This feature requires configuration steps that are specific to your Virtual Private Workato (VPW) instance. If you are a VPW customer, refer to your VPW private documentation for the configuration details for your instances.

Complete the following steps to add a custom domain in Workato:

1. Prepare a registered domain and subdomain name. Refer to the [ICANN documentation](https://www.icann.org/resources/pages/register-domain-name-2017-06-20-en) for more information on domain names. For example, `blog.boltcompany.com`.
   
2. Go to **Platform > API platform > Settings > Custom domain**.
   
3. Click **Add domain**.
   
   ![Add custom domain](/assets/add-custom-domain-blank.BbLVOObz.png)_Add custom domain_
   
4. Complete the steps for the **TLS certificate** type you plan to use:
   
   **Workato-managed**
   
   1. Select **Workato-managed** as the **TLS certificate** type.
      
      ![Add domain modal with the Workato-managed certificate type selected](/assets/add-custom-domain-workato-managed.HKPFDAny.png)_Add domain with a Workato-managed certificate_
      
   2. Enter your subdomain name in the **Domain** field.
      
      > **DOMAIN NAME IN USE**
      > 
      > You can't use the same subdomain across Workato environments or features. Use a distinct subdomain for each environment, such as `api-dev.boltcompany.com`, `api-test.boltcompany.com`, and `api.boltcompany.com`.
      
   
   **Self-managed**
   
   1. Select **Self-managed** as the **TLS certificate** type.
      
      ![Add domain modal with the self-managed certificate type selected and PEM files uploaded](/assets/add-custom-domain-self-managed.VCILEcdr.png)_Add domain with a self-managed certificate_
      
   2. Enter your subdomain name in the **Domain** field.
      
      > **DOMAIN NAME IN USE**
      > 
      > You can't use the same subdomain across Workato environments or features. Use a distinct subdomain for each environment, such as `api-dev.boltcompany.com`, `api-test.boltcompany.com`, and `api.boltcompany.com`.
      
   3. Upload the certificate in the **Certificate** field. Refer to [Self-managed certificates](#self-managed-certificates) for what each file must contain.
      
   4. Upload the private key in the **Private key** field.
      
   
5. Click **Add domain**.
   

Refer to [Verify the domain](#verify-the-domain) to finish the setup.

## Verify the domain

You can verify the domain by adding a CNAME record at your domain host that points to the **Value** Workato provides.

Complete the following steps to verify the domain with a CNAME record:

1. Add a CNAME record with your domain host. In Cloudflare, for example, click **Add record**, select `CNAME` as the type, and provide the subdomain name, such as `api` for the domain `boltcompany.com`.
   
   ![Cloudflare DNS management with a CNAME record named api and an empty Target field](/assets/add-cname-record-cloudflare-blank.-O8n8glx.png)_Add a CNAME record in Cloudflare_
   
2. Copy the **Value** from your **Custom domain** settings in Workato. For example, `abcde123456.apim-custom.workato.com`.
   
   ![Copy the Value from your Custom domain settings](/assets/copy-domain-value.CDnpNzWA.png)_Copy the **Value** from your **Custom domain** settings_
   
3. Paste the **Value** in the target field of the CNAME record.
   
   ![Cloudflare DNS management with a CNAME record named api that targets apim-custom.workato.com](/assets/add-cname-record-cloudflare.C8XsZwmr.png)_Completed CNAME record in Cloudflare_
   
4. Save the CNAME record with your domain host.
   

The CNAME record can take up to 24 hours to propagate, depending on your domain host. Refresh the **Custom domain** page to check the status.

Workato starts generating a Workato-managed certificate after it verifies your domain's DNS, which can take anywhere from a few minutes to 24 hours. A self-managed certificate shows as **Valid** in the **SSL certificate** section as soon as you upload it, even while DNS verification is pending.

## Change the certificate

You can check when a certificate expires, replace a self-managed certificate before it expires, or switch the certificate type to change who manages it.

### Certificate renewals

The **SSL certificate** section of the **Custom domain** page shows the certificate type, the **Expiry date**, and the **Next renewal** date.

- **Workato-managed**: Workato renews the certificate for you.
- **Self-managed**: Replace the certificate by the **Next renewal (recommended)** date and before the **Expiry date**, so the domain stays available over HTTPS. Refer to [Replace a self-managed certificate](#replace-a-self-managed-certificate) for the steps.

![SSL certificate section showing a Valid self-managed certificate with its expiry date and next renewal date](/assets/custom-domain-certificate-self-managed.D3pbNba7.png)_SSL certificate section with a self-managed certificate_

### Replace a self-managed certificate

Complete the following steps to replace a self-managed certificate:

1. Go to **Platform > API platform > Settings > Custom domain**.
   
2. In the **SSL certificate** section, click **Replace certificate**.
   
3. Upload the new **Certificate** and **Private key** files.
   
   ![Replace certificate modal with a certificate file and a private key file uploaded](/assets/custom-domain-replace-certificate.BduK1TaW.png)_Replace certificate_
   
4. Click **Replace**.
   

The new certificate takes effect immediately.

### Switch to a self-managed certificate

Complete the following steps to switch to a self-managed certificate:

1. Go to **Platform > API platform > Settings > Custom domain**.
   
2. In the **SSL certificate** section, click **Switch to self-managed**.
   
   ![SSL certificate section showing a Workato-managed certificate with the Switch to self-managed button](/assets/custom-domain-certificate-workato-managed.9B79yzBB.png)_Switch to self-managed_
   
3. Upload the **Certificate** and **Private key** files.
   
   ![Switch to Self-managed modal with a certificate file and a private key file uploaded](/assets/custom-domain-switch-to-self-managed.BI1M1a42.png)_Switch to Self-managed_
   
4. Click **Save**.
   

### Switch to a Workato-managed certificate

You can switch to a Workato-managed certificate to have Workato issue and renew the certificate for you.

> **DOMAIN MAY BE UNAVAILABLE**
> 
> The domain can be unavailable for anywhere from a few minutes up to 24 hours while Workato issues the new certificate.

Confirm that your DNS allows Let's Encrypt to issue certificates for your domain before you switch. Refer to [Workato-managed certificates](#workato-managed-certificates).

Complete the following steps to switch to a Workato-managed certificate:

1. Go to **Platform > API platform > Settings > Custom domain**.
   
2. In the **SSL certificate** section, click **Switch to Workato-managed**.
   
3. In the confirmation popover, click **Change certificate**.
   
   ![Confirmation popover for the switch to a Workato-managed certificate with a Change certificate button](/assets/custom-domain-switch-to-workato-managed.B4I1w0mv.png)_Confirm the switch to Workato-managed_
   

## Delete a custom domain

Complete the following steps to delete a custom domain:

1. Click **Delete** on the top-right of the screen.
   
   ![Custom domain page](/assets/copy-domain-value.CDnpNzWA.png)_Custom domain page_
   
2. Read the notes in the **Delete custom domain?** dialog. Select the checkbox, then click **Delete domain**.
   
   ![Delete custom domain](/assets/remove-custom-domain.99FfJSl_.png)_Delete custom domain_
   

Your APIs default to `apim.workato.com`. Inform the existing users of this API collection about the new domain if you haven't done so already.

## IP addresses for custom domain traffic

Workato routes client traffic to data center-specific IP addresses when using custom domains for API recipes. Refer to [Custom APIM domains and IP addresses](/en/security/ip-allowlists#custom-apim-domains) for more information.

---
