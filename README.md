# BB Ki Vines Official — Android App (2018 eAbhiSoft Archive)

A lightweight Android website-to-app build created in **2018** under [**eAbhiSoft**](https://abitnav.github.io/eAbhiSoft/), wrapping the **BB Ki Vines** YouTube channel playlists inside a native Android splash-screen + `WebView` experience.

> **Archive Notice:** This repository is preserved as a **2018 historical project**. It targets legacy **Android API 26 (Android 8.0 Oreo)** using **Android Gradle Plugin 3.0.1** and **Gradle 4.1**, and is not actively maintained for modern Android SDKs or Play Store target-API requirements.

---

## Historical Context

Built in March 2018 as part of the [**eAbhiSoft**](https://abitnav.github.io/eAbhiSoft/) showcase of creator-focused Android website-to-app builds, this app provides quick mobile access to the BB Ki Vines YouTube playlists (`https://www.youtube.com/channel/UCqwUrj10mAEsqezcItqvwEw/playlists`) with an initial splash screen and in-app back-navigation handling.

---

## Tech Stack

| Component | Version / Details |
| :--- | :--- |
| **Language** | Java |
| **Platform** | Android SDK (`minSdkVersion 15`, `compileSdkVersion 26`, `targetSdkVersion 26`) |
| **Build System** | Gradle `4.1` (`gradle-wrapper.properties`) & Android Gradle Plugin `3.0.1` |
| **UI & Support Libraries** | `com.android.support:appcompat-v7:26.1.0`, `constraint-layout:1.0.2`, `android.webkit.WebView` |
| **Testing (Template)** | JUnit `4.12`, Android Support Test Runner `1.0.1`, Espresso `3.0.1` |

---

## App Flow & Implementation Notes

1. **Splash Screen (`MainActivity` / `activity_main.xml`)**:
   - Displays a full-screen background (`@drawable/ab`) with a `LOADING...` indicator under `Theme.AppCompat.Light.NoActionBar`.
   - Waits `2000` ms using `android.os.Handler.postDelayed(...)` and launches `Main2Activity`.
2. **WebView Container (`Main2Activity` / `activity_main2.xml`)**:
   - Requests `android.permission.INTERNET` in `AndroidManifest.xml`.
   - Loads `https://www.youtube.com/channel/UCqwUrj10mAEsqezcItqvwEw/playlists` inside a full-screen `WebView` with JavaScript enabled and an in-app `WebViewClient`.
   - Overrides `onBackPressed()` so hardware/system back navigates within the `WebView` history (`web.canGoBack()`) before exiting the activity.

---

## Repository Structure

```text
BB/
├── .gitignore
├── LICENSE
├── README.md
└── BBKiVinesOfficial/
    ├── .gitignore
    ├── build.gradle                              # Top-level Gradle config (AGP 3.0.1)
    ├── gradle.properties
    ├── settings.gradle
    ├── gradlew / gradlew.bat                     # Gradle 4.1 wrapper
    ├── gradle/wrapper/
    └── app/
        ├── build.gradle                          # App module config (API 26)
        ├── proguard-rules.pro
        └── src/
            ├── main/
            │   ├── AndroidManifest.xml
            │   ├── java/com/example/abhinav/bbkivinesofficial/
            │   │   ├── MainActivity.java         # 2s splash screen
            │   │   └── Main2Activity.java        # WebView + back navigation
            │   └── res/
            │       ├── drawable/                 # Splash & icon assets (ab.jpg, ic.jpg)
            │       ├── layout/                   # activity_main.xml, activity_main2.xml
            │       ├── mipmap-*/                 # Launcher icons
            │       └── values/                   # colors.xml, strings.xml, styles.xml
            ├── test/                             # Local unit test template
            └── androidTest/                      # Instrumented test template
```

---

## Setup & Build Notes (Legacy Toolchain)

Because this project uses **Android Gradle Plugin 3.0.1**, **Gradle 4.1**, and `jcenter()`, opening or compiling it today requires a compatible legacy environment:

1. **Prerequisites**:
   - **JDK 8** (Gradle 4.1 / AGP 3.0.1 are not compatible with modern JDKs such as JDK 17/21).
   - **Android SDK** with **Android SDK Platform 26** and matching Build Tools installed.
   - Android Studio (or CLI with `ANDROID_HOME` configured).
2. **Open / Build**:
   ```bash
   cd BBKiVinesOfficial
   ./gradlew assembleDebug
   ```
   > Note: `jcenter()` was sunsetted for new package resolutions in later years; cached dependencies or mirror repositories may be required when building offline/fresh.
3. **Screenshots**:
   - No runtime emulator screenshots are bundled in this archive; visual assets are limited to the app's launcher icon (`ic.jpg`) and splash artwork (`ab.jpg`) inside `BBKiVinesOfficial/app/src/main/res/drawable/`.

---

## License

This project is licensed under the [MIT License](LICENSE) — Copyright (c) 2026 Abhinav Jha.
