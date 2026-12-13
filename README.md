Origin Isle — Personal Build Guide
Origin Isle brings the OriginOS Island experience to supported vivo/iQOO phones. It can cast notifications to the Island, show media controls, payment-style activity cards, navigation-related cards, and live sports scores supplied through Flashscore notifications.
Compatibility warning: The upstream project currently documents support for vivo/iQOO devices running OriginOS 6 only. It is not a universal Android Dynamic Island app. Building or installing it on another Android 14+ device does not make the OriginOS Island appear there.
Upstream project
Source repository: https://github.com/fvhde/origin-isle
Official releases: https://github.com/fvhde/origin-isle/releases
Developer build guide: https://github.com/fvhde/origin-isle/blob/main/docs/DEV.md
License: https://github.com/fvhde/origin-isle/blob/main/LICENSE
This document is a personal build note. It does not claim ownership of Origin Isle or provide permission to redistribute its source code or APK.
Main features documented upstream
Cast supported notifications to the OriginOS Island.
Per-app allow/deny list for notifications.
Tap a card to open its original notification.
Media controls connected to the real media app.
Payment-style activity animation for supported payment apps.
Live sports score cards driven by Flashscore alerts.
A log view that records what was cast or skipped.
Feature availability depends on OriginOS version, supported apps, system services and permissions.
Device requirements
Item
Requirement / note
Phone
Compatible vivo or iQOO device
OS
OriginOS 6 (upstream-supported target)
Android build target
Android 14+ / API 34+
Build tools
Android Studio with Android Gradle Plugin 8.9 or newer
Android SDK
Android SDK Platform 36
Java
JDK 17
Required permission
Notification access
Optional reliability settings
Unrestricted battery use, auto-start allow-list and Origin Isle keep-alive accessibility service
The upstream developer guide says the project may build and install on Android 14+ devices, but the Island itself renders only on supported OriginOS devices.
Important package-name warning
The upstream applicationId is intentionally set to:
com.autonavi.minimap
This is a deliberate compatibility mechanism used by the upstream project to reach a vivo OriginOS system allow-list. Do not casually rename the application ID. Changing it can prevent the Island integration from working.
Consequences documented by the upstream developer:
Origin Isle cannot be installed alongside the real AMap / AutoNavi app because both use the same application ID.
The app is intended for personal sideloading on a device you own or control.
Do not present the app as AMap/AutoNavi or as an official vivo application.
The Kotlin namespace is separate from the application ID.
Install the official APK
Open the official Releases page.
Download the APK and its matching .sha256 file.
Verify the checksum before installing.
Verify the signing certificate against the fingerprint published in the upstream README / developer guide.
Install only when both checks match.
Open Origin Isle and grant Notification access.
Use the sample card in the Cast tab to test the integration.
The application can read device notifications. Do not install an APK from an unknown mirror, chat attachment or third-party download site.
Build locally from source
Use this method for a personal build on a device you own or control.
1. Prepare the tools
Install:
Git
Android Studio with Android Gradle Plugin 8.9 or newer
Android SDK Platform 36
JDK 17
2. Clone the upstream source and select the version
git clone https://github.com/fvhde/origin-isle.git
cd origin-isle
git checkout v1.0.2
If the v1.0.2 tag is not available in the remote repository, check the repository's Tags and Releases pages and select the version you intend to build.
3. Build a debug APK
On Linux or macOS:
chmod +x gradlew
./gradlew --no-daemon :app:assembleDebug
On Windows PowerShell:
.\gradlew.bat --no-daemon :app:assembleDebug
The debug APK is normally written under:
app/build/outputs/apk/debug/
A locally built debug APK is signed with a development/debug key. It is not the maintainer-signed official release APK.
Permissions and recommended settings
Notification access: Required for notification casting. Review carefully because it gives the app access to notification content.
Battery usage: Set Origin Isle to unrestricted if the system repeatedly stops its background work.
Auto-start: Allow Origin Isle in the device's auto-start settings where available.
Accessibility keep-alive: Enable the upstream Origin Isle keep-alive option only if you understand and need its behavior.
OriginOS Navigation: Enable the required OriginOS Navigation feature before testing the Island integration.
Menu names can vary by vivo/iQOO model and OriginOS build.
Switching between official and self-built APKs
Android normally rejects an update when the installed APK and incoming APK are signed with different certificates. The upstream developer notes that switching between an official build and a self-built build may require uninstalling the existing app first. Uninstalling can remove granted notification access and accessibility permissions; grant them again after reinstalling.
GitHub Actions workflow note
A separate workflow file may be used to automate a build, but the workflow-created debug APK is not signed with the upstream maintainer's private release key and must not be described as an official release.
License restriction: The upstream license prohibits redistribution, mirroring/hosting of the source, and redistribution/hosting of built binaries without prior written permission. Do not upload the upstream source ZIP to another public repository, publish a fork, publish a workflow artifact, or share a self-built APK unless you have written permission from the copyright holder. For personal use, prefer the local build steps above. If you have written permission for a private automation workflow, keep access restricted and follow the permission's exact terms.
Release signing — do not commit secrets
The upstream developer guide describes a separate release-signing process using a keystore and keystore.properties.
Never commit keystore.properties.
Never commit .jks or .keystore files.
Do not paste signing passwords into source files, workflow YAML, issues or chat messages.
Keep a secure backup of your own keystore and passwords.
A self-created signing key does not reproduce the maintainer's official signing identity.
Follow the upstream developer guide for the exact release-signing procedure.
Troubleshooting
Problem
Checks
Island does not appear
Confirm the phone is vivo/iQOO with OriginOS 6, and enable OriginOS Navigation.
Notifications are not cast
Confirm Notification access is enabled and the app is not excluded by the per-app allow/deny list.
Background casting stops
Review battery restrictions and auto-start settings.
App cannot be installed beside AMap
This is an expected package-name conflict documented upstream.
Update reports a signature conflict
The installed and incoming APKs are signed with different keys; follow the upstream switching instructions.
Build cannot find Android SDK 36
Install Android SDK Platform 36 in Android Studio SDK Manager and sync again.
Gradle build fails
Check JDK 17, Android Gradle Plugin 8.9+, SDK 36, network access for Gradle dependencies and the full Gradle error output.
Credits and affiliation
Origin Isle credits the OriginIsland API by @theVakhovskeIsTaken and the navigation card work by @Martimborgss. See the upstream repository for complete attribution and third-party notices.
This project is not affiliated with, endorsed by, or an official product of vivo, iQOO, OriginOS, AutoNavi or AMap.
License
Origin Isle is source-available under a custom Source-Available, No-Redistribution License, not an OSI-approved open-source license. The upstream license permits viewing/studying the source and building/installing it for personal use on devices you own or control, subject to its terms. It restricts redistribution of source code, APKs, modified versions and derivative works without prior written permission.
Read the complete upstream LICENSE before building, modifying, automating, hosting or sharing anything derived from this project.
