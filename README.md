# Insider Expo Demo

<p align="center">
  <img src="assets/images/insider-logo-read-me.jpg">
  
  <table align="center">
    <tr>
      <td><a href="https://useinsider.com/"> Insider </a></td>
      <td><a href="https://www.npmjs.com/package/react-native-insider/"> NPM JS react-native-insider </a></td>
      <td><a href="https://academy.useinsider.com/docs/react-native-integration"> InsiderAcademy </a></td>
    </tr>
  </table>
</p>  

## Description

This Demo contains simple methods that you can use with the Insider SDK.

## Preview

<table align="center">
  <tbody>
    <tr>
      <td><img src="assets/images/android-preview.gif" width="250"></td>
    </tr>
  </tbody>
</table>


## Installation

Install all npm packages by running the `npm install` command in the home directory.

Set the `EXPO_PUBLIC_INSIDER_PARTNER` environment variable to your partner name, and replace the app group value in `app/_layout.tsx`. The other values are set for Insider's internal test apps; replace them to run the demo with your own app:

| Value | Where | Demo value |
|---|---|---|
| App group | `app/_layout.tsx`, the three `.entitlements` files, `APP_GROUP` in `InsiderNotificationService/NotificationService.m` and `InsiderNotificationContent/NotificationViewController.m` | `group.com.useinsider.mobile-ios` |
| Apple Team ID | `DEVELOPMENT_TEAM` of all targets in Xcode | `276CUFK954` |
| iOS bundle identifier | main target, plus `.InsiderNotificationService` and `.InsiderNotificationContent` for the extensions | `com.useinsider.demo.internal` |
| Android application ID | `applicationId` in `android/app/build.gradle` | `com.useinsider.ecommerce` |

Note: Can easily find the warnings added as comments by searching the `FIXME-INSIDER` key in the project and you can quickly make the necessary arrangements for the project.

## IMPORTANT

* The expo prebuild command was executed, generating the necessary native project files (android and ios directories) for both Android and iOS platforms. Please review the [Expo docs](https://docs.expo.dev/workflow/customizing/).
* Due to the inconsistent behavior of the iOS push token swizzling method, the `Insider.registerDeviceToken(with: application, deviceToken: deviceToken)` method has been used within the didRegisterForRemoteNotificationsWithDeviceToken method in the AppDelegate.swift file.
* The Insider SDK includes swizzle methods for iOS push delegate methods. To ensure these methods function correctly, you must add the command `UNUserNotificationCenter.current().delegate = self` to the AppDelegate.swift file. On Expo SDK 58 the window is created by `SceneDelegate.swift` (the scene-based life cycle the iOS 27 SDK requires), not by AppDelegate.

### Android

1. Add `google-services.json` and `agconnect-services.json` to `android/app` folder. Both are git-ignored; for the demo values, copy them from the `app` module of the Android SDK repository.
2. Gradle takes the `partner` manifest placeholder from the `EXPO_PUBLIC_INSIDER_PARTNER` environment variable, so build with `npm run android` (or `./gradlew` from a shell that has the variable set) to give the JavaScript code and the manifest the same partner. (This step is important to add test device with QR or Email in the panel.)
3. And run project with `npm run android` command.

### iOS

1. Open XCode and check the app group and bundle identifier for all targets.
2. The main target's `insider` URL type is `insider$(EXPO_PUBLIC_INSIDER_PARTNER:default=your_partner_name)`: build with `npm run ios` (or `xcodebuild` from a shell that has the variable set). An Xcode build from the IDE does not see shell variables; add an `EXPO_PUBLIC_INSIDER_PARTNER` build setting for it. (This step is important to add test device with QR or Email in the panel.)
3. Change APP_GROUP variables value in `InsiderNotificationService/NotificationService.m` and `InsiderNotificationContent/NotificationViewController.m` files.
4. And run project with `npm run ios` command. It runs `pod install`, which links the Insider iOS SDK from the [Insider-iOS-SDK](https://github.com/useinsider/Insider-iOS-SDK) Swift package into the app and both notification extensions, so the extensions need no pods in the `Podfile`. The Content extension loads `InsiderInterface.storyboard` from its own folder; replace it with the copy from the matching Insider-iOS-SDK tag when you upgrade `react-native-insider`.

### Android Release Builds and R8

Expo SDK 58 enables R8 for release builds (`android.enableMinifyInReleaseBuilds=true` in `android/gradle.properties`). Without the rule below, the WorkManager version that `react-native-insider` uses crashes at launch with `Failed to create an instance of class androidx.work.impl.WorkDatabase`. The rule is already in `android/app/proguard-rules.pro`:

```
-keep class * extends androidx.room.RoomDatabase { <init>(); }
```

### Android Network Security Config

`android/app/src/main/res/xml/network_security_config.xml` trusts both system and user-installed certificate authorities, so the SDK's requests also work behind a TLS-inspecting proxy that installs its CA as a user certificate. The `debug` and `debugOptimized` variants also allow cleartext traffic, which the Metro bundler needs.

## License

This project is a demo application for Insider SDK integration, licensed under the [MIT License](LICENSE).
