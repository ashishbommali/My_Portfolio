# My Portfolio — Android

A native Android portfolio app built with **Kotlin** and **Jetpack Compose**. It presents projects, skills, and experience in a responsive Material 3 interface.

## Highlights

- Browse and filter projects by category, technology, or keyword
- Explore skills and experience in dedicated sections
- Switch between light, dark, and system themes
- Adapt layouts for phones and larger screens
- Open email, GitHub, and share actions from the app

## Tech stack

- Kotlin 2.2
- Jetpack Compose and Material 3
- Type-safe Navigation Compose
- ViewModel, StateFlow, and lifecycle-aware state collection
- Gradle Kotlin DSL

## Run locally

1. Open this project in Android Studio.
2. Let Gradle sync complete.
3. Run the `app` configuration on an emulator or Android device.

Or build a debug APK from the project root:

```bash
./gradlew :app:assembleDebug
```

## Project structure

```text
app/src/main/java/com/example/
├── data/       # Portfolio content
├── model/      # UI and content models
└── ui/         # App, navigation, screens, components, and theme
```

---

Made by [Ashish Bommali](https://github.com/ashishbommali) · [Contact](mailto:ashishbommali@gmail.com)
