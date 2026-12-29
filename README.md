# Tomáš Repčík · Apps, repositories and articles

Here you can find the code from my articles, along with the apps and tools I build.

[Blog](https://tomasrepcik.dev/blog/overview/) · [Portfolio](https://tomasrepcik.dev/projects/) · [Medium](https://tomas-repcik.medium.com/) · [GitHub](https://github.com/Foxpace)

[Apps](#apps) · [Flutter](#flutter) · [Android](#android) · [AI and Python](#ai-and-python) · [Developer tools](#developer-tools) · [Data science](#data-science)

## Apps

| Repository | What you can do |
| --- | --- |
| [SensorBox](https://github.com/Foxpace/SensorBox) | Record sensor data from an Android phone or Wear OS watch and export it to CSV. |
| [Bookish](https://github.com/Foxpace/BookishPlayer) | Listen to your own audiobooks offline on Android and iOS. |
| [VoidLauncher](https://github.com/Foxpace/VoidLauncher) | Schedule which apps appear on your Android home screen. |
| [ShipWing](https://github.com/Foxpace/ShipWing) | Install test builds from Google Play on an Android device. |
| [BluModify](https://github.com/Foxpace/BluModify) | Get a reminder if Bluetooth stays on after you disconnect a device. |
| [Resource Hunt](https://github.com/Foxpace/ResourceHunt) | Write bots in TypeScript and watch them compete for resources in the browser. |
| [FileF](https://github.com/Foxpace/FileF) (archived) | Compare four ways to find the largest files on an Android phone. |

## Flutter

| Repository | What the example covers |
| --- | --- |
| [Flutter Interop FHIR](https://github.com/Foxpace/flutter_interop_fhir) | Reading Android Health Connect records from Dart with generated JNI bindings. |
| [ChatGPT Flutter clone](https://github.com/Foxpace/chatGPT-Flutter-clone) | Sending a chat message and handling the wait, the reply and errors in the UI. |
| [FHIR patient list](https://github.com/Foxpace/ct_task) (archived) | Fetching patients from a FHIR server and displaying them with Flutter BLoC. |

- [How I structure a Flutter monorepo](https://tomasrepcik.dev/blog/2025/2025-07-01-flutter-monorepo/)
- [Targets, build types, flavors and schemes](https://tomasrepcik.dev/blog/2026/2026-03-08-targets-build-types-flavors-schemes/)
- [Solving Flutter’s Gradle issues](https://tomasrepcik.dev/blog/2025/2025-07-20-flutter-gradle-issues/)
- [Golden tests with tolerance](https://tomasrepcik.dev/blog/2024/2024-09-19-flutter-golden-test-with-tolerance/)
- [Building a secure mobile app with Flutter](https://tomasrepcik.dev/blog/2025/2025-10-12-secure-mobile-app/)

## Android

| Repository | Article |
| --- | --- |
| [App start and exit history](https://github.com/Foxpace/android-app-start-exit-info-example) | [Analyzing app startup and shutdown in Android 15](https://tomasrepcik.dev/blog/2024/2024-10-15-android-start-info/) |
| [Type-safe navigation](https://github.com/Foxpace/JetpackCompose-TypeSafe-Navigation) | [Jetpack Compose navigation with type safety](https://tomasrepcik.dev/blog/2024/2024-05-11-android-type-safe-navigation/) |
| [Fused Orientation API](https://github.com/Foxpace/MapView-FusedOrientationApi-Example) | [Updating a compass with the Android Orientation API](https://tomasrepcik.dev/blog/2024/2024-04-15-android-orientation-api/) |
| [BluModify](https://github.com/Foxpace/BluModify) | [End-to-end testing with the robot pattern in Jetpack Compose](https://tomasrepcik.dev/blog/2024/2024-02-06-robot-pattern-compose-testing/) |
| [Screenshot protection](https://github.com/Foxpace/Screenshot-Protection) | [Preventing screenshots and hiding previews in Recents](https://tomasrepcik.dev/blog/2023/2023-12-09-android-securing-screen/) |
| [Animated navigation](https://github.com/Foxpace/JetpackCompose-AnimatedNavigation) | [Screen transitions in Jetpack Compose](https://tomasrepcik.dev/blog/2023/2023-10-29-android-compose-animations/) |
| [Turbine tests](https://github.com/Foxpace/Android-Unit-Testing-with-Turbine) | [Testing flows in a ViewModel with Turbine](https://tomasrepcik.dev/blog/2023/2023-06-08-testing-turbine/) |
| [Hilt example](https://github.com/Foxpace/Hilt-example-project) | [Introduction to dependency injection](https://tomasrepcik.dev/blog/2023/2023-04-11-di-explanation/) and [using Hilt on Android](https://tomasrepcik.dev/blog/2023/2023-05-25-android-hilt/) |
| [Navigation drawer](https://github.com/Foxpace/JetpackCompose-AppDrawerExample) | [Material 3 navigation drawer in Jetpack Compose](https://tomasrepcik.dev/blog/2023/2023-03-04-jetpack-drawer/) |

## AI and Python

| Repository | What you can try | Related reading |
| --- | --- | --- |
| [FastAPI and Pydantic AI](https://github.com/Foxpace/fastapi-pydantic-ai-example) | Send a request to a local model running in llama.cpp. | [Setting up Pydantic AI locally](https://tomasrepcik.dev/blog/2025/2025-09-07-pydantic-ai-intro/) |
| [SLM showcase](https://github.com/Foxpace/slm-showcase) | Extract, validate and search sample lab results in a Python notebook. | [Testing small language models on blood test results](https://tomasrepcik.dev/blog/2026/2026-05-02-local-llms-on-smartphone-research/) |
| [Bun RAG Stack](https://github.com/Foxpace/bun-rag-stack) | Ask questions about a folder of Markdown files. | [Splitting text into chunks for a vector database](https://tomasrepcik.dev/blog/2025/2025-10-19-chunking-text-for-vector-db/) |

- [Running LLMs on smartphones](https://tomasrepcik.dev/blog/2025/2025-12-07-slm-smartphones/)
- [Extracting information with LangExtract and a local LLM](https://tomasrepcik.dev/blog/2025/2025-09-21-langextract-llm/)
- [Python workspaces and monorepos](https://tomasrepcik.dev/blog/2025/2025-10-26-python-workspaces/)

## Developer tools

| Repository | What it does |
| --- | --- |
| [Lintel](https://github.com/Foxpace/flutter_lintel) | Checks Flutter architecture rules in your editor with a Dart analyzer plugin. |
| [barrel_gen](https://github.com/Foxpace/barrel_gen) | Generates Dart export files for a folder, a package or a whole monorepo. |
| [Prompt Storer](https://github.com/Foxpace/Prompt-Storer) | Saves local Codex CLI, Claude Code and GitHub Copilot sessions in an encrypted SQLite database. |

- [Flutter lint rules by category](https://tomasrepcik.dev/blog/2025/2025-08-24-flutter-useful-lints/)
- [Sharing AGENTS.md across coding assistants](https://tomasrepcik.dev/blog/2026/2026-09-20-agents-config/)
- [Why you should generate more code](https://tomasrepcik.dev/blog/2026/2026-09-26-why-you-should-generate-more-code/)

## Data science

| Repository | What it does |
| --- | --- |
| [ECG detectors in Kotlin](https://github.com/Foxpace/Kotlin-Ecg-Detectors) | Finds R peaks in recorded or live ECG signals. |
| [ECG detectors in C++](https://github.com/Foxpace/Cpp_Ecg_Detectors) | Detects R peaks one sample at a time. |
| [SignalScreen](https://github.com/Foxpace/SignalScreen) | Shows which parts of a one-dimensional signal influence a TensorFlow prediction. |

### BeSafeBox

I used [SensorBox](https://github.com/Foxpace/SensorBox) to collect the data for my fall detection app. The [research code](https://github.com/Foxpace/BeSafeBox_research) and [Android app](https://github.com/Foxpace/BeSafeBox_Android_app) are both archived.

1. [How the project started](https://tomasrepcik.dev/blog/2022/2022-09-17-fall-detection-beginning/)
2. [Collecting fall data](https://tomasrepcik.dev/blog/2022/2022-09-25-fall-detection-data-aggregation/)
3. [Interpreting the sensor readings](https://tomasrepcik.dev/blog/2022/2022-09-28-fall-detection-data-interpretation/)
4. [Cleaning the data and extracting features](https://tomasrepcik.dev/blog/2022/2022-10-02-fall-detection-feature-extraction/)
5. [Training the models](https://tomasrepcik.dev/blog/2022/2022-10-05-fall-detection-training-models/)
6. [Testing and converting the model for Android](https://tomasrepcik.dev/blog/2022/2022-10-10-fall-detection-testing/)
7. [Putting the app together](https://tomasrepcik.dev/blog/2022/2022-10-16-fall-detection-together/)

I also wrote about [detecting a car accident with a smartphone](https://tomasrepcik.dev/blog/2022/2022-10-21-car-accident-detection/).
