**English** · [[Русский|Settings-ru]] · [[עברית|Settings-he]]

# Settings reference

Open the settings from the Typegrain app icon, or with the **Settings** tool on the keyboard. The home page has **Enable keyboard**, **Switch keyboard**, a **Try typing here** field and the list of pages below. On a tablet every page keeps a readable width in the middle of the screen. In Hebrew the pages read right to left.

With Debug mode on, the **Try typing here** field has two buttons under it: **Done** takes the text as a sent message (the keyboard logs it and learns from it, and the field empties), and **Send logs** sends the logs at once and says what it did under the buttons.

On a fresh install, once the keyboard is on and chosen, Settings shows one step, **Help make Typegrain better**: why crash reports help, with three pictures of how they work, and how to send feedback. **Turn it on** shows you the switch; nothing is sent until you tap it and agree. **Help & feedback** opens the step again.

The look and feel pages (Themes, Background, Keys & look, Lights, Sound & vibration, Typing) keep the live keyboard pinned to the page. On Keys & look and Lights it sits above the page, where small details show best.

| Page | What is there |
|---|---|
| **Themes** | **Mode:** System, Light, Dark or AMOLED. Color themes in collections, and Material You. See [[Themes and look\|Themes-and-look]]. |
| **Background** | Materials, Moods or your own photo behind the keys, and **Use keys that match the background**. |
| **Keys & look** | **Key shape** with **Corner rounding**, **3D height** and **Reset to the shape's own**. **Realism:** Realistic mechanical keycaps, Entrance animation, Keyboard case. **Accents:** Shift and Delete in the accent color, Glowing spectrum letters. **Size:** Large keys, Keyboard height, Responsive keys, Key width, Letter size, Space between keys, Key spring. **Legends:** Font and weight, Symbols in the corner of keys, Capital letters on keys. |
| **Lights** | **Backlight:** Backlight brightness, Function key legends. **RGB effects** and Light brightness. **Reflections and pressed key:** Reflections, Reflection strength, Color the pressed key, Pressed key color, Use the theme's accent color, Use the color of the app you type in, Keep Shift lit while it is on. |
| **Sound & vibration** | **Sound:** the key sound, Sound volume, Mute when the phone is silent, Try it. **Vibration:** Vibration, Vibrate on key release too. **Space bar:** Own strength for the space bar, Space bar vibration. **Ticks:** Tick while moving the cursor, Tick while deleting. See [[Keys and long press\|Keys-and-long-press]]. |
| **Typing** | **Typing:** Capitalize the start of sentences, Capitalize names, Double space types a period, Hold space and slide to move the cursor, Faster delete while holding, Enlarged letter while pressing, Most picked long-press option first, Long-press time. **Beside the space bar:** Comma key, Period key. **Language:** Each app's own, Last used or Always one. **One-handed mode:** Off, Left or Right. **Privacy:** Incognito. **Clipboard:** Keep a clipboard history, and how long copies stay (15 min, 1 hour, 6 hours). **Toolbar:** Group the tools. |
| **Autocorrect & suggestions** | **Autocorrect:** Off, Gentle, Normal or Strong. **Suggestions:** Personal suggestions, Emoji suggestions, Emoticons ↔ emoji. See [[Typing and autocorrect\|Typing-and-autocorrect]]. |
| **Dictionary & learning** | **Learning:** Learn from my typing. **Saved words:** the way to the **Learned words** page. **Start over:** Forget everything learned. |
| **Learned words** | Opened from Dictionary & learning: the words per language, Search, Newest or Most used, Add word, Keep, Edit, Delete, and Removed with Restore. |
| **Backup and restore** | **Save to a file** and **Restore from a file**, below. |
| **On-device AI** | The model the keyboard runs now, with its size and where it last ran, and **Change model**, which opens **Models**; **Try it** with a style, a language and where to run it (Auto, NPU, GPU, CPU); **Translation language packs** with Download only on Wi-Fi, search, and Download or Delete for each language. See [[Translate and style\|Translate-and-style]]. |
| **Models** | Opened from On-device AI: the **Default** model, **Your models** with **Add your own: a file or a link**, **For this phone** and **More models**, a catalogue of models from Hugging Face with search and **Filters**. **Downloads** shows the models downloading and the ones on this phone. |
| **Help & feedback** | **Feedback:** Report a bug, Request a feature, Post an idea, Ask a question, and Help make Typegrain better. **Help:** pages of this wiki, All pages, and the **Emoticons ↔ emoji** table. **Crash reports:** Offer to report crashes, Send crash reports automatically. **Typing logs:** Anonymous typing stats, Also send corrected words. **Legal:** Open source, Privacy policy, Terms of use. |
| **Debug** | Off by default, for testers. Not in the Google Play build. See [[Debug mode and dev builds\|Debug-mode-and-dev-builds]]. |
| **Open source** | The word lists, data, fonts and libraries in the app, with their authors and licenses. |
| **About** | Version and build number, when and where the build was made and installed, **What's new** (every change by day), the **Test guide** (what to try in this build, untried first), **Updates** (in release builds), the code license (PolyForm Noncommercial 1.0.0), the licenses of the data the app ships with, and the legal links. |

