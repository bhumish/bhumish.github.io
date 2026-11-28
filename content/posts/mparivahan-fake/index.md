---
title: "Analysis of fake RTO (mParivahan) app - Digital Frauds"
date: 2026-11-27
draft: false
tags: ["security", "android", "fraud", "cyber-fraud", "India"]
categories: ["Security Research"]
description: "Reverse engineering a fake Indian RTO application to check how it empties its users' bank accounts."
---
# A Fake mParivahan App: How a ₹1 Challan Scam Can Put Your Bank Account at Risk

Recently, there has been a noticeable rise in digital fraud across India. Fraudsters are finding increasingly convincing ways to trick people into downloading malicious applications and then using those applications to steal sensitive information, including banking credentials.

I recently received an SMS claiming that my car had pending traffic fines and that I needed to pay them using the official RTO mParivahan application.

At first glance, the message looked like a routine traffic challan notification. However, something about it made me curious. Instead of simply ignoring it, I decided to investigate what would happen if someone followed the instructions.

This article takes you through my journey of analysing this suspicious application, understanding what it does behind the scenes, and discovering how it could put someone's bank account at risk.

## It started with an SMS about a pending traffic challan

This is the SMS I received:

{{< figure src="sms1.jpeg" alt="Image" align="center" >}}

The message directed me to a website from where I could download an APK file. For those unfamiliar with the term, an APK is simply the file format used to install applications on Android phones.

I opened the link in a temporary Genymotion Android emulator, an isolated environment that allowed me to examine the application without putting my personal phone or data at risk.

The website looked remarkably similar to the Google Play Store. Its design, layout and presentation were convincing enough that an ordinary user could easily mistake it for an official download page.

I downloaded the APK and installed it while keeping Burp Suite and Android Logcat running. These tools allowed me to observe the application's network activity and what it was doing on the device. I also performed a static review using MobSF and ChatGPT to understand its internal structure and identify suspicious functionality.

What I discovered was much more concerning than a fake traffic challan payment page.

## How can fraudsters steal your money even when you don't share an OTP?

Most people believe that money can leave their bank account only when they enter an OTP to approve a transaction.

Unfortunately, this is not always how digital fraud works. Fraudsters can first collect sensitive information and gain access to different features of a compromised phone. They can then use that information in subsequent attacks.

Let's look at how this particular application works.

### Step 1: Making a fake application look genuine

The first thing that caught my attention was the download and update interface.

Instead of displaying an ordinary APK installation screen, the application presented a page that closely resembled the Google Play Store's application update page.

{{< figure src="ui1.png" alt="Image" align="center" >}}

This is a simple but effective trick. People are familiar with the Google Play Store and generally trust applications that appear to come from it.

By copying its appearance, fraudsters try to create a false sense of security and encourage users to proceed without questioning the installation.

But the real activity begins after this screen.

### Step 2: Asking for permission to establish a VPN connection

The application next asks the user to allow a VPN connection.

{{< figure src="vpn.png" alt="Image" align="center" >}}

A VPN normally creates a secure route through which internet traffic travels. It is commonly used to protect connections when accessing the internet.

However, when a suspicious application creates its own VPN connection, we need to be careful.

Depending on how it is implemented, the application may be able to route network traffic through its own service and observe certain information about that traffic. This does not automatically mean that it can read encrypted banking passwords or modify every secure connection, but it gives the application an additional way to interact with the phone's network activity.

During my analysis, I observed that the application successfully established a VPN connection.

That is certainly not something I would expect from an application whose stated purpose is simply to check vehicle challan details.

### Step 3: Installing another application in the background of the process

After the initial stage, the application proceeds to install another application.

To make the installation appear more trustworthy, the next screen uses familiar government-related branding. It displays the Indian tricolour and references organisations and initiatives such as *Digital India*, *Government of India*, *Ministry of Road Transport and Highways* and *NIC*.

{{< figure src="ui.png" alt="Image" align="center" >}}

This is an important part of the trick. The user is made to believe that they are installing or updating an official government application.

However, the APK I analysed does not use the official mParivahan application package identifier. Instead, it installs a completely different application.

