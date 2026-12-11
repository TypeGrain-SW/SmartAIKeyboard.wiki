**English** · [[Русский|Privacy-ru]] · [[עברית|Privacy-he]]

# Privacy

**In short:** typing, correction and learning all happen on the phone, without the internet. The keyboard has no account, no analytics of our own and no ads, and it does not send what you type anywhere. The few things that go online, and only when you start them, are listed below.

## What is stored on the phone
All of it lives in the app's private storage, which other apps cannot read.
- **What the keyboard learns:** your words, which word follows which, the typos you make and where on the keys you tap. Per language.
- **The clipboard history**, if it is on.
- **The language you last used in each app:** only the app's name and a language code.
- **Your Picture to art choices** for each app: the width and the code block.
- **Your background photo:** the keyboard's own copy.
- **Crash reports**, until you report or dismiss them.
- **The on-device AI model** and **translation language packs**, if you downloaded them.
- **Your settings** and recent emoji.

Uninstalling the app removes all of it.

## What is never learned or kept
- Anything typed in **password** fields.
- Anything typed in **private** fields: fields that ask the keyboard not to learn, such as a browser's private tab. The language for the app is not remembered there, and the AI tools are hidden.
- Anything at all while **Learn from my typing** is off (in **Settings > Dictionary & learning**).
- Copies marked as **sensitive**, such as passwords from a password manager, and anything copied in a password or private field: never kept in the clipboard history.

## How to erase it
- **Settings > Dictionary & learning > Forget everything learned** deletes your saved words and everything learned, in every language.
- **Settings > Dictionary & learning > Learned words** deletes single words.
- Turning off **Keep a clipboard history** (in **Settings > Typing**) erases the history, pinned cards too.
- **Remove photo** on the Background page deletes the photo copy.
- **Delete** in **Settings > On-device AI** removes the AI model or a language pack.

## Backups
Android can back up apps to your Google account and move them to a new phone. Typegrain leaves these out of both: the learned words, the clipboard history, the language per app, the Picture to art choices, the background photo, crash reports, the AI model, and all debug data (logs and the token). Your settings and recent emoji are still backed up. A backup made by an older build may hold learned words until the next backup replaces it.

## When the app goes online
Each of these happens only after you start it.

**Translate panel: Google ML Kit**
- The translation runs on the phone. Your text is not sent to Google.
- ML Kit starts only when you first open the Translate panel, or tap **Download** in **Settings > On-device AI**. Until then it sends nothing and downloads nothing. After it has started once, it also starts when **Settings > On-device AI** lists the language packs.
- A language pack (about 30 MB) is downloaded from Google only when you tap **Download**. By default only on Wi-Fi.
- Once it runs, ML Kit sends Google usage and diagnostics data, not your text: the languages used, the phone model and Android version, and events such as downloads. The [README](https://github.com/dm17ryk/SmartAIKeyboard#privacy) quotes Google's own pages on this. To keep ML Kit from starting at all, do not open the Translate panel.

**The on-device AI model**
- Downloaded from Hugging Face (about 5 GB) only when you tap **Download** in **Settings > On-device AI**.
- After that, Fix & style, AI translations and Draw me run on the phone. Nothing you write leaves it.

**Fonts**
- A font marked with a cloud in **Keys & look** is downloaded through Google Play services when you tap it, then kept on the phone.

**Help & feedback and crash reports**
- **Report a bug**, **Request a feature**, **Post an idea**, **Ask a question** and the wiki pages open GitHub in your browser. Nothing is sent from the phone. You post from your own GitHub account.
- A bug report comes with the build, the phone model and the Android version filled in, nothing else.
- When Typegrain stops unexpectedly, it keeps a crash report on the phone and offers it on the Settings home page. The report holds the build, the phone model and the lines of code where it failed, never anything you typed. **Report on GitHub** opens your browser with the report filled in; **Copy** and **Dismiss** are there too. Turn this off with **Offer to report crashes** in **Help & feedback**.

## Debug mode: for testers only
Debug mode is **off by default** and meant for the developer and invited testers. It works only with a GitHub token for the developer's private debug repository.
- While it is on, the keyboard records the keys you press (with where on each key it was touched and how long it was held), what it corrected and why, what the suggestion strip showed, and the text of the field when you close the keyboard. It never records password or private fields.
- With a token saved, it uploads these logs, and the kept crash reports, to the developer's **private** repository, so that typing problems can be fixed.
- When you turn it off, nothing more is recorded, and logs are no longer sent on their own.
- The check for test builds runs whenever a token is saved, even with Debug mode off. **Delete token** stops all of this.

See [[Debug mode and dev builds|Debug-mode-and-dev-builds]].

## More
- The draft [Privacy Policy](https://github.com/dm17ryk/SmartAIKeyboard/blob/master/docs/legal/privacy-policy.md), also in **Settings > Help & feedback > Privacy policy**.
- The [data inventory](https://github.com/dm17ryk/SmartAIKeyboard/blob/master/docs/legal/data-inventory.md): every network call and every piece of stored data.
