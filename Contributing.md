**English** · [[Русский|Contributing-ru]] · [[עברית|Contributing-he]]

# Building and contributing

## Build
You need JDK 17 (the JBR bundled with Android Studio works) and the Android SDK.

```sh
./gradlew :app:assembleDebug        # debug APK in app/build/outputs/apk/debug/
./gradlew :app:testDebugUnitTest    # unit tests
```

On Windows, write `sdk.dir` in `local.properties` with forward slashes, for example `sdk.dir=C:/Users/you/AppData/Local/Android/Sdk`.

## How the work is organised
- **Every change starts with an issue.** Use the [Bug or Feature form](https://github.com/TypeGrain-SW/SmartAIKeyboard/issues/new/choose).
- Each issue has labels for **type** (`type: bug`, `type: feature`, and so on), **area**, **priority** and **effort** (`effort: S/M/L`), and a **milestone**, which is its roadmap stage.
- The [project board](https://github.com/users/dm17ryk/projects/6) shows each item's status (Backlog, Ready, In progress, In review, Done) and its planned dates.
- Ideas and questions go to [Discussions](https://github.com/TypeGrain-SW/SmartAIKeyboard/discussions).

## Pull requests
1. Branch from `master`, named `feat/...`, `fix/...` or `docs/...`.
2. Open a PR whose description says `Closes #N`, and give it the issue's milestone and labels.
3. CI runs the unit tests, builds a debug APK and compares the screenshot tests. A code review must pass on the latest commit.
4. A pull request with a user-visible change adds a change note in `changes/`; the app shows the notes in **About > What's new** and the **Test guide**.
5. When both pass and every review thread is resolved, the PR is squash-merged.

## License of contributions
- Typegrain's code is source-available under the [PolyForm Noncommercial License 1.0.0](https://github.com/TypeGrain-SW/SmartAIKeyboard/blob/master/LICENSE), not open source. The author also offers [commercial licenses](https://github.com/TypeGrain-SW/SmartAIKeyboard/blob/master/COMMERCIAL.md).
- A contribution is accepted only under a contributor license agreement (CLA), asked for in the pull request before it is merged. You keep the copyright in your contribution. See [CONTRIBUTING.md](https://github.com/TypeGrain-SW/SmartAIKeyboard/blob/master/CONTRIBUTING.md).

## Documentation
- The README comes in three languages: `README.md`, `README.ru.md` and `README.he.md`. Change all three together.
- Each wiki page has a Russian (`-ru`) and a Hebrew (`-he`) version. Hebrew pages are wrapped in `<div dir="rtl">`.

## Ground rules
- Ideas from other keyboards are welcome. Their code, assets, names and texts are not: everything here is written from scratch.
- Typing stays **offline**. Nothing a user types may leave the phone, except through the opt-in Debug mode.