The first application is essentially acting as an installer for the second one.

### Step 4: The permission that should immediately raise a red flag

During the installation process, the application asks the user to allow it to install unknown applications.

{{< figure src="unknown-app.png" alt="Image" align="center" >}}

This is one of the most important warning signs in the entire process.

Android normally encourages users to install applications through trusted sources such as the Google Play Store. Applications downloaded from websites or messaging links are treated differently.

When you allow an application to install unknown apps, you are allowing it to initiate the installation of APK files obtained outside the Play Store.

This does not automatically disable every Android security feature, but it removes an important layer of protection by allowing applications from untrusted sources to be installed.

For an application that claims to provide vehicle challan information, there is absolutely no obvious reason to request this capability.

**My advice: Never enable the installation of unknown applications just because a website or an application asks you to do so. Always verify why that permission is needed.**

Once the installation process is completed, the second application appears on the phone.

{{< figure src="second-app.png" alt="Image" align="center" >}}

This is where things become considerably more serious.

## What happens when you grant these permissions?

The second application starts requesting access to different features of your phone.

Some of these permissions may sound harmless when presented individually. However, when we look at them together, a very different picture emerges.

### Step 5: Access to your SMS messages

One of the permissions requested by the application is access to send and view SMS messages.

{{< figure src="send-view-sms.png" alt="Image" align="center" >}}

Think about the kind of information you receive through SMS.

Your phone may receive messages containing:

- Banking OTPs.
- UPI registration and verification messages.
- Transaction notifications.
- Password reset codes.
- Alerts about withdrawals and payments.

When you grant an application permission to read and receive SMS messages, it can access messages covered by those permissions. The ability to send SMS messages also allows it to send messages from your device.

Now consider what this means in the hands of a fraudster.

They may be able to monitor incoming verification messages and collect information that could help them attempt further attacks against your accounts.

For example, an OTP received through SMS may be visible to an application that has been granted the necessary SMS access.

This is one of the reasons why installing an unknown application and granting it SMS permissions can be extremely dangerous.

### Step 6: Access to your phone and calling functionality

The next set of permissions relates to your phone and calling functionality.

{{< figure src="phone-manage.png" alt="Image" align="center" >}}

The application requests access to information about your phone and the ability to initiate calls.

Why would an application that claims to check traffic challans need this information?

There is no obvious connection between checking a vehicle's challan status and accessing phone-related information or initiating calls.

These permissions can expose certain telephony details and provide additional functionality that could be abused.

For example, such information may help fraudsters understand the device and its mobile connection. The ability to initiate calls could also be misused.

It is important to understand that this permission does not automatically allow an application to answer incoming bank calls or approve transactions on your behalf. However, when combined with other forms of access, it adds to the overall risk.

### Step 7: Reading notifications and staying active in the background

The next permission is particularly concerning.

{{< figure src="notif.png" alt="Image" align="center" >}}

The application requests notification-listener access.

In simple terms, this can allow an application to monitor notifications generated by other applications on your phone.

Think about the notifications you receive every day. Your banking application may display transaction alerts, payment confirmations and other sensitive information. Messaging applications may display private message previews, and other services may show account verification details.

An application with notification-listener access may be able to read information contained in these notifications.

The application also has background functionality that allows its services to continue running beyond the time when you are actively using it.

{{< figure src="bg-run.png" alt="Image" align="center" >}}

Why does this matter?

Imagine that you have installed this application and then closed it. You might assume that nothing is happening because you are no longer looking at it.

However, certain services can continue running in the background.

When combined with SMS access and notification monitoring, this creates an opportunity for the application to keep collecting sensitive information even when you are using other applications or have put your phone aside.

There is no need for the fake mParivahan screen to remain open for these background activities to be useful to the fraudster.

This is what makes the application particularly dangerous: **the activity that puts your information at risk can continue even when you are not actively interacting with the application.**

## How are they collecting your UPI and card details?

So far, we have looked at the permissions requested by the application. But what happens when the victim actually opens it?

This is where the fraud becomes more convincing.

