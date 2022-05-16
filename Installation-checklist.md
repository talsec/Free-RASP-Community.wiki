If you experience any issues after installing freeRASP, please go through the following checklist to ensure you've done everything right.

### :ballot_box_with_check: You set all values correctly.
Double-check that you've set the correct values for all variables. Make sure you haven't made any typos or mistakes during installation and that you've set up a valid email address for receiving Security Reports.

You can do that in the following steps:

1. Setting the correct values in the configuration.
    
    For **Android** that includes:

    Having a correct URL in `build.gradle`.
    ```
    maven { url "https://nexus3-public.monetplus.cz/repository/ahead-talsec-free-rasp" }
    ```
    Going over the values in `companion object`.

    ```
    companion object {
    private const val expectedPackageName = "com.aheaditec.talsec.demoapp" // Don't use Context.getPackageName!
    private const val expectedSigningCertificateHashBase64 = "mVr/qQLO8DKTwqlL+B1qigl9NoBnbiUs8b4c2Ewcz0k=" // Replace with your release (!) signing certificate hash
    private const val watcherMail = "john@example.com" // for Alerts and Reports
    private val supportedAlternativeStores = arrayOf(
        // Google Play Store and Huawei AppGallery are supported out of the box, you can pass empty array or null or add other stores like the Samsung's one:
        "com.sec.android.app.samsungapps" // Samsung Store
        )
    }
    ```

    For **iOS**, check the values in `AppDelegate`:

    ```
    let config = TalsecConfig(appBundleIds: ["YOUR_APP_BUNDLE_ID"], appTeamId: "YOUR TEAM ID", watcherMailAddress: "WATCHER EMAIL ADDRESS")
    ```

    For **Flutter**, go over the configuration for Android, iOS or both:
    ```
    TalsecConfig config = TalsecConfig(
      
      // For Android
      androidConfig: AndroidConfig(
        expectedPackageName: 'YOUR_PACKAGE_NAME',
        expectedSigningCertificateHash: 'HASH_OF_YOUR_APP',
        supportedAlternativeStores: ["com.sec.android.app.samsungapps"],
      ),

      // For iOS
      iosConfig: IOSconfig(
        appBundleId: 'YOUR_APP_BUNDLE_ID',
        appTeamId: 'YOUR_APP_TEAM_ID',
      ),

      // Common email for Alerts and Reports
      watcherMail: 'your_mail@example.com',
    );
    ```

2. Choosing the Dev version when debugging and the Release version on publishing.
    
    **Android**
    ```
    // Talsec Release
    releaseImplementation 'com.aheaditec.talsec.security:TalsecSecurity-Community:X.X.X-release'
    // Talsec Debug
    debugImplementation 'com.aheaditec.talsec.security:TalsecSecurity-Community:X.X.X-dev'
    ```
    
    **iOS**
    ```
    // Release version
    ./Release/TalsecRuntime.xcframework/
    // Debug version
    ./Debug/TalsecRuntime.xcframework/
    ```
3. Flutter and Android version require Computing the Signing certificate hash correctly and converting it to Base64 form. You should follow [this guide](https://github.com/talsec/Free-RASP-Android/wiki/Getting-your-signing-certificate-hash-of-app) on how to do that. If you are experiencing problems with hash conversion, use the approach outlined in [this thread](https://github.com/talsec/Free-RASP-Flutter/issues/14#issuecomment-1069069957).

### :ballot_box_with_check: You've accepted the Elastic invitation.
To access Security Reports, you need to confirm the invitation you received from Elastic. If you have not received an invitation mail, please contact us at [info@talsec.app](mailto:info@talsec.app).

Invitation mail should have the following form.

![Invitation email](https://raw.githubusercontent.com/talsec/Free-RASP-Community/master/visuals/email.PNG)

### :ballot_box_with_check: You are using the latest version.
As the older versions of freeRASP may cause some issues, switching to the latest release is recommended. Furthermore, the current version includes essential fixes and additions. 

You can check the latest version for each freeRASP submodule:

* [Android](https://github.com/talsec/Free-RASP-Android/releases/latest)
* [iOS](https://github.com/talsec/Free-RASP-iOS/releases/latest)
* [Flutter](https://github.com/talsec/Free-RASP-Flutter/releases/latest)

### :ballot_box_with_check: The issue you encountered is not solved.
Someone may have already solved the problem you are currently experiencing. You can check out all closed issues and look for the similarities. If your problem is new, feel free to open up a new issue in a corresponding [Android](https://github.com/talsec/Free-RASP-Android/issues), [iOS](https://github.com/talsec/Free-RASP-iOS/issues), or [Flutter](https://github.com/talsec/Free-RASP-Flutter/issues) repository or [contact us](mailto:info@talsec.app), as our team is always ready to help.