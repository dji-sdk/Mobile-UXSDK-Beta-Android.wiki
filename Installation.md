There are various ways this library can be installed and used by developers. 

## Include library as dependency
If you wish to just use this library without making any modifications to the source code, you can use `jitpack.io` to directly add the dependency to your application using the following steps.
1. Add the following at the end of your root `build.gradle` under "repositories" -
```
allprojects {
  repositories {
    ...
    maven { url 'https://jitpack.io' }
  }
}
```
2. Add the dependency to your application's `build.gradle` file with the version you want - 
```
dependencies {
  ...
  implementation 'com.github.dji-sdk:Mobile-UXSDK-Beta-Android:v0.1.0'
}
```

More information from `jitpack.io` on how this can be done [here](https://jitpack.io/#dji-sdk/Mobile-UXSDK-Beta-Android). 

## Include library as a local module
1. Clone the library using git or download it, and open it in Android Studio.
1. Modify the source code if and as required.

### Include the compiled AAR file
If you do not intend to modify the code very often and would like to keep your application's code clean, you can include the library as an AAR file.
1. To build an AAR package with the UXSDK library, open a terminal and navigate to the git folder you have cloned the repository into - `cd path/to/git/folder`
1. Run the command `./gradlew assembleRelease` in the terminal.
1. Once you see `BUILD SUCCESSFUL` in your file manager navigate to the following folder -
`GitClonedFolder -> android-uxsdk-beta -> build -> outputs -> aar`. In this folder you will find the library's AAR file that you can include in your project.
1. To include the file, open your application in Android Studio. Go to `File -> New -> New Module`. Select `Import .JAR/.AAR Package` from the list and click next. Enter the location of the compiled AAR above and then click finish.
1. Make sure the library is listed at the top of your settings.gradle file - `include ':app', ':android-uxsdk-beta'`.
1. Open the app module's `build.gradle` file and add the following to the dependencies block - `implementation project(":android-uxsdk-beta")`.
1. Click `Sync Project with Gradle Files`.

### Include library code as a module
If you intend to make regular changes to the source code, you can directly include the UXSDK library as a module in your application. 
1. Open your application in Android Studio and click `File -> New -> Import Module`.
1. Enter the location of the `android-uxsdk-beta` folder and click finish. 
This copies the library module to your project so you can edit the code as you need.
1. Make sure the library is listed at the top of your settings.gradle file - `include ':app', ':android-uxsdk-beta'`.
1. Open the app module's `build.gradle` file and add the following to the dependencies block - `implementation project(":android-uxsdk-beta")`.
1. Click `Sync Project with Gradle Files`.

More information on how this can be done using Android Studio can be found [here](https://developer.android.com/studio/build/dependencies#dependency-types) and [here](https://developer.android.com/studio/projects/android-library.html#AddDependency).