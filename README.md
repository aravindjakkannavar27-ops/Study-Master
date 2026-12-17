# Study Master — Flutter starter app

A bilingual (Kannada/English) school and college learning app starter.

## Included
- Home dashboard and learning categories
- School/college subject list
- Kannada/English language toggle
- Sample notes with search
- Save/bookmark lessons (in-memory for this starter)
- A working sample multiple-choice quiz

## Run on Android
1. Install Flutter SDK and Android Studio.
2. Unzip this folder.
3. Open a terminal in the `study_master_flutter` folder.
4. Run:
   ```bash
   flutter pub get
   flutter run
   ```
5. To build an APK:
   ```bash
   flutter build apk --release
   ```
   APK output: `build/app/outputs/flutter-apk/app-release.apk`

## Important
This is a working starter prototype, not a published app. Notes are sample content and bookmarks reset when the app closes. For a production release, add persistent storage, real syllabus content, PDF hosting/downloads, user accounts only if needed, accessibility testing, and app signing.
