# Building and contributing

## Build
You need JDK 17 (the JBR bundled with Android Studio works) and the Android SDK.

```sh
./gradlew :app:assembleDebug        # debug APK in app/build/outputs/apk/debug/
./gradlew :app:testDebugUnitTest    # unit tests
```

On Windows, write `sdk.dir` in `local.properties` with forward slashes, for example `sdk.dir=C:/Users/you/AppData/Local/Android/Sdk`.

## How the work is organised
- **Every change starts with an issue.** Use the [Bug or Feature form](https://github.com/dm17ryk/SmartAIKeyboard/issues/new/choose).
- Each issue has labels for **type** (`type: bug`, `type: feature`, and so on), **area**, **priority** and **effort** (`effort: S/M/L`), and a **milestone**, which is its roadmap stage.
- The [project board](https://github.com/users/dm17ryk/projects/6) shows each item's status (Backlog, Ready, In progress, In review, Done) and its planned dates.

## Pull requests
1. Branch from `master`, named `feat/...`, `fix/...` or `docs/...`.
2. Open a PR whose description says `Closes #N`, and give it the issue's milestone and labels.
3. CI runs the unit tests and builds a debug APK. A code review must pass on the latest commit.
4. When both pass and every review thread is resolved, the PR is squash-merged.

## Ground rules
- Ideas from other keyboards are welcome. Their code, assets, names and texts are not: everything here is written from scratch.
- Typing stays **offline**. Nothing a user types may leave the phone, except through the opt-in Debug mode.
