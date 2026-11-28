---
title: "Analysis of fake RTO (mParivahan) app - Digital Frauds"
date: 2026-11-27
draft: false
tags: ["security", "android", "fraud", "cyber-fraud", "india"]
categories: ["Security Research"]
description: "Reverse engineering a fake Indian RTO application to check how it empties its users' bank accounts."
---
Recently there has been a rise in digital frauds where the fraudsters lure less-vigilant users into downloading malicious APK and stealing banking information through them. I recently received a SMS, saying that my car has some fines associated with it, and I need to pay the fine using official (RTO - mParivahan) app. This article takes us through my journey to find what malicious things this app is designed to do.

I received this SMS recently:
{{< figure src="sms1.jpeg" alt="Image" align="center" >}}


I went to the link to download that APK. The loon-and-feel of that page was very similar to the Google Play Store. Anyone can get duped to trust this as the real Play Store and download the APK files present there. Downloaded that in a temp Genymotion emulator, and installed it. Kept my BurpSuite and Logcat running to see what happens. Also did some further analysis using MobSF and ChatGPT, for a static review.

#### I did not give my OTP, still my money was lost. How?

People often believe that money can be deducted only when they type their OTP to authorize the transaction. But this case helps us understand, why any app with dangerous permissions can bypass that step.

The view of this app is very convincing, showing that you are installing the original app, where they are using the Google Play Store's update page:

{{< figure src="ui1.png" alt="Image" align="center" >}}

This app first asks the permission to make a VPN connection. Using VPN, they can monitor and change the incoming and outgoing data:

{{< figure src="vpn.png" alt="Image" align="center" >}}

After you allow VPN, they would contact their server and fetch a different app. For being more convincing, next screen shows the tricolor line at the top, uses words like *Digital India*, *Government of India*, *Ministry of Road Transport and Highways*, *NIC*.

{{< figure src="ui.png" alt="Image" align="center" >}}

This is the mistake that, which everyone needs to be aware of - do not allow any app to *Install unknown apps* on your phone. This way they would bypass the security checks that are present on Google's official Play Store, and they can install any virus/malware apps on your phone.

{{< figure src="unknown-app.png" alt="Image" align="center" >}}

Installs the second app which is more dangerous:

{{< figure src="second-app.png" alt="Image" align="center" >}}

Now, what are the permissions on your phone that the app is asking:

{{< figure src="send-view-sms.png" alt="Image" align="center" >}}

If you click ALLOW here, the app would be able to send and view all the SMS on your phone. If you remember the process to install any new UPI or banking app on your phone, you would know that the app needs to send SMS from your phone for verification. After verification, all the transactions happen through OTP received on your phone.

Now when you have given the permission to send and view SMS, it means this app will be able to install any new UPI application on your phone and get verified. Later they can use the UPI PIN to send money to their own accounts. 

{{< figure src="phone-manage.png" alt="Image" align="center" >}}

Next permission is make and manage phone calls. If you are making a large transaction, the bank calls you to verify and get authorization on that transaction. When this app has the rights to manage such phone calls, even if the bank calls you, they are going to attend those calls and approve the transactions without you noticing that.

{{< figure src="notif.png" alt="Image" align="center" >}}

{{< figure src="bg-run.png" alt="Image" align="center" >}}

As you can see above, the next permission it takes is to read your notifications and let the app run in background. This is not just reading notifications, but can also turn ON do-not-disturb in your phone. When the fraudsters are doing any transaction, they would turn this ON while running in background. This means, you would not know that any banking SMS or Call came to your phone. Imagine you are sleeping at night, they would carry out the fraud transactions and your account would be empty in the morning, without you knowing anything or getting any notification.

#### How are they taking your UPI or Card details

After allowing these permissions, once you open the app, it shows you the screen to check your vehicle's challan status. When you enter your phone number and vehicle's number, it would later ask you to verify the ownership by paying Rs 1. Since this is just a token amount of Rs 1, you would not think twice for paying this. However, the main agenda of this app is to gather your UPI or Card details. 

{{< figure src="app1.png" alt="Image" align="center" >}}

{{< figure src="app2.png" alt="Image" align="center" >}}

After agreeing to pay the amount of Rs 1, the app would take you to payment options screen:

{{< figure src="app3.png" alt="Image" align="center" >}}

If you select UPI, you would be asked to enter your UPI PIN for the payment of Rs 1. See the other details in this screen, this looks same as the original UPI screens, and the amount (Rs 1), the receiver (mParivahan - MoRTH) also seem correct.

{{< figure src="upi1.png" alt="Image" align="center" >}}

However, even after you enter your correct PIN, you would see this Payment Failed message. Because in reality, there is no payment being made. They are just taking your phone number and UPI PIN so they can further mis-use it.

{{< figure src="upi2.png" alt="Image" align="center" >}}

Below I am now showing you what happens in the backend. This app sends your phone number and UPI PIN to the fraudster, which can be later misused. This means, they would be able to install any new UPI app in your phone, and use this UPI PIN to authorize any transactions.

{{< figure src="upi3.png" alt="Image" align="center" >}}

Also, you may think that UPI transaction failed so let me try card payment. You move to the card screen: 

{{< figure src="card.png" alt="Image" align="center" >}}

Very similar to the UPI part, once you enter your card details, they would be sent to the fraudster. The transaction would fail.

{{< figure src="card2.png" alt="Image" align="center" >}}

Since no actual transaction was done in your account this time, you would not suspect this app and you would continue your routine life. Later when they want to empty your bank account, they would wait for the right moment when you are not going to pay attention to your phone for some time (when you are sleeping, busy at office, phone is in charging mode and you haven't used your phone for long time).



This is how, they take your money without you giving them any OTP and authorization.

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
