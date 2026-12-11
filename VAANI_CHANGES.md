# Vaani – changes from upstream Vocable
Based on https://github.com/willowtreeapps/vocable-android (MIT, © 2019 WillowTree, LLC – see LICENSE.md).
- App name -> Vaani; applicationId -> com.vaani.app (namespace unchanged)
- Launcher icons -> lotus mark; adaptive background #00655F
- Removed Firebase Analytics/Crashlytics + google-services plugin (no google-services.json needed)
- NOT done: new features (Hindi phrases, caregiver settings, etc.), builds, tests
## Build
JDK 17+, Android SDK 36: ./gradlew assembleDebug  -> app/build/outputs/apk/debug/
Release: place keystore at repo root; set RELEASE_KEY_ALIAS, RELEASE_KEY_PASSWORD; ./gradlew assembleRelease
