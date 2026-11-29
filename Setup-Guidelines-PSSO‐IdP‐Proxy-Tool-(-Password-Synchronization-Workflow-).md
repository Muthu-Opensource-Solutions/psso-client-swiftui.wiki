# Setup Guidelines PSSO‐IdP‐Proxy Tool ( Password Synchronization Workflow )

This guide covers the setup, deployment, and administration of the **Password Synchronization Workflow** using **psso-client-swiftui** and the companion **psso-idp-proxy-server-java** proxy server.

---

## Prerequisites

Before deploying this workflow, ensure your environment meets the following requirements:

- **macOS**: macOS 15.0 or later.
- **MDM Solution**: Any modern MDM solution (Jamf Pro, Microsoft Intune, ManageEngine Endpoint Central, Mosyle, Kandji, SimpleMDM, etc.).
- **Backend Service**: An active deployment of [psso-idp-proxy-server-java](https://github.com/Muthu-Opensource-Solutions/psso-idp-proxy-server-java) configured with a publicly trusted SSL certificate (Apple System Root CA).
- **Identity Provider (IdP) Support**: Your Identity Provider must support the OAuth 2.0 **Resource Owner Password Credentials Grant** (`grant_type: password` / ROPG). Examples include Auth0, OneLogin, Keycloak, AWS Cognito, and PingFederate.

---

## 1. Deploy the Application Package

1. Download the latest `.pkg` installer from the [GitHub Releases](https://github.com/Muthu-Opensource-Solutions/psso-client-swiftui/releases) section of this repository and distribute to target Macs via your MDM (Jamf Pro, Intune, Endpoint Central, Mosyle, etc.).

---

## 2. Deploy the MDM Configuration Profile

Deploy a configuration profile (`.mobileconfig`) containing the **Extensible Single Sign-On** and **Associated Domains** payloads using your MDM.

### Sample `mobileconfig`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>PayloadContent</key>
    <array>
        <!-- Platform SSO Payload -->
        <dict>
            <key>AuthenticationMethod</key>
            <string>Password</string>
            <key>ExtensionIdentifier</key>
            <string>com.muthuopensource.psso-client-swiftui.ssoe</string>
            <key>PayloadDisplayName</key>
            <string>SSOE muthuopensource</string>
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
                <key>AuthenticationMethod</key>
                <string>Password</string>
                <key>UseSharedDeviceKeys</key>
                <true/>
                <!-- Set to true to create On-Demand Local Account from macOS Login Window -->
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
                    <string>Password</string>
                </array>
                <!-- Required for Simplified PSSO Workflow during Automated Device Enrollment (ADE) -->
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
                        <!-- Add ?mode=managed if domain cannot be reached by Apple CDNs, you can remove ?mode=managed if <DOMAIN_FQDN> is reachable through internet -->
                        <string>authsrv:<DOMAIN_FQDN>?mode=managed</string>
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
- **`UseSharedDeviceKeys`**: **Must be set to `true`**.
- **`EnableCreateUserAtLogin`**:
  - Set to **`true`** to allow users to create an on-demand local account directly from the macOS login window using their corporate credentials.
  - Set to **`false`** if you only want to sync passwords for existing local accounts.
- **`EnableCreateFirstUserDuringSetup` & `EnableRegistrationDuringSetup`**:
  - Set both to **`true`** for the **Simplified PSSO Workflow** (Automated Device Enrollment / Setup Assistant).
  - This allows macOS Setup Assistant to intercept the initial "Create a Computer Account" screen and register the device and primary user account using IdP credentials.
- **`NewUserAuthenticationMethods`**: Defines the authentication methods available for newly provisioned users (`Password`).
- **`NewUserAuthorizationMode`**: Specifies whether the provisioned local account is `Standard` or `Admin`.
- **`mode=managed` (Internal Networks)**: If your proxy server is hosted on an internal network or intranet and cannot be reached by Apple's public CDN servers, configure `authsrv:<DOMAIN_FQDN>?mode=managed` and ensure `<key>EnableDirectDownloads</key><true/>` is present. This instructs macOS to fetch the association file directly from your server. *(Details on serving `apple-app-site-association` are documented in the [server repository](https://github.com/Muthu-Opensource-Solutions/psso-idp-proxy-server-java)).*

---

> [!IMPORTANT]
> ### Simplified PSSO Deployment Guidelines
> To successfully use the **Simplified PSSO Workflow** with Automated Device Enrollment (ADE / Apple Business Manager):
> 1. Assign both the **Application Package (`psso-client-swiftui.pkg`)** and this **MDM Configuration Profile (`.mobileconfig`)** to install during the **Awaiting Configuration** state before Setup Assistant completes.
> 2. During Setup Assistant, macOS will pause at "Awaiting Configuration", install the app package and Platform SSO profile, and then launch the Platform SSO authentication pane Completes Registration with psso-client-swiftui and makes way for Creating your First Identity Provider Sycned Account
---

## 3. Visual Walkthrough (Admin & User Experience)

Below is the complete enrollment and synchronization lifecycle experienced by IT administrators and end users:

### 1) Device Registration

When the MDM configuration profile is pushed, macOS initiates device registration with the Platform SSO extension:

<p align="center">
  <img src="https://raw.githubusercontent.com/Muthu-Opensource-Solutions/psso-client-swiftui/dev_v_1.3/docs/images/device-registration-1.png" alt="Device Registration Notification" width="600" />
</p>

The user is prompted to register the Mac with the enterprise identity platform:

<p align="center">
  <img src="https://raw.githubusercontent.com/Muthu-Opensource-Solutions/psso-client-swiftui/dev_v_1.3/docs/images/device-registration-2.png" alt="Device Registration Prompt" width="480" />
</p>

The device hardware keys and identity are verified:

<p align="center">
  <img src="https://raw.githubusercontent.com/Muthu-Opensource-Solutions/psso-client-swiftui/dev_v_1.3/docs/images/device-registration-3.png" alt="Device Registration Details" width="480" />
</p>

---

### 2) User Registration

The user signs in to link their local macOS account with their Identity Provider (IdP) account:

<p align="center">
  <img src="https://raw.githubusercontent.com/Muthu-Opensource-Solutions/psso-client-swiftui/dev_v_1.3/docs/images/user-registration-1.png" alt="User Registration Welcome" width="600" />
</p>

The user provides their IdP credentials for authentication:

<p align="center">
  <img src="https://raw.githubusercontent.com/Muthu-Opensource-Solutions/psso-client-swiftui/dev_v_1.3/docs/images/user-registration-2.png" alt="User Registration Credentials" width="480" />
</p>

---

### 3) Key Exchange

The client performs secure, hardware-bound cryptographic key exchange with the companion proxy server:

<p align="center">
  <img src="https://raw.githubusercontent.com/Muthu-Opensource-Solutions/psso-client-swiftui/dev_v_1.3/docs/images/key-exchange.png" alt="Key Exchange" width="480" />
</p>

---

### 4) Completion

Registration completes successfully, binding the user and device to the Platform SSO extension:

<p align="center">
  <img src="https://raw.githubusercontent.com/Muthu-Opensource-Solutions/psso-client-swiftui/dev_v_1.3/docs/images/completion.png" alt="Registration Completion" width="480" />
</p>

---

### 5) Password Sync

Password synchronization is now active between the Identity Provider and the local macOS account:

<p align="center">
  <img src="https://raw.githubusercontent.com/Muthu-Opensource-Solutions/psso-client-swiftui/dev_v_1.3/docs/images/password-sync.png" alt="Password Synchronization Notification" width="600" />
</p>

- The user's Identity Provider (IdP) password is synchronized to their local macOS user account.
- If the user changes their password in the IdP portal, they can seamlessly sync the new password to their Mac by entering the **new IdP password at the macOS login window**. Platform SSO verifies the new password against the IdP via the proxy server and automatically updates the local account password and unlocks the keychain.

---

### 6) Users & Groups Pane

In **System Settings > Users & Groups**, the local user account displays the active Platform SSO badge and enrollment status:

<p align="center">
  <img src="https://raw.githubusercontent.com/Muthu-Opensource-Solutions/psso-client-swiftui/dev_v_1.3/docs/images/users-groups-pane.png" alt="Users and Groups Pane" width="500" />
</p>

---

## 4. Workflow Demos

Watch the end-to-end video demonstrations of this workflow in action:

- 🎬 **[Password Synchronization Demo](https://workdrive.zohoexternal.in/file/45kaacd44b05964e24104b104e3be431ee18b)**  
  *Demonstrates continuous password synchronization between the Identity Provider and the local macOS user account.*

- 🎬 **[JIT Account Creation & Shared Deployment Workflow Demo](https://workdrive.zohoexternal.in/file/45kaac2c4c50e178d4d18bc13cf551056069f)**  
  *Demonstrates Just-In-Time (JIT) on-demand user account creation from the macOS login window for shared Mac deployments.*

- 🎬 **[Simplified PSSO Workflow Demo](https://workdrive.zohoexternal.in/file/45kaaac927903a01f470fa9464efdc0cf8f42)**  
  *Demonstrates the streamlined zero-touch user registration and login experience.*
