# ACTION_INSTALL_PACKAGE 
   
>Added in API level 14 Deprecated in API level 29
```java
public static final String ACTION_INSTALL_PACKAGE
```
This constant was deprecated in API level 29.
use PackageInstaller instead

Activity Action: Launch application installer.

Input: The data must be a content: URI at which the application can be retrieved. As of `Build.VERSION_CODES.JELLY_BEAN_MR1`, you can also use "package:" to install an application for the current user that is already installed for another user. You can optionally supply `EXTRA_INSTALLER_PACKAGE_NAME`, `EXTRA_NOT_UNKNOWN_SOURCE`, `EXTRA_ALLOW_REPLACE`, and `EXTRA_RETURN_RESULT`.

Output: If `EXTRA_RETURN_RESULT`, returns whether the install succeeded.

Note:If your app is targeting API level higher than 25 you need to hold `Manifest.permission.REQUEST_INSTALL_PACKAGES` in order to launch the application installer.

See also:

    `EXTRA_INSTALLER_PACKAGE_NAME`
    `EXTRA_NOT_UNKNOWN_SOURCE`
    `EXTRA_RETURN_RESULT`

Constant Value: "android.intent.action.INSTALL_PACKAGE" 