## Feedback
In builds with the developer's crash relay (release builds and the developer's test builds), the four feedback rows open a form in the app: a bug, a feature, an idea or a question, with a title, your message and an optional contact. No GitHub account is needed: the message goes privately to the developer.
- For a bug, **Add the build, phone model and Android version** (on by default) adds exactly those, and the form shows what they are.
- **Preview** shows the whole message as it will be sent. **Send** sends it.
- Without a connection, or past the daily limit, the message is kept on the phone and goes by itself later. The form lists the waiting messages, each with **Delete**. One that still cannot go after 30 days is deleted.
- **Open on GitHub instead** posts it in public from your own GitHub account.

A build without the crash relay (one you build yourself) opens GitHub instead, with the build and the phone filled in for a bug.

## Backup and restore
**Settings > Backup and restore** saves your settings, your saved words and what the keyboard learned from your typing to one file, and brings them back on this phone or a new one. It leaves out which long-press options you pick most, your own Fix & style instructions, the language per app and the Picture to art choices, and your Debug mode, crash report, typing log and Beta versions switches: each phone asks for its own.
- **Save to a file** asks whether to protect the file with a password. With a password, the file is encrypted; without one, anyone who opens the file can read your words. Keep the password safe: without it, nobody can open the file.
- The file stays where you save it: on the phone, a memory card or a cloud folder you choose. Typegrain uploads nothing.
- **Restore from a file** checks the whole file first and asks before it replaces anything. If any part is wrong, nothing changes.
- Never in the file: your clipboard history, your background photo, downloaded models and language packs, the language chosen in each app, Debug mode, its token and logs, crash reports, and anything that identifies the phone.

## Updates
Release builds look for a new version on this project's GitHub Releases page once a day, with no account. A new version shows a notification and a card in **Settings > About**. **Download and install** downloads it, checks its SHA-256 checksum and installs it over the old one; your settings, dictionaries and models stay. **Beta versions** also offers test versions. The Google Play build has no updater: Google Play updates it.

## Defaults worth knowing
- Autocorrect: **Normal**.
- Learn from my typing, Personal suggestions, Emoji suggestions, Emoticons ↔ emoji: **on**.
- Clipboard history: **on**, copies stay **1 hour**.
- Group the tools: **on**. Pinned tools: Fix & style, Translate, Fix errors, Punctuation.
- Language: **Each app's own**.
- Capitalize the start of sentences, Capitalize names, Double space types a period, Hold space and slide to move the cursor, Faster delete while holding, Comma key, Period key: **on**.
- Most picked long-press option first, Incognito: **off**.
- Long-press time: **300 ms** (150 to 800 ms).
- Mode: **System**. Keyboard height: **100%** (70% to 140%). Responsive keys: **on**.
- Offer to report crashes: **on**. Send crash reports automatically, Anonymous typing stats, Also send corrected words: **off**. Debug mode: **off**.
