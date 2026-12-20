# Hoca'nın Kitapları

A Turkish-language 3D isometric game about **Nasreddin Hoca**. Hoca rides his donkey backwards through
Ottoman-era Akşehir collecting books, dodging naughty children and chatty neighbours, then teaches the
children with puzzles drawn from his fıkras.

**Download the Android app:** [HocaninKitaplari.apk](https://github.com/revoluttech/nasreddinhoca/releases/latest/download/HocaninKitaplari.apk)
(open it on the phone and allow installing from unknown sources when asked).

## Gameplay

- Four levels that get harder: level 1 has 5 books, one slow child and one neighbour; level 4 has 8 books,
  four fast children and three neighbours.
- Each level starts with a summary of one of **30 fıkras** (retold in our own words), drawn at random
  without repeats until all 30 have been played.
- In the last level a pile of hay (saman) pops up at random; if the donkey eats it, it runs 1.5× faster for 8 seconds. A şıra chest also appears now and then: drinking from it gives Hoca +1 life (up to 5).
- Every time Hoca picks up a book, the children run away from him for 3 seconds (they don't want a lesson!).
- Collect the glowing books. The donkey smells the nearest book and a golden arrow points the way.
- Hoca has **3 lives**: a child catching him (and snatching a book) or riding into the river costs one.
  Neighbours only stop him to ask about his stories. Hoca blinks only when a life is lost.
- When every book is collected, the children and neighbours gather around Hoca and he tells the level's
  story (voiced, with subtitles, skippable). Then come questions about that story: choose Hoca's
  punchline, put the scenes in order, build his saying from word tiles.
- A first-run visual guide explains the controls and every object; it is always available from the
  `?` button. A timer and a best-times table track your runs.

## Repository layout

| Path | What it is |
| --- | --- |
| `web/` | The complete game: one `index.html` plus textures (`tex/`), sprites (`spr/`), 3D characters (`mdl/`, glTF as JSON), sounds and story narrations (`snd/`), guide icons (`ui/`), fonts and three.js (`vendor/`). Works offline. |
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
