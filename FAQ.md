**English** · [[Русский|FAQ-ru]] · [[עברית|FAQ-he]]

# FAQ

**Does it need the internet?**
No. Typing, correction and learning all work offline. Only a few things go online, each only when you start it or turn it on: language pack and AI model downloads, font downloads, feedback and crash reports you send, the opt-in typing logs, and the links to GitHub. Two things go online by themselves: release builds from GitHub look for an update once a day, and Google ML Kit, once Translate has started it, may contact Google. See [[Privacy]].

**Android warns that the keyboard "may collect all the text you type". Does it?**
Android shows that warning for every keyboard. Typegrain keeps what it learns on the phone and does not send what you type anywhere, unless you send feedback, or turn on Debug mode or **Also send corrected words** (both off by default). See [[Privacy]].

**Which languages can I type in?**
Typegrain is meant for every language. Today the keys and dictionaries are ready for English, Russian and Hebrew, and more are coming. Translation already covers many more languages. Ask for your language with **Settings > Help & feedback > Request a feature**.

**How do I change the language?**
Swipe left or right on the space bar, or tap **Next language** in the tools. The keyboard remembers the last language you used in each app.

**A word I need keeps getting "corrected".**
Press **Delete** right after the correction. Your word comes back, and that correction is not made again in the same field. Keep it in three different fields and the keyboard adds it to your words. You can also add it in **Settings > Dictionary & learning > Learned words > Add word**, or choose a gentler level in **Autocorrect & suggestions**.

**It corrects too much, or too little.**
Change the level in **Settings > Autocorrect & suggestions**: Off, Gentle, Normal or Strong.

**Why did a word get a capital letter?**
Names typed in lower case get their capital letter, such as `paris` to `Paris`. Press **Delete** right after to keep it in lower case, or turn off **Capitalize names** in **Settings > Typing**.

**How do I move the cursor?**
Hold the space bar, then slide: sideways by characters, up or down by lines. Or use the **Edit text** tool for arrows and selection.

**How do I delete a lot at once?**
Slide left on Delete to select whole words, or up to select whole sentences; they are deleted when you let go. Holding Delete also speeds up, from letters to words to sentences.

**How do I undo?**
Tap **Undo** at the right end of the toolbar, and **Redo** to put it back.

**Where are the tools? I only see a grid.**
Tap the grid button above the keys. Touch and hold a tool to pin it to the bar. To always see your pinned tools, turn off **Group the tools** in **Settings > Typing**.

**Fix & style says to download the model first.**
Fix & style, Fix errors and Punctuation run on the on-device AI model. Download it in **Settings > On-device AI > Change model** (about 5 GB, use Wi-Fi). The phone needs Android 14 or newer and a 64-bit ARM processor.

**Translate asks to download a language pack.**
Google's translation needs a pack of about 30 MB for each language. It is downloaded once, then translation works offline. By default it waits for Wi-Fi.

**Where did my copied text go?**
Unpinned copies in the clipboard history go after the time chosen in **Settings > Typing > Clipboard** (1 hour by default). Pin a card to keep it. The copy on the toolbar goes away once you paste it.

**How do I erase what it learned?**
Go to **Settings > Dictionary & learning > Forget everything learned**, or delete single words in **Learned words**. To type without anything being learned, turn on **Incognito**.

**How do I keep my words on a new phone?**
Use **Settings > Backup and restore > Save to a file**, then **Restore from a file** on the new phone.

**The keyboard is too big, or too small.**
Drag the dots at the left of the toolbar up or down. Or change **Keyboard height**, **Key width** and **Letter size** in **Settings > Keys & look**; **Large keys** there gives taller keys with bigger letters in one tap. One-handed mode makes it narrower.

**How do I update the app?**
A release build checks this project's Releases page once a day and offers the new version in **Settings > About**. The Google Play build is updated by Google Play.

**Where is Debug mode?**
In the APKs from GitHub and the developer's test builds, in **Settings > Debug**. The Google Play build has no Debug mode. See [[Debug mode and dev builds|Debug-mode-and-dev-builds]].

**I found a bug.**
Open **Settings > Help & feedback > Report a bug**. In release builds it opens a form that goes privately to the developer, with no GitHub account. Or open a [bug report](https://github.com/TypeGrain-SW/SmartAIKeyboard/issues/new/choose) yourself, with the build number from **Settings > About**.
