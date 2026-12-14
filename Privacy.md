**English** · [[Русский|Privacy-ru]] · [[עברית|Privacy-he]]

# Privacy

**In short:** typing, correction and learning all happen on the phone, without the internet. The keyboard has no account, no analytics of our own and no ads, and it does not send what you type anywhere, unless you send feedback, or turn on Debug mode or **Also send corrected words**. The few things that go online are listed below: each only when you start it or turn it on, except the daily update check of release builds from GitHub, and Google ML Kit, which once Translate has started it may contact Google by itself.

## What is stored on the phone
All of it lives in the app's private storage, which other apps cannot read.
- **What the keyboard learns:** your words, which word follows which, the typos you make, where on the keys you tap, and which long-press options you pick most. Per language.
- **The clipboard history**, if it is on.
- **The language you last used in each app:** only the app's name and a language code.
- **Your Picture to art choices** for each app: the width and the code block. **Your own instructions** for Fix & style: the last 8.
- **Your background photo:** the keyboard's own copy.
- **Crash reports**, until you report or dismiss them. At most 3 are kept.
- **Feedback messages waiting to be sent**, if one could not go yet.
- **The on-device AI models** and **translation language packs**, if you downloaded them, and the list of models from Hugging Face.
- **Your settings** and recent emoji.

Uninstalling the app removes all of it.

## What is never learned or kept
- Anything typed in **password** fields.
- Anything typed in **private** fields: fields that ask the keyboard not to learn, such as a browser's private tab. The language for the app is not remembered there.
- Anything typed while **Incognito** is on, in any field. New copies stay out of the clipboard history too.
- Anything at all while **Learn from my typing** is off (in **Settings > Dictionary & learning**).
- Copies marked as **sensitive**, such as passwords from a password manager, and anything copied in a password or private field: never kept in the clipboard history.
- Anything typed in the feedback form.

## How to erase it
- **Settings > Dictionary & learning > Forget everything learned** deletes your saved words and everything learned, in every language.
- **Settings > Dictionary & learning > Learned words** deletes single words.
- Turning off **Keep a clipboard history** (in **Settings > Typing**) erases the history, pinned cards too.
- **Remove photo** on the Background page deletes the photo copy.
- **Settings > On-device AI** removes the AI models (in **Models**, opened with **Change model**, or in **Downloads**) and the language packs.

## Backups
Android can back up apps to your Google account and move them to a new phone. Typegrain leaves these out of both: the learned words, the clipboard history, the language per app, the Picture to art choices, the background photo, crash reports, waiting feedback messages, the AI models, the release updater's state, and all debug data (logs, the install id and the token). Your settings and recent emoji are still backed up. A backup made by an older build may hold learned words until the next backup replaces it.

**Settings > Backup and restore** saves your settings, saved words and what the keyboard learned to a file, only when you tap **Save to a file**, and only where you choose. Typegrain uploads nothing. With a password the file is encrypted; without one, anyone who opens it can read your words. The file never holds your clipboard history, background photo, models, Debug mode, tokens, logs or crash reports. It also leaves out which long-press options you pick most, your own Fix & style instructions, the language per app and the Picture to art choices.

## When the app goes online
Each of these happens only after you start it or turn it on, except the update check of release builds from GitHub, which runs by itself once a day (see **Updates** below), and Google ML Kit, which once Translate has started it may contact Google by itself (see the Translate panel below).

