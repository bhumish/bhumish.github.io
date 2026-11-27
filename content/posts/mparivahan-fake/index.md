---
title: "Dissection of fake RTO (mParivahan) app - Digital Frauds"
date: 2026-11-27
draft: false
tags: ["security", "android", "fraud", "cyber-fraud", "india"]
categories: ["Security Research"]
description: "Reverse engineering a fake Indian RTO application to check how it empties its users' bank accounts"
---
Recently there has been a rise in digital frauds where the fraudsters lure less-vigilant users into downloading malicious APK and stealing banking information through them. I recently received a SMS, saying that my car has some fines associated with it, and I need to pay the fine using official (RTO - mParivahan) app. This article takes us through my journey to find what malicious things this app is designed to do.

I received this SMS recently:
{{< figure src="sms.png" alt="Image" align="center" >}}

Since my telecom provider Airtel categorized it as SPAM, it also came to my mind - ***if Airtel already knows this is a bad URL, why can't they directly report it to [CERT-IN](https://www.cert-in.org.in/) through some automation?*** Since many of the digital frauds start with SMS, Indian Govt and telecom providers can collaborate and take action on such URLs before they claim any victim. Privacy would be an issue, hence the telecom provider may not check every SMS, but when they find a pattern (too many SMS, links within SMS, newly registered links, links taking to download of APKs, etc), they should flag those SMS and the CERT team can take action.


I went to the URL to download that APK. The loon-n-feel of that page was very similar to the Google Play Store. Anyone can get duped to trust this as the real Play Store and download the APK files present there. Downloaded that in a temp Genymotion emulator, and installed it. Kept my BurpSuite and Logcat running to see what happens. Also did some further analysis using MobSF and ChatGPT, for a static review.

{{< figure src="play1.png" alt="Image" align="center" >}}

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
