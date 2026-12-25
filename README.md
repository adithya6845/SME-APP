# Vyapaar AI (SME-APP)

Vyapaar AI is an Android application prototype for small-business operations. The repository contains a single Kotlin/Jetpack Compose app with a navigation shell, dashboard, operations screens, an AI chat integration, and a WebView-based voice assistant.

## What is implemented

- A Compose dashboard with sample business metrics, notification cards, and shortcuts to the main screens.
- Navigation for AI Advisor, Business, Insights, and Profile, plus screens for inventory, collections, supplier intelligence, growth simulation, and voice mode.
- In-memory inventory search, stock filters, and add/edit interactions; collections filters and sample payment actions; supplier comparisons; and a growth slider that updates its displayed projection.
- An AI Advisor that posts chat prompts to a configured DronaHQ webhook, and a voice screen that requests microphone permission and loads an external ElevenLabs ConvAI widget.

This is a prototype, not a connected business-management product. Most screens display hard-coded sample values and their edits are not persisted. The CSV and SQLite files under `datasets/` are not read by the Android app. Login, sign-up, password reset, and social-login controls are presentation-only: they do not authenticate users. Several actions (for example, sending payment reminders, requesting supplier quotes, and downloading the growth report) show local UI feedback rather than performing those external operations.

## Requirements

- Android Studio with Android SDK Platform 34 installed.
- JDK 17 installed; the Gradle build requests a Java 17 toolchain.
- An Android device or emulator running API 24 or newer to install the app.
- Internet access for the configured AI chat service and the external voice widget.

The project uses the Gradle wrapper (Gradle 9.3.0), Android Gradle Plugin 8.5.2, Kotlin Android plugin 1.9.24, and Compose. Use the checked-in wrapper rather than installing Gradle separately.

## Build, test, and run

From the repository root:

```sh
./gradlew assembleDebug
./gradlew testDebugUnitTest
./gradlew installDebug
```

`installDebug` requires a connected Android device or a running emulator. There are currently no unit or instrumentation test source files in this repository; the test command is included as the standard Gradle verification entry point.

To open the project in Android Studio, choose **Open** and select this repository directory. Allow Gradle sync to finish, then run the `app` configuration on a device or emulator.

## AI chat configuration

The AI Advisor needs a DronaHQ webhook URL and API key. Configure both as local Gradle properties in the root `local.properties` file (Android Studio may already have created this file for `sdk.dir`):

```properties
dronahq.webhookUrl=<your DronaHQ webhook URL>
dronahq.apiKey=<your DronaHQ API key>
```

Rebuild after changing these values. `local.properties` is ignored by Git; do not commit it or paste credentials into Kotlin source. The values are compiled into the app package, so this local configuration is suitable only for development/testing. Do not distribute an app containing a privileged service key; production use needs a server-side integration that keeps credentials off the device. Without both values, the chat screen reports that it is not configured. If credentials committed by an earlier revision were live, rotate them; removing them from the current source does not erase Git history.

The voice assistant uses the widget and agent identifier currently specified by `VoiceModeScreen.kt`; it is separate from the DronaHQ chat configuration.

## Project layout

```text
app/src/main/java/com/vyapaar/ai/
  MainActivity.kt              Compose app shell and navigation routes
  ui/screens/                  Individual Compose screens
app/src/main/res/values/       App label and theme resources
datasets/                      Sample CSV and SQLite data files (not wired into the app)
gradle/                        Checked-in Gradle wrapper
```

`MainActivity` starts at the splash screen and hosts the app's navigation graph. UI screens are implemented as composables under `com.vyapaar.ai.ui.screens`; shared colors and sample state are currently defined in those screens rather than in a data or repository layer.