**Translate panel: Google ML Kit**
- The translation runs on the phone. Your text is not sent to Google.
- ML Kit starts only when you first open the Translate panel, or tap **Download** in **Settings > On-device AI**. Until then it sends nothing and downloads nothing. After it has started once, it also starts when **Settings > On-device AI** lists the language packs.
- A language pack (about 30 MB) is downloaded from Google only when you tap **Download**. By default only on Wi-Fi.
- Once it runs, ML Kit sends Google usage and diagnostics data, not your text: the languages used, the phone model and Android version, and events such as downloads. The [README](https://github.com/TypeGrain-SW/SmartAIKeyboard#privacy) quotes Google's own pages on this. To keep ML Kit from starting at all, do not open the Translate panel.

**On-device AI models: Hugging Face**
- The default model (about 5 GB) and any other model are downloaded only when you tap **Download**, or add a download link yourself. By default downloads wait for Wi-Fi.
- **Models** (opened with **Change model**) asks Hugging Face for its list of public models when you open it and the saved list is more than a day old, or when you tap Refresh. A model's page asks Hugging Face for that model's details, so the request names the model. Hugging Face sees the phone's IP address, as any website does. If you saved a Hugging Face token for gated models, it goes with these requests and the downloads from Hugging Face; nothing else about you does.
- After that, Fix & style, Fix errors, Punctuation, AI translations and Draw me run on the phone. Nothing you write leaves it.

**Fonts**
- A font marked with a cloud in **Keys & look** is downloaded through Google Play services when you tap it, then kept on the phone.

**Feedback**
- In release builds and the developer's test builds, **Report a bug**, **Request a feature**, **Post an idea** and **Ask a question** open a form in the app. The message you write goes privately to the developer, after you see it in **Preview** and tap **Send**. With it go a random id of this app, which only limits how many messages one phone can send in a day and is shown in **Preview**, and an id of the message, so a retry is not filed twice. For a bug, the build, the phone model and the Android version go with it only while their switch is on. No logs and nothing you typed elsewhere.
- **Open on GitHub instead**, and every feedback row in a build without the crash relay, open GitHub in your browser. You post from your own GitHub account; a bug report comes with the build, the phone model and the Android version filled in, nothing else.
- The wiki pages open in your browser. Nothing is sent from the phone.

**Crash reports**
- When Typegrain stops unexpectedly, it keeps a crash report on the phone and offers it on the Settings home page. The report holds the build, the phone model and the lines of code where it failed, with a small dump about the app's state, never anything you typed. Turn the offer off with **Offer to report crashes** in **Help & feedback**.
- **Report** sends it to the developer's crash relay, once you agree to what it holds. The relay files a public GitHub issue with the stack, the app version and the phone, without the dump. The dump stays private in the relay's own storage and is deleted once processed, at the latest 30 days after it arrives. The relay stores no IP address and deletes its records of reports after 90 days.
- **Send crash reports automatically** (off by default) sends each new crash once at the next start.
- **Open on GitHub** opens the form in your browser instead, without the dump.

**Typing logs (off by default)**
In **Settings > Help & feedback > Typing logs**, two switches can help the keyboard learn from real typing. Each asks first.
- **Anonymous typing stats:** no words or text, only key timings, touch positions and correction counts.
- **Also send corrected words:** on top of that, the word you typed and what it became, only when the keyboard corrected it, you undid a correction, a learned word was taken back or fixed, or you picked a suggestion; for a correction, also up to three other words it considered; and only common dictionary words.
- They go once a day, on Wi-Fi or another unmetered network, through the developer's crash relay, under a random install id. Logs are checked automatically by Typegrain's engine-debugging script: the developer does not read them, and an AI agent looks only at the entries around a mistake the script found. They are deleted after 30 days. Turning a switch off deletes the logs not sent yet.
- Nothing is logged from password, e-mail, web address or private fields, in Incognito, or while learning is off.

**Updates (release builds only)**
- A release build from GitHub looks for a new version on this project's GitHub Releases page by itself, once a day when the keyboard closes; there is no switch for it. No account is used, but GitHub sees the phone's IP address and Android's standard user agent, which names the phone model and the Android version. It downloads one only when you tap **Download and install**. The Google Play build has no updater.

## Debug mode: for testers only
Debug mode is **off by default**, meant for the developer and invited testers, and **not in the Google Play build**.
- Turning it on asks first. While it is on, the keyboard records the keys you press (with where on each key it was touched and how long it was held), the words you type, what it corrected and why, what the suggestion strip showed, the app and the kind of field, and the text of the field when you close the keyboard. It never records password, e-mail or web address fields, private or Incognito fields, or anything while learning is off.
- Turning it on is consent to send this full log, words and text included, through the developer's crash relay, once a day on an unmetered network. The engine-debugging script checks it as above, and it is deleted after 30 days. **Share logs** sends it to an app you pick.
- Turning it off stops recording and deletes the logs not sent yet.
- A tester's GitHub token is only for installing test builds when the relay has none. While a token is saved, the keyboard looks for a test build on GitHub up to every 15 minutes when it closes, even with Debug mode off. **Delete token** stops that.

See [[Debug mode and dev builds|Debug-mode-and-dev-builds]].

## More
- The draft [Privacy Policy](https://github.com/TypeGrain-SW/SmartAIKeyboard/blob/master/docs/legal/privacy-policy.md), also in **Settings > Help & feedback > Privacy policy**.
- The [data inventory](https://github.com/TypeGrain-SW/SmartAIKeyboard/blob/master/docs/legal/data-inventory.md): every network call and every piece of stored data.
