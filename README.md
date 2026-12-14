# PosePilot AI

PosePilot AI is an Android photography assistant. **It opens straight into the live camera**: it detects where you are, reads the weather and light there, generates an original pose for the best idea, and coaches you live until your pose matches. Everything else (changing place, the full forecast, all ideas, saved poses, settings) is one tap away behind the gear icon.

> Final-year Data Science project · Kotlin · Jetpack Compose · CameraX · MediaPipe Pose Landmarker · Room

| Step | What happens | Main code |
|---|---|---|
| 1. Find the place | Detected automatically when the app opens. You can also search by name or drop a pin on an OpenStreetMap map (Settings → Change place) | `location/`, `ui/live/`, `ui/search/` |
| 2. Read the conditions | Live weather, hourly forecast, sun position, golden/blue hour, safety warnings | `weather/` |
| 3. Get ideas | An explainable recommender ranks photo concepts for this place, light, style and photo type | `posegen/RecommendationEngine.kt` |
| 4. Generate a pose | 83 directed, realistic poses across 12 occasions (everyday, marriage proposal, engagement, wedding, anniversary, birthday, graduation, professional, travel, friends, family, maternity). Every pose is unique to its occasion. The generator adds small natural variation and mirroring, and avoids repeating your recent poses | `posegen/ConceptLibrary.kt`, `posegen/PoseGenerator.kt` |
| 5. Pose with live guidance | MediaPipe tracks 33 body landmarks. The app compares joint angles with the target, shows a skeleton, a ghost outline and a 0–100 score, and gives corrections | `vision/`, `feedback/`, `ui/camera/` |
| 6. Reference photos | Openly licensed Wikimedia Commons photos, each labelled *Verified at this location*, *Strongly associated* or *Nearby — not this exact spot*. If there are none, the app says so | `photos/` |

**No API keys are needed.** Every core service (Open-Meteo, OpenStreetMap Nominatim and tiles, Wikimedia Commons) is free and keyless. AI illustrations are the only optional feature that needs a key, and that key stays on your own server (see [API integration](docs/API_INTEGRATION.md)).

---

## Documentation

| Document | Contents |
|---|---|
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Layers, data flow, the pose maths, folder structure, permissions, privacy and security |
| [docs/DATABASE.md](docs/DATABASE.md) | Room schema (6 tables), ER diagram, queries |
| [docs/API_INTEGRATION.md](docs/API_INTEGRATION.md) | Each external API: endpoints, quotas, attribution, licensing, caching and offline behaviour |
| [docs/TESTING_AND_EVALUATION.md](docs/TESTING_AND_EVALUATION.md) | Test strategy and the evaluation plan with metrics (pose detection, location relevance, feedback accuracy, latency, usability, reliability) |
| [docs/ROADMAP.md](docs/ROADMAP.md) | 8-week plan built in testable phases, with a beginner explanation of each step |
| [evaluation/](evaluation/) | Python scripts that compute the evaluation metrics |

---

## Setup on Windows with Android Studio (step by step)

### 1. Install the tools
1. Install **Android Studio** (Ladybug 2024.2 or newer): <https://developer.android.com/studio>. Keep the default options. It installs the Android SDK and its own Java (JDK 17/21), so you don't need to install Java yourself.
2. On first launch, follow the setup wizard. Choose **Standard**, then accept the licences.
3. *(Optional)* Install **Git for Windows** if you want version control: <https://git-scm.com/download/win>.

### 2. Open the project
1. Android Studio → **File → Open** → select the `PosePilot AI` folder (the one that contains `settings.gradle.kts`).
2. Click **Trust Project**.
3. Wait for **Gradle sync** to finish (bottom status bar). The first time takes 5–15 minutes because it downloads Gradle and the libraries.
   - Android Studio creates `local.properties` with your SDK path automatically.
   - The first build also downloads the pose model (`pose_landmarker_lite.task`, about 5.5 MB) into `app/src/main/assets/`. This is done by the `downloadPoseModel` task in `app/build.gradle.kts`.
4. *(Recommended)* Open `local.properties` and add the line from `local.properties.example`:
   ```properties
   UA_CONTACT=https://github.com/<your-username>/posepilot-ai
   ```
   Wikimedia and OpenStreetMap ask every app to identify itself with a contact address.

### 3. Run on a phone (recommended, because the camera matters)
1. On your Android phone (Android 8.0 or newer): **Settings → About phone →** tap **Build number** 7 times to enable Developer options.
2. **Settings → System → Developer options →** turn on **USB debugging**.
3. Connect the phone with a USB cable and allow the debugging prompt on the phone.
4. In Android Studio, select your phone in the device dropdown and press **Run ▶**.

An **emulator** also works for everything except realistic camera testing. Use **Device Manager → Create device → Pixel 7 → API 35**. In the AVD's advanced settings, set the front camera to *Webcam0* so the emulator can see you through your laptop camera.

### 4. Run the tests
- **Unit tests** (pure Kotlin logic, no phone needed): open the Gradle panel → `app → Tasks → verification → testDebugUnitTest`. Or run this in the Android Studio terminal:
  ```powershell
  .\gradlew.bat testDebugUnitTest
  ```
  The report is saved to `app/build/reports/tests/testDebugUnitTest/index.html`.
- **Instrumented tests** (Room database, need a phone or emulator): `.\gradlew.bat connectedDebugAndroidTest`