After granting the requested permissions, the application displays a screen that appears to let you check the challan status of your vehicle.

You enter your mobile number and vehicle registration number.

The application then asks you to verify vehicle ownership by making a payment of just ₹1.

{{< figure src="app1.png" alt="Image" align="center" >}}

{{< figure src="app2.png" alt="Image" align="center" >}}

A payment of ₹1 does not usually raise suspicion. Most people would consider it a small verification charge and proceed without giving it much thought.

But the real objective is not to collect ₹1. It is to collect your payment information.

### Step 8: The fake payment screen

After agreeing to pay ₹1, the application takes you to a payment options screen.

{{< figure src="app3.png" alt="Image" align="center" >}}

You are then given the option to pay using UPI or a debit/credit card.

Let's look at what happens when you select UPI.

### Step 9: Capturing your UPI PIN

When you select UPI, the application displays a screen asking you to enter your UPI PIN.

{{< figure src="upi1.png" alt="Image" align="center" >}}

At first glance, the screen looks convincing. The amount is only ₹1, and the receiver's name appears as mParivahan - MoRTH.

Everything seems consistent with the original reason for installing the application.

But there is a very important difference.

You are interacting with a payment screen presented by an application that has already shown multiple signs of being malicious.

A UPI PIN is extremely sensitive information. It is the secret used to authorise payments from your bank account.

You should enter it only in the trusted UPI application's genuine payment-authorisation interface, never in an unfamiliar form or screen presented by an unknown APK.

After entering the PIN, the application displays a message saying that the payment has failed.

{{< figure src="upi2.png" alt="Image" align="center" >}}

This is another clever part of the deception.

You believe that the payment did not go through. Since no money appears to have been deducted, you may assume that nothing harmful has happened.

However, a failed payment message does not mean that the information you entered has remained safe.

### Step 10: What happens behind the scenes?

This is where the network traffic captured during my analysis becomes particularly important.

{{< figure src="upi3.png" alt="Image" align="center" >}}

The captured activity shows the information entered during the fake payment process being sent to a remote endpoint associated with the application.

This is the real objective of the fake payment screen: collecting sensitive payment information rather than completing a genuine ₹1 challan payment.

By collecting a person's mobile number and UPI PIN, fraudsters obtain information that could be abused in subsequent attacks.

However, it is important to understand that a UPI PIN alone does not automatically give someone unrestricted access to a bank account. UPI applications also use device registration and other security checks.

The stolen information can nevertheless make further fraud attempts much easier, particularly when the fraudsters have also obtained access to SMS messages and notifications.

### Step 11: What if you choose card payment instead?

You might think that the UPI payment failed, so you should simply try paying through your debit or credit card.

The application provides that option as well.

{{< figure src="card.png" alt="Image" align="center" >}}

Once you enter your card information, the application can collect those details through its fake payment interface.

The captured activity associated with this process also shows the entered information being sent remotely.

{{< figure src="card2.png" alt="Image" align="center" >}}

Once again, the transaction fails.

From the user's perspective, it may look like a temporary payment problem. You might simply close the application and continue with your day.

But the sensitive information may already have been collected.

## How can fraud happen without you sharing an OTP at that moment?

Now let's connect all the pieces.

The application uses several tricks together:

1. It impersonates a familiar government application to gain your trust.
2. It installs a second application that requests access to sensitive phone features.
3. It obtains SMS permissions that could expose OTPs and other verification messages.
4. It enables notification monitoring, potentially exposing banking and payment notifications.
5. It presents fake UPI and card payment screens to collect payment information.
6. It attempts to communicate with an external server.

The important point is that the fraud does not necessarily need to happen during the initial ₹1 payment.

The payment screen may simply be a way to collect your information. Fraudsters can then use the collected information, together with other compromised access or techniques, to attempt financial fraud later.

They may wait for a moment when you are less likely to notice what is happening: when you are sleeping, busy at work or simply not paying attention to your phone.

However, having these permissions does not automatically mean that the application can bypass every banking or UPI security mechanism. Successful financial fraud still depends on the additional access and steps available to the attackers.

What makes this application dangerous is the combination of information it attempts to collect and the access it obtains on the device.

By the time the victim realises that something is wrong, their sensitive information may already be in the hands of the fraudsters.

## What should you take away from this?

This investigation highlights an important lesson: **a mobile application should never be trusted just because it looks genuine.**

A fake application can copy the appearance of an official government service, use familiar logos and display convincing payment screens.

Before installing any application, especially one claiming to be related to banking, payments, government services or traffic challans, take a moment to verify its publisher and download source.

A few precautions can make a significant difference:

- Download applications only from trusted, official sources.
- Verify the developer or publisher before installing an application.
- Never grant SMS, notification or other sensitive permissions to an application without understanding why it needs them.
- Do not enable installation of unknown applications for an untrusted app or website.
- Never enter your UPI PIN into a screen presented by an unfamiliar application.
- Treat unexpected challan payment messages and suspicious links with caution.

For mParivahan, always verify that you are downloading the genuine application published by the National Informatics Centre.

A ₹1 payment may look harmless, but the real cost of trusting the wrong application could be much higher.

**The biggest lesson from this investigation is simple: fraudsters do not always need you to share an OTP during a transaction. Sometimes, they first need you to install the wrong application and give it access to your phone.**


Below are more technical details regarding this application. If you are interested, you may continue reading.

## Technical Details of the APK

### APK Information

| Attribute | Observed value |
|---|---|
| Submitted filename | `Mparivahan.apk` |
| SHA-256 | `45ac9d755d187d20f0ef26b19da3f751e8311897764cea4cf9e38fd155f29f87` |
| File size | 16,211,825 bytes |
| First-stage package | `net.realme.receiver.mlhtq11` |
| Version name | `2.6.84` |
| Version code | `175` |
| Minimum Android SDK | 24 |
| Target Android SDK | 37 |
| Compile SDK | 37 |
| Application class | `com.sanaminfo.payload.StubApplication` |
| Launcher activity | `com.sanaminfo.payload.MainActivity` |
| Observed second-stage package | `com.veltrix.documents` |

### APK Structure

The APK appears to operate as an installer or dropper. Its primary purpose is to facilitate the installation and execution of another Android application.

The APK contains the following noteworthy assets:

- `assets/i.html`
- `assets/m.html`
- `assets/README.txt`

The HTML files implement an installation-progress screen and an application-update screen.

The update page uses a Google Play-style presentation, including:

- An application update interface.
- A Google Play logo.
- A rating display showing 4.7.
- A review count showing 3.12 million reviews.
- A statement that ratings and reviews are verified.
- Update notes claiming bug fixes and a critical security vulnerability patch.

These rating and review figures are present as static values in the HTML template. They should not be treated as actual Google Play statistics.

The update button invokes a native Android bridge method:

`window.Android.onUpdateClicked()`

This connects the displayed HTML interface to native application functionality.

The embedded `README.txt` contains the instruction:

> Place your update APK file here with the name "update.apk" so the app can install/update it from assets!

However, the supplied APK does not contain an `assets/update.apk` file.

### Package Installation Capability

The first-stage APK declares permissions associated with application installation and package management, including:

- `android.permission.REQUEST_INSTALL_PACKAGES`
- `android.permission.REQUEST_DELETE_PACKAGES`
- `android.permission.UPDATE_PACKAGES_WITHOUT_USER_ACTION`
- `android.permission.QUERY_ALL_PACKAGES`

It also declares package-installation receivers that respond to package-related events and boot-related broadcasts.

The manifest contains a VPN service named:

`com.sanaminfo.payload.vpn.VpnGuard`

Together, these components indicate that the first-stage application has been designed to manage installation activity and provide additional background functionality.

### Unknown-app Installation Setting

During execution, the application opens Android's settings page for managing the installation of unknown applications.

The relevant activity is:

`android.settings.MANAGE_UNKNOWN_APP_SOURCES`

The logcat subsequently records:

`REQUEST_INSTALL_PACKAGES changed`

The application then successfully installs the second-stage package.

This sequence is consistent with the user being guided to enable installation of applications from an untrusted source.

### Manifest Permissions - First-stage APK

The supplied APK declares 16 Android platform permissions.

| Category | Permission | Security relevance |
|---|---|---|
| Network | `INTERNET` | Allows network communication |
| Network | `ACCESS_NETWORK_STATE` | Allows inspection of network connectivity |
| Network | `ACCESS_WIFI_STATE` | Allows inspection of Wi-Fi state |
| Network | `CHANGE_WIFI_STATE` | Allows changes to Wi-Fi state |
| Installation | `REQUEST_INSTALL_PACKAGES` | Requests permission to initiate installation of other APKs |
| Package management | `REQUEST_DELETE_PACKAGES` | Requests permission to initiate package deletion |
| Package management | `QUERY_ALL_PACKAGES` | Allows broad package visibility, subject to Android restrictions |
| Package management | `UPDATE_PACKAGES_WITHOUT_USER_ACTION` | Requests the ability to update packages without a normal user action, subject to platform restrictions |
| Usage information | `PACKAGE_USAGE_STATS` | Supports access to application usage statistics when special access is granted |
| Scheduling | `SCHEDULE_EXACT_ALARM` | Allows exact-alarm scheduling, subject to Android restrictions |
| Startup | `RECEIVE_BOOT_COMPLETED` | Allows receiving the boot-completed broadcast |
| Background operation | `FOREGROUND_SERVICE` | Allows foreground-service operation |
| Background operation | `FOREGROUND_SERVICE_SPECIAL_USE` | Declares use of the special-use foreground-service category |
| Notifications | `POST_NOTIFICATIONS` | Requests permission to post notifications |
| Biometrics | `USE_BIOMETRIC` | Requests biometric authentication functionality |
| User interaction | `VIBRATE` | Allows vibration functionality |

The first-stage application requests a combination of network access, package-management capabilities, background execution and device-level functionality.

This first-stage manifest does not declare the six SMS and telephony runtime permissions listed below. Those belong to the separately installed application.

### Manifest Permissions - Second-stage APK

The most significant permission evidence comes from the Android permission-controller entries in the supplied logcat.

The following six unique permissions were granted to `com.veltrix.documents`.

| Permission | What it enables | Security impact |
|---|---|---|
| `android.permission.READ_SMS` | Reading SMS messages stored on the device | Potential exposure of OTPs, banking messages and private messages |
| `android.permission.RECEIVE_SMS` | Receiving SMS broadcasts | Enables monitoring of incoming SMS messages |
| `android.permission.SEND_SMS` | Sending SMS messages | Provides the capability to send messages from the device |
| `android.permission.READ_PHONE_STATE` | Access to certain telephony state information | Potential exposure of phone and network-related information |
| `android.permission.READ_PHONE_NUMBERS` | Access to phone-number information | Potential exposure of the device's phone number |
| `android.permission.CALL_PHONE` | Initiating telephone calls | Provides the capability to place calls |

The logcat records the permissions under two permission groups.

**PHONE permission group**

- `READ_PHONE_STATE`
- `CALL_PHONE`
- `READ_PHONE_NUMBERS`

**SMS permission group**

- `READ_SMS`
- `RECEIVE_SMS`
- `SEND_SMS`

The relevant entries contain:

`callingPackage=com.veltrix.documents`

and:

`result=4`

In Android's permission-result enumeration, value `4` represents `USER_GRANTED`. Therefore, these are not merely permissions requested by the application: the log records them as granted through user action.

