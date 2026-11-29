# Setup Guidelines PSSO‐IdP‐Proxy Tool ( OpenID Connect ‐ OIDC Workflow )

This guide covers the setup, deployment, and administration of the **OpenID Connect (OIDC) Web-Based Authentication Workflow** using **psso-client-swiftui** and the companion **psso-idp-proxy-server-java** proxy server.

---

## Prerequisites

Before deploying this workflow, ensure your environment meets the following requirements:

- **macOS**: **macOS 27.0+**.
- **MDM Solution**: Any modern MDM solution (Jamf Pro, Microsoft Intune, ManageEngine Endpoint Central, Mosyle, Kandji, SimpleMDM, etc.).
- **Backend Service**: An active deployment of [psso-idp-proxy-server-java](https://github.com/Muthu-Opensource-Solutions/psso-idp-proxy-server-java) (v1.2+) configured with a publicly trusted SSL certificate (Apple System Root CA).
- **Identity Provider (IdP) Support**: Any standard OIDC Identity Provider supporting the standard **Authorization Code Grant** (`grant_type: authorization_code`). This includes **Google Workspace**, **Microsoft Entra ID**, **Okta**, **Ping Identity**, and more.

---

## 1. Deploy the Application Package

Download the latest `.pkg` installer from the [GitHub Releases](https://github.com/Muthu-Opensource-Solutions/psso-client-swiftui/releases) section of this repository and distribute to target Macs via your MDM (Jamf Pro, Intune, Endpoint Central, Mosyle, etc.).

---

## 2. Deploy the MDM Configuration Profile

Deploy a configuration profile (`.mobileconfig`) containing the **Extensible Single Sign-On**, **Associated Domains**, and **Login Window** payloads using your MDM.

### Sample `mobileconfig` (OpenID Workflow)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>PayloadContent</key>
    <array>
        <!-- Platform SSO Extension Payload -->
        <dict>
            <key>AuthenticationMethod</key>
            <string>Password</string>
            <key>ExtensionIdentifier</key>
            <string>com.muthuopensource.psso-client-swiftui.ssoe</string>
            <key>PayloadDisplayName</key>
            <string>SSOE muthuopensource test machine</string>
            <key>PayloadIdentifier</key>
            <string>com.apple.extensiblessoD5AC0626-265B-406F-9497-567D8CD58B0A</string>
            <key>PayloadType</key>
            <string>com.apple.extensiblesso</string>
            <key>PayloadUUID</key>
            <string>CDC67F3E-0687-4796-95B0-A61EF6F3F9A7</string>
            <key>PayloadVersion</key>
            <integer>1</integer>
            <key>TeamIdentifier</key>
            <string>84V944P795</string>
            <key>Type</key>
            <string>Redirect</string>
            <key>URLs</key>
            <array>
                <string>https://<DOMAIN_FQDN>/psso/token</string>
                <string>https://<DOMAIN_FQDN>/psso/jwks</string>
                <string>https://<DOMAIN_FQDN>/psso/nonce</string>
                <string>https://<DOMAIN_FQDN>/psso/key</string>
                <string>https://<DOMAIN_FQDN>/psso/refresh</string>
            </array>
            <key>PlatformSSO</key>
            <dict>
                <!-- Sets Platform SSO Authentication Method to OpenID -->
                <key>AuthenticationMethod</key>
                <string>OpenID</string>
                <!-- Shared device keys enable PSSO 2.0 key services to unlock the Mac -->
                <key>UseSharedDeviceKeys</key>
                <true/>
                <!-- Allows creating on-demand local account upon successful web login -->
                <key>EnableCreateUserAtLogin</key>
                <true/>
                <!-- Required for Simplified PSSO Workflow during Automated Device Enrollment (ADE) -->
                <key>EnableCreateFirstUserDuringSetup</key>
                <true/>
                <key>EnableRegistrationDuringSetup</key>
                <true/>
                <key>NewUserAuthorizationMode</key>
                <string>Standard</string>
                <key>NewUserAuthenticationMethods</key>
                <array>
                    <string>OpenID</string>
                </array>
                <!-- Required for Simplified PSSO Workflow during Automated Device Enrollment (ADE) -->
                <!-- Allowed domains loaded by the macOS login WebKit webview -->
                <key>WebLoginURLAllowList</key>
                <array>
                    <string><DOMAIN_FQDN></string>
                <!-- Add All the Domain names that your OIDC Provider uses to load up the Auth URL -->
                </array>
            </dict>
            <key>ExtensionData</key>
            <dict>
                <key>DOMAIN_FQDN</key>
                <string><DOMAIN_FQDN></string>
            </dict>
            <key>RegistrationToken</key>
            <string><PSSO_HMAC_SECRET_KEY></string>
        </dict>

        <!-- Associated Domains Payload -->
        <dict>
            <key>Configuration</key>
            <array>
                <dict>
                    <key>ApplicationIdentifier</key>
                    <string>84V944P795.com.muthuopensource.psso-client-swiftui</string>
                    <key>AssociatedDomains</key>
                    <array>
                        <!-- Add ?mode=managed if domain cannot be reached by Apple CDNs, remove ?mode=managed if public -->
                        <string>authsrv:<DOMAIN_FQDN></string>
                    </array>
                    <key>EnableDirectDownloads</key>
                    <true/>
                </dict>
            </array>
            <key>PayloadDisplayName</key>
            <string>Associated Domains</string>
            <key>PayloadIdentifier</key>
            <string>com.apple.associated-domains.A285336E-DF6D-4C3C-922D-78C026A56197</string>
            <key>PayloadType</key>
            <string>com.apple.associated-domains</string>
            <key>PayloadUUID</key>
            <string>A285336E-DF6D-4C3C-922D-78C026A56197</string>
            <key>PayloadVersion</key>
            <integer>1</integer>
        </dict>

        <!-- Login Window Payload: Enables "Other Users" option on macOS Login Window -->
        <dict>
            <key>PayloadDescription</key>
            <string>Enables the Other user option on the macOS login window</string>
            <key>PayloadDisplayName</key>
            <string>Login Window</string>
            <key>PayloadIdentifier</key>
            <string>com.example.loginwindow.otherusers</string>
            <key>PayloadOrganization</key>
            <string>IT Administration</string>
            <key>PayloadType</key>
            <string>com.apple.loginwindow</string>
            <key>PayloadUUID</key>
            <string>3F8A9C2E-7B1D-4E5A-9F0C-1D2E3F4A5B6C</string>
            <key>PayloadVersion</key>
            <integer>1</integer>
            <key>SHOWFULLNAME</key>
            <false/>
            <key>SHOWOTHERUSERS_MANAGED</key>
            <true/>
        </dict>
    </array>
    <key>PayloadDisplayName</key>
    <string>SSOE</string>
    <key>PayloadIdentifier</key>
    <string>mdscentral.CDC67F3E-0687-4796-95B0-A61EF6F3F9A7</string>
    <key>PayloadScope</key>
    <string>System</string>
    <key>PayloadType</key>
    <string>Configuration</string>
    <key>PayloadUUID</key>
    <string>0DC6670F-F853-49CB-91B3-1C5ECB5D3F46</string>
    <key>PayloadVersion</key>
    <integer>1</integer>
</dict>
</plist>
```

### Configuration Notes

- **`<DOMAIN_FQDN>`**: The Fully Qualified Domain Name of your `psso-idp-proxy-server-java` instance (e.g., `psso.example.com`).
- **`<PSSO_HMAC_SECRET_KEY>`**: The shared HMAC secret string configured on `psso-idp-proxy-server-java` via `PSSO_HMAC_SECRET_KEY`.
- **`PlatformSSO > AuthenticationMethod`**: Set to **`OpenID`**. This tells macOS to launch Web-Based Authentication using the OAuth authorization code grant flow instead of asking for a static password.
- **`UseSharedDeviceKeys`**: **Must be set to `true`**. Enables macOS to unlock using Secure Enclave hardware-bound keys via the Platform SSO 2.0 key service.
- **`EnableCreateUserAtLogin`**: Set to **`true`** to allow users to create an on-demand local account upon successful web login.
- **`EnableCreateFirstUserDuringSetup` & `EnableRegistrationDuringSetup`**: Set both to **`true`** for the **Simplified PSSO Workflow** (Automated Device Enrollment / Setup Assistant). This allows macOS Setup Assistant to register the device and create the primary user account using IdP web authentication out of the box.
- **`NewUserAuthenticationMethods`**: Set to `["OpenID"]` to enforce cloud identity web authentication for newly provisioned accounts.
- **`NewUserAuthorizationMode`**: Specifies whether the provisioned local account is `Standard` or `Admin`.
- **`WebLoginURLAllowList`**: Specifies the list of host domains that the native WebKit login window is allowed to navigate to. Include your `<DOMAIN_FQDN>` and your IdP login domains (e.g., `accounts.google.com`, `accounts.google.co.in` for Google Workspace; or `login.microsoftonline.com` for Entra ID).
- **`SHOWOTHERUSERS_MANAGED`**: Set to **`true`** in the `com.apple.loginwindow` payload. This displays the "Other..." user button on the macOS login window, allowing users to initiate on-demand cloud identity logins.

---


> [!IMPORTANT]
>
> ### Simplified PSSO Deployment Guidelines
>
> To successfully use the **Simplified PSSO Workflow** with Automated Device Enrollment (ADE / Apple Business Manager):
>
> 1. Assign both the **Application Package (`psso-client-swiftui.pkg`)** and this **MDM Configuration Profile (`.mobileconfig`)** to install during the **Awaiting Configuration** state before Setup Assistant completes.
> 2. During Setup Assistant, macOS will pause at "Awaiting Configuration", install the app package and Platform SSO profile, and then launch the Platform SSO authentication pane Completes Registration with psso-client-swiftui and makes way for Creating your First Identity Provider Sycned Account

---

## 3. Visual Walkthrough (Admin & User Experience)

Below is the complete enrollment and web-based login lifecycle experienced by IT administrators and end users:

### 1) Device Registration

When the MDM configuration profile is pushed, macOS initiates device registration with the Platform SSO extension:

<p align="center">
  <img src="https://raw.githubusercontent.com/Muthu-Opensource-Solutions/psso-client-swiftui/dev_v_1.3/docs/images/device-registration-1.png" alt="Device Registration Notification" width="600" />
</p>

The user is prompted to register the Mac with the enterprise identity platform:

<p align="center">
  <img src="https://raw.githubusercontent.com/Muthu-Opensource-Solutions/psso-client-swiftui/dev_v_1.3/docs/images/device-registration-2-openid.png" alt="Device Registration Prompt (OpenID)" width="480" />
</p>

The device hardware keys and identity are verified:

<p align="center">
  <img src="https://raw.githubusercontent.com/Muthu-Opensource-Solutions/psso-client-swiftui/dev_v_1.3/docs/images/device-registration-3.png" alt="Device Registration Details" width="480" />
</p>

---

### 2) User Registration

The user signs in to link their local macOS account with their Identity Provider (IdP) account:and completes the OpenID authentication flow to register their identity:

<p align="center">
  <img src="https://raw.githubusercontent.com/Muthu-Opensource-Solutions/psso-client-swiftui/dev_v_1.3/docs/images/user-registration-2-openid.png" alt="User Registration (OpenID)" width="480" />
</p>

---

### 3) OpenID Web-Based Authentication (Login Window)

At the macOS login window or lock screen, users authenticate directly through their Identity Provider's interactive webview:

<p align="center">
  <img src="https://raw.githubusercontent.com/Muthu-Opensource-Solutions/psso-client-swiftui/dev_v_1.3/docs/images/openid-authentication.png" alt="OpenID Web-Based Authentication" width="600" />
</p>

### 4) Key Exchange

The client performs secure, hardware-bound cryptographic key exchange with the companion proxy server:

<p align="center">
  <img src="https://raw.githubusercontent.com/Muthu-Opensource-Solutions/psso-client-swiftui/dev_v_1.3/docs/images/key-exchange.png" alt="Key Exchange" width="480" />
</p>

---

### 5) Completion

Registration completes successfully, binding the user and device to the Platform SSO extension:

<p align="center">
  <img src="https://raw.githubusercontent.com/Muthu-Opensource-Solutions/psso-client-swiftui/dev_v_1.3/docs/images/completion.png" alt="Registration Completion" width="480" />
</p>

---

- Users sign in directly against Google Workspace, Microsoft Entra ID, Okta, or other OIDC providers.
- Full support for interactive MFA (push notifications, SMS, TOTP), Passkeys / WebAuthn hardware keys, and Conditional Access policies.
- Once authenticated, macOS unlocks the machine using Secure Enclave hardware-bound keys via the Platform SSO 2.0 key service.

---

### 6) Users & Groups Pane

In **System Settings > Users & Groups**, the local user account displays the active Platform SSO badge and enrollment status:

<p align="center">
  <img src="https://raw.githubusercontent.com/Muthu-Opensource-Solutions/psso-client-swiftui/dev_v_1.3/docs/images/users-groups-pane-openid.png" alt="Users and Groups Pane (OpenID)" width="500" />
</p>

---

## 4. Workflow Demos

Watch the end-to-end video demonstration of this workflow in action:

- 🎬 **[Device Registration and Login Window Demo](https://workdrive.zohoexternal.in/file/trc2xfe39422df80640e8b457ff65ce70794c)**  
  *Demonstrates device & user registration, WebKit webview authentication at the macOS login window, and unlocking the Mac via the Platform SSO 2.0 key service.*

*(Additional demos, including the Simplified PSSO Automated Device Enrollment workflow, will be added soon.)*

# Ready-to-Use Test Configuration Profile (Google OIDC Evaluation)

> [!TIP]
> **Instant Evaluation Available**:  
> You can test the **OpenID Connect (OIDC) Web-Based Authentication workflow with Google** immediately without standing up your own proxy server or configuring a Google Cloud Console application.  
> 
> Deploy the **[Test profile](https://github.com/Muthu-Opensource-Solutions/psso-client-swiftui/blob/dev_v_1.3/docs/mdm-profiles/Google%20OpenID%20-%20PSSO%20-%20muthu-opensource-solutions.duckdns.org.mobileconfig)** below to your test Mac (running **macOS 27.0** or later) along with the `psso-client-swiftui.pkg` installer. It is pre-configured to connect to our public evaluation proxy server (`muthu-opensource-solutions.duckdns.org`). that has active deployment of companion server 

---

