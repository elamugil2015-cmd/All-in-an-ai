# OmniVoice AI — Java 17 Android project

This is a Flutter Android application. Java 17 is used by the Android build runner; the app source is Dart/Flutter.

## Included
- `lib/main.dart`: OmniVoice multilingual chat/voice UI
- `backend/`: FastAPI API for Gemini chat, Sarvam speech services and OpenAI fallback
- `android/`: Android Gradle project files, manifest, MainActivity and Gradle Wrapper scripts/properties
- `.github/workflows/build-apk.yml`: Java 17 + Flutter APK workflow

## Important setup
1. Deploy `backend/` to a trusted HTTPS host. Install packages from `backend/requirements.txt`.
2. Set server environment variables `GEMINI_API_KEY`, `OPENAI_API_KEY`, and/or `SARVAM_API_KEY`. Never put real API keys in the app or commit them to GitHub.
3. Replace the placeholder `baseUrl` in `lib/main.dart` with your deployed backend HTTPS URL.
4. Upload the contents of this folder to the root of a new GitHub repository and commit.
5. Open **Actions → Build OmniVoice Android APK**. Download the APK from the workflow Artifacts.

## Gradle Wrapper note
The Android wrapper scripts (`android/gradlew`, `android/gradlew.bat`) and `gradle-wrapper.properties` are included. The binary `gradle-wrapper.jar` is fetched by the workflow from the official Gradle v8.10.2 source if it is absent, then the workflow makes `android/gradlew` executable. This avoids the previous incorrect root-level `chmod gradlew` step.

The first build requires internet access to download Gradle, Android SDK components and Flutter packages.
