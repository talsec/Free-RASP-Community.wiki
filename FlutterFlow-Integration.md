This page provides you all necessary information about freeRASP integration for [FlutterFlow](https://flutterflow.io). Please read it carefully. If you have question, don't hesitate to open an issue.

# Content of page
- Implementing freeRASP
- Dev vs Release version
- Limitations

# Implementing freeRASP

In this section, you will implement the imported freeRASP action.

1. Navigate to the UI Builder.
2. On the right panel, click on Actions.
3. In the "Action Flow Editor" box, click "Open".
4. In the newly opened window, click on "On Page Load" at the top.
5. Click "Add Action" (or "+" and then "Add Action", if you already have an action).
6. On the left panel, search for the "runRASP" action.
7. Select the "runRASP" action.

> ℹ️ In the "Set Function Arguments" section, you will find the configuration and several "onX" arguments. We will discuss these in the upcoming subsections.

8. Once you have provided the necessary configuration and callbacks, you can close the Action Flow Editor.

## Providing configuration
freeRASP action requires TalsecConfig to function. TalsecConfig is a [custom data type](https://docs.flutterflow.io/data-and-backend/custom-data-types) that stores application-specific data.

**At least** three parameters must be provided to properly initialize TalsecConfig:
- watcherMail
- isProd
- androidConfig and/or iosConfig

**watcherMail**  
watcherMail is an email address designated for receiving security reports. Ensure that the email address follows the strict `name@domain.com` format.

**isProd**  
isProd is a boolean flag that determines whether the freeRASP is in [dev or release version](#dev-vs-release-version).

**androidConfig**  
androidConfig contains configuration settings specific to the Android version of your application. Further details about the androidConfig can be found in the [Android configuration](#android-configuration) subsection.

**iosConfig**  
iosConfig contains configuration settings specific to the iOS version of your application. Further details about the iosConfig can be found in the [iOS configuration](#ios-configuration) subsection.

To provide TalsecConfig:
1. Open Action Flow Editor with runRASP action.
1. Open dropdown menu "configuration" on the right panel.
1. In the value box, click on "UNSET".
1. From the list, select "Create Data Type".
1. In the sublist, select "TalsecConfig".
1. To provide the arguments, click on "Add Field". This will progressively display all the available parameters.

> 💡 If you are developing the application exclusively for one platform, you can omit the configuration part related to the other platform.

### Android configuration
This subsection provides a description of all the arguments within the androidConfig parameter and explains where to find them or how to obtain them.

**packageName**  
packageName is a unique identifier for your application.

You can find packageName value for your application in FlutterFlow settings: 
1. Navigate to Settings and Integrations.
1. Locate and select "App Details".
1. In the textbox labeled "Package Name," you will find the package name associated with your application.

**signingCertHashes**  
signingCertHashes is a list of hashes of the certificates of the keys which were used to sign the application. At least one hash value must be provided. 

⚠️ **Hashes which are passed here must be encoded in Base64 form.** ⚠️

More about signing hash and how to obtain it: [GitHub Wiki Page | Getting Signing Certificate Hash](https://github.com/talsec/Free-RASP-Community/wiki/Getting-your-signing-certificate-hash-of-app).

**supportedStores** *(optional)*  
supportedStores is a list of third-party app stores to which your application is uploaded. By including these stores in the supportedStores list, freeRASP considers them as trusted sources.

To add store, you add package name of store to the list.

> 💡 Google Play store and Huawei AppGallery are supported out of the box. You don't need to add them.

androidConfig is provided similarly as TalsecConfig.

### iOS configuration
This subsection provides a description of all the arguments within the iosConfig parameter and explains where to find them or how to obtain them.

**bundleIds**  
bundleIds is list of unique identifiers for your application.

More about bundle ID and how to obtain one: [FlutterFlow Documentation | App Deployment](https://docs.flutterflow.io/settings-and-integrations/app-settings/mobile-deployment/app-store-deployment-with-codemagic#1.-create-a-bundle-identifier)

**teamId**  
teamId is a unique identifier assigned to a development team enrolled in the Apple Developer Program.

You can find your teamId on Apple Developer portal:
1. Go to the website: https://developer.apple.com/account.
1. Log in using the account that is used to sign and release your app.
1. Scroll down to the **Membership details** section.
1. Look for the line labeled "Team ID" - the value of your teamId will be displayed there.

iosConfig is provided similarly as TalsecConfig.

## Providing callbacks
The freeRASP action offers multiple callbacks. A callback is an [Action](https://docs.flutterflow.io/actions/actions) that gets triggered when a threat is detected.

To implement callback:
1. Open Action Flow Editor with runRASP action.
1. Open one of dropdown menus labeled "onX" on the right panel (X for given type of reaction, for example onAppIntegrity)
1. In the Action Flow Editor box, click on Open.
1. Implement your reaction.

# Dev vs Release version
The Dev version of freeRASP is utilized during the development phase. It serves the purpose of segregating development and production data, as well as disabling certain checks that are not applicable during the development process. These checks include:

- Emulator usage (onEmulatorDetected, onSimulatorDetected)
- Debugging (onDebuggerDetected)
- Signing (onTamperDetected, onSignatureDetected)
- Unofficial store (onUntrustedInstallationSource, onUnofficialStoreDetected)

# Limitations
**[Android] Minimal SDK level**  
The minimum required Android SDK level for freeRASP is 23. However, FlutterFlow applications have a minimum SDK level of 21. This creates some restrictions:
- Building the app on the web is not possible.
- Downloading the APK from the web is not supported.

To overcome these limitations, we recommend following these steps:
1. Download the code.
1. Manually raise the SDK level in the build.gradle file.

How to raise minimal SDK level: [freeRASP README.md | Android Setup](https://github.com/talsec/Free-RASP-Flutter#android-setup)