Android source reference: [AOSP permission-result definitions](https://android.googlesource.com/platform/frameworks/proto_logging/+/c5b721f677de80610d17b4a94d8b387d67aba4cc/stats/atoms.proto)

### Notification-listener access

In addition to the six runtime permissions, the second-stage application obtains notification-listener access.

The service identified in the logs is:

`com.veltrix.documents.service.MyNotificationListener`

Android records:

`Allowing notification listener com.veltrix.documents/com.veltrix.documents.service.MyNotificationListener`

The logs also show the service connecting successfully.

This is particularly concerning because notification-listener access can expose notifications generated by other applications.

Depending on notification content and the user's notification settings, this could expose:

- Banking transaction notifications.
- OTP notifications.
- Payment application notifications.
- Account-security alerts.
- Private message previews.

The log also contains the application's own message:

`Notification Listener connected — monitoring all app notifications`

### VPN access

The first-stage APK declares a VPN service:

`com.sanaminfo.payload.vpn.VpnGuard`

During execution, Android displays the system VPN confirmation interface and subsequently establishes a VPN network.

The log records the interface:

`tun0`

The associated network configuration includes default routes:

- `0.0.0.0/0`
- `::/0`

The VPN network is associated with the first-stage application's UID.

This configuration is significant because the default routes cover IPv4 and IPv6 traffic, rather than only a specific destination.

A VPN configured in this manner can potentially route a device's network traffic through the application.

### Battery optimisation request

The second-stage application also launches:

`android.settings.REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`

This indicates an attempt to request exemption from battery optimisation. Such an exemption can make background services more persistent.

### Dynamic Behaviour Observed in Logcat

The logcat captures two installation cycles. The following sequence summarises the first observed execution.

- First-stage package `net.realme.receiver.mlhtq11` is installed and launched.
- Application opens Android's unknown-app installation settings.
- Android records a change to `REQUEST_INSTALL_PACKAGES`.
- A VPN interface named `tun0` is established with default IPv4 and IPv6 routes. 
- The second-stage package `com.veltrix.documents` is successfully installed. 
- The first-stage installer automatically launches the second-stage application. 
- The second-stage application receives the PHONE permission group grants. 
- The second-stage application receives the SMS permission group grants. 
- The notification-listener service is enabled and connected. 
- The application registers an SMS/MMS observer and attempts a WebSocket connection. 

The second installation cycle repeats the same general pattern. The second-stage package again receives the six sensitive runtime permissions, the VPN is re-established, and notification-listener access is enabled again.

### SMS and MMS Monitoring

One of the strongest indicators in the logcat is the following message:

`SmsObserver registered — instant SMS+MMS detection active`

This message is generated by the second-stage application.

The application also creates a background foreground-service component identified by the `SyncFGS` log tag.

The SMS-related worker is identified as:

`com.veltrix.documents.sync.SmsSyncWorker`

The log contains repeated entries such as:

`worker_start attempt=0 pending=0`

and:

`worker_retry reason=server_url_unset`

This suggests that the application has an SMS synchronisation mechanism that attempts to process pending data and schedule background work.

The `SmsObserver` registration is particularly important: together with the granted `READ_SMS` and `RECEIVE_SMS` permissions, it indicates that the application is configured to monitor SMS/MMS activity.

**Security implication:** An application with these capabilities could potentially access OTP messages and other sensitive SMS content. This presents a serious risk to users relying on SMS-based authentication.

### Network and Command-and-Control Indicators

The second-stage application's logs identify the following WebSocket endpoint:

`wss://nexus-panel.in/api/ws`

The application repeatedly attempts to establish a connection to this endpoint.

The captured execution records the error:

`WebSocket failure: Expected HTTP 101 response but was '200 OK'`

A WebSocket connection normally requires an HTTP 101 Switching Protocols response during the upgrade handshake. The application received HTTP 200 instead, and its WebSocket client reported a failure.

This establishes that the application attempted to communicate with the endpoint, but the captured session does not establish a successful WebSocket connection. While checking with BurpSuite, I found that this domain is not responsive.

The logs also show Firebase and Firestore initialisation, including an attempt to retrieve a remote configuration value named `syncBaseUrl`.

The Firestore request failed because the client was offline or could not reach the backend.

## Potential Security Impact

The combination of permissions and runtime behaviour presents several serious risks -

### SMS and OTP exposure

The application received permission to read and receive SMS messages and registered an SMS/MMS observer.

This could expose OTPs used for banking, payment applications, account logins and other services.

### Notification exposure

Notification-listener access allows the application to monitor notifications from other installed applications.

This could expose sensitive information displayed in banking, payment and messaging notifications.

### Telephony abuse

The application received permission to read certain phone-related information, retrieve phone-number information and initiate calls.

It also received permission to send SMS messages.

These permissions create the capability for telephony-related abuse, although the supplied logs do not prove that the application actually placed calls or sent SMS messages.

### Network traffic routing

The first-stage application established a VPN interface with default IPv4 and IPv6 routes.

This provides a mechanism through which device network traffic could be routed through the application.

The logs do not prove that the application inspected, decrypted or exfiltrated the traffic.

### Secondary application installation

The first-stage APK successfully installed a second-stage application.

This is an important aspect of the attack because the initial application and the application requesting sensitive runtime permissions have different package identifiers.

A user may believe they are installing one application while actually being led through a process that installs and activates another.

---

### Indicators of Compromise

The following indicators were identified in the supplied sample or its associated runtime logs.

| Indicator type | Indicator |
|---|---|
| Sample filename | `Mparivahan.apk` |
| SHA-256 | `45ac9d755d187d20f0ef26b19da3f751e8311897764cea4cf9e38fd155f29f87` |
| First-stage package | `net.realme.receiver.mlhtq11` |
| Second-stage package | `com.veltrix.documents` |
| Application class | `com.sanaminfo.payload.StubApplication` |
| Installer component | `com.sanaminfo.payload.installer.PackageInstalledReceiver` |
| VPN component | `com.sanaminfo.payload.vpn.VpnGuard` |
| Notification-listener component | `com.veltrix.documents.service.MyNotificationListener` |
| SMS synchronisation component | `com.veltrix.documents.sync.SmsSyncWorker` |
| WebSocket endpoint | `wss://nexus-panel.in/api/ws` |
| Suspicious network domain | `nexus-panel.in` |
| Relevant embedded assets | `assets/i.html`, `assets/m.html`, `assets/README.txt` |


- MobSF Report: https://mobsf.live/static_analyzer/67ca9c3691932949ea090ae04445c29a/. Thanks to [mobsf.live](https://mobsf.live/).
- VirusTotal Report: https://www.virustotal.com/gui/file/45ac9d755d187d20f0ef26b19da3f751e8311897764cea4cf9e38fd155f29f87
- MetaDefender Report: https://metadefender.com/results/hash/45ac9d755d187d20f0ef26b19da3f751e8311897764cea4cf9e38fd155f29f87
- Hybrid-Analysis Report: https://hybrid-analysis.com/sample/45ac9d755d187d20f0ef26b19da3f751e8311897764cea4cf9e38fd155f29f87

---

## Recommendations for Android Users

Users should avoid installing APK files received through unsolicited SMS, WhatsApp messages, social-media links or unofficial websites, even when the message refers to a traffic challan or vehicle-registration service.

For anyone who has installed this or similar APK files:

- Disconnect the affected device from the internet while investigating it.
- Uninstall both suspicious packages, `net.realme.receiver.mlhtq11` and `com.veltrix.documents`, if present.
- Revoke notification-listener access from suspicious applications.
- Remove any VPN configuration associated with the suspicious application.
- Disable permission to install unknown applications for untrusted sources.
- Review accessibility, device-administrator and other special-access settings for unexpected entries.
- Check for suspicious outgoing SMS messages, calls and banking activity.
- From a clean device, change passwords for important accounts and contact financial institutions promptly if sensitive information may have been exposed.

Users should obtain applications only through their official distribution channels (i.e. Google Play Store for Android) and verify the publisher before installing it. Do no install apps from Unknown Sources.

## Idea 

Since my telecom provider Airtel categorized it as SPAM, this also came to my mind - ***if Airtel already knows this is a bad URL, why can't they directly report it to [CERT-IN](https://www.cert-in.org.in/) through some automation?*** 

Since many of the digital frauds start with SMS, Indian Govt and telecom providers can collaborate and take action on such URLs before they claim any victim. Privacy would be an issue, hence the telecom provider may not check every SMS, but when they find a pattern (too many SMS, links within SMS, newly registered links, links taking to download of APKs, etc), they should flag those SMS and the CERT team can take action.