### Troubleshooting
| Problem | Fix |
|---|---|
| `SDK location not found` | Open the project in Android Studio once (it writes `local.properties`), or add `sdk.dir=C\:\\Users\\<you>\\AppData\\Local\\Android\\Sdk` to it |
| Command-line Gradle uses the wrong Java | In PowerShell: `$env:JAVA_HOME="C:\Program Files\Android\Android Studio\jbr"` |
| Model download fails (offline or behind a firewall) | Download the [model](https://storage.googleapis.com/mediapipe-models/pose_landmarker/pose_landmarker_lite/float16/latest/pose_landmarker_lite.task) manually and save it to `app/src/main/assets/pose_landmarker_lite.task` |
| Camera screen crashes or shows a black screen on an older phone | Settings → turn off **Use GPU for pose detection** |
| Map tiles don't load | Check your internet connection. OSM tiles also need a correct User-Agent, which the app sets automatically |
| Build fails with "insufficient memory" / daemon disappeared | Close Chrome and other heavy apps, or lower `org.gradle.jvmargs` in `gradle.properties` to `-Xmx2g` |
| "The paging file is too small" / `hs_err_pid*.log` files appear | Windows has no (or too small a) paging file, so Java cannot reserve memory even when RAM looks free. **Settings → System → About → Advanced system settings → Performance → Settings → Advanced → Virtual memory → Change →** tick *Automatically manage paging file size for all drives* → OK → restart the PC |
| "Unsupported class file major version 69" | Gradle is running on Java 25. Use Android Studio's bundled JDK (or JDK 17–23). Also check `gradle/wrapper/gradle-wrapper.properties` still says `gradle-8.10.2`: if an IDE "upgrade Gradle" prompt changed it to 9.x, change it back, because AGP 8.6.1 does not support Gradle 9 |
| OneDrive "file in use" errors during build | Pause OneDrive sync while building, or move the project to a folder outside OneDrive such as `C:\dev\PosePilotAI` |

---

## Folder structure

```
PosePilot AI/
├── app/
│   ├── build.gradle.kts            # dependencies, model download task, BuildConfig fields
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml # permissions, FileProvider, backup rules
│       │   ├── assets/             # pose_landmarker_lite.task (downloaded at build)
│       │   ├── res/                # icon, theme, xml rules
│       │   └── java/com/posepilot/ai/
│       │       ├── PosePilotApp.kt, MainActivity.kt
│       │       ├── di/             # AppContainer – manual dependency injection
│       │       ├── navigation/     # routes + NavHost (camera-first)
│       │       ├── ui/             # Compose screens: live (camera-first home), search, plan, pose, camera, history, settings hub, components, theme
│       │       ├── location/       # Place model, OSM Nominatim API, classifier, GPS
│       │       ├── weather/        # Open-Meteo API, sun calculator, lighting analyzer, safety advisor
│       │       ├── photos/         # Wikimedia Commons API, location-relevance scoring
│       │       ├── posegen/        # pose model, kinematics, choreography, occasion pose library, recommender, generator, illustrations
│       │       ├── camera/         # CameraX preview/analysis/capture
│       │       ├── vision/         # MediaPipe wrapper, landmark smoothing, geometry, joint-angle features
│       │       ├── feedback/       # comparison/score, corrections, framing, de-flicker, guidance engine
│       │       └── data/           # Room db (entities, DAOs), repositories, network, caching
│       ├── test/                   # JVM unit tests (fast, no phone)
│       └── androidTest/            # Room tests on device
├── docs/                           # architecture, database, APIs, testing/evaluation, roadmap
├── evaluation/                     # Python scripts for the evaluation chapter
├── gradle/libs.versions.toml       # all library versions in one place
└── local.properties.example        # optional settings (never commit local.properties)
```

## Tech stack and versions

| Area | Library | Version |
|---|---|---|
| Language/build | Kotlin, AGP, Gradle | 2.0.20, 8.6.1, 8.10.2 |
| UI | Jetpack Compose BOM, Material 3, Navigation | 2024.09.03, (BOM), 2.8.2 |
| Camera | CameraX | 1.3.4 |
| Pose detection | MediaPipe Tasks Vision (Pose Landmarker lite) | 0.10.14 |
| Database | Room (+ KSP) | 2.6.1 |
| Networking | Retrofit, OkHttp, kotlinx.serialization | 2.11.0, 4.12.0, 1.7.3 |
| Images / map / GPS | Coil, osmdroid, Play Services Location | 2.7.0, 6.1.18, 21.3.0 |

`minSdk 26` (Android 8.0) · `targetSdk 35` (Android 15).

## Honesty and safety principles built into the app
- **Location relevance:** the app never shows an unrelated photo as if it were the chosen location. Every photo carries a label. Photos more than 2× the place radius away are dropped. When nothing verified exists, a banner says so.
- **Originality and realism:** every pose is choreographed as a whole (no random mix of limbs), written for one occasion only, and varied within natural ranges each time. Unit tests check that no two poses in the library are alike and that every angle stays within realistic body limits. Each result is checked against your recent poses. The app calls it "a freshly composed variation" and explicitly says similar poses exist elsewhere. It never claims a pose is unique.
- **Licensing:** only CC0, public domain, CC BY and CC BY-SA photos are shown, each with author and licence, linking to its source page.
- **Safety:** thunderstorm, wind, heat, cold, UV, fog, darkness, water and edge warnings. Storms restrict ideas to sheltered concepts.
- **Privacy:** camera frames are processed on the device and never uploaded. All data stays local and is excluded from backup. History can be turned off. Everything can be deleted in one tap.
