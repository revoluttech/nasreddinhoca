# Hoca'nın Kitapları

A Turkish-language 3D isometric game about **Nasreddin Hoca**. Hoca rides his donkey backwards through
Ottoman-era Akşehir collecting books, dodging naughty children and chatty neighbours, then teaches the
children with puzzles drawn from his fıkras.

**Download the Android app:** [HocaninKitaplari.apk](https://github.com/revoluttech/nasreddinhoca/releases/latest/download/HocaninKitaplari.apk)
(open it on the phone and allow installing from unknown sources when asked).

## Gameplay

- Four levels: Akşehir Çarşısı, Nehir Kenarı, Hoca'nın Bağı, Akşam Meydanı.
- Collect every book; children snatch books back, neighbours follow Hoca and stop him to ask about his
  stories (he answers with the punchline of each fıkra).
- Cross the river on the Ottoman stone bridges — if Hoca rides into the water he gets soaked and the
  donkey runs away for a while.
- Each level ends with a lesson puzzle (choose the punchline, order the story, match sayings, build the
  saying from word tiles). A timer and a best-times table track your runs.

## Repository layout

| Path | What it is |
| --- | --- |
| `web/` | The complete game: one `index.html` plus textures (`tex/`), sprites (`spr/`), 3D characters (`mdl/`, glTF as JSON), sounds (`snd/`), fonts and three.js (`vendor/`). Works offline. |
| `android/` | Minimal Android app (Java, WebView + `WebViewAssetLoader`) that packs `web/` into the APK and runs it full-screen. |
| `.github/workflows/android.yml` | Builds the APK on every push to `main` and publishes it as a GitHub Release. |

## Run the web version locally

```bash
cd web
python3 -m http.server 8000
# open http://localhost:8000  (add ?app=1 for the full-screen app layout)
```

The page must be served over HTTP (not opened as a file) because it loads sounds and models with `fetch`.

## Build the APK yourself

Requires JDK 17 and the Android SDK (Android Studio installs both).

```bash
gradle -p android assembleRelease        # Gradle 8.7+
# → android/app/build/outputs/apk/release/app-release.apk
```

Or open the `android/` folder in Android Studio and press Run.

### Signing

Release builds are signed with the project's release key when these environment variables are set
(in CI they come from the repository's Actions secrets):

| Variable | GitHub secret |
| --- | --- |
| `ANDROID_KEYSTORE_FILE` (path to the `.jks`) | `ANDROID_KEYSTORE_BASE64` (the keystore, base64-encoded) |
| `ANDROID_KEYSTORE_PASSWORD` | `ANDROID_KEYSTORE_PASSWORD` |
| `ANDROID_KEY_ALIAS` | `ANDROID_KEY_ALIAS` |
| `ANDROID_KEY_PASSWORD` | `ANDROID_KEY_PASSWORD` |

Without them the build falls back to the Android debug key. The keystore is never committed (`*.jks` is
in `.gitignore`). Each CI build also produces `HocaninKitaplari.aab`, the App Bundle for Google Play.

## Credits

- Textures, character art, 3D models (Meshy via Higgsfield), music, sound effects and Turkish voice lines
  were generated with Higgsfield.
- Stories are retold from the traditional Nasreddin Hoca fıkras.
- [three.js](https://threejs.org) r128 (MIT) — `web/vendor/`.
- Fonts: Baloo 2 and Nunito (SIL Open Font License) — `web/fonts/`.
