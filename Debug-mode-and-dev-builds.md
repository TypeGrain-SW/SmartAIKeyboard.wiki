**English** · [[Русский|Debug-mode-and-dev-builds-ru]] · [[עברית|Debug-mode-and-dev-builds-he]]

# Debug mode and dev builds

Debug mode is for testers who help tune the keyboard. It is **off by default**; [[Privacy]] says exactly what it sends. The **Google Play build has no Debug mode**, no Debug page and no self-update: everything on this page is about the APKs from GitHub and the developer's test builds.

## What it does
- Turning it on first asks for consent, and says what it records and where it goes.
- While it is on, it records on the phone the keys (with where on each key it was touched and how long it was held), the words you type, what was corrected and why, what the suggestion strip showed, the app and the kind of field, and the final text of each field. It never records password, e-mail or web address fields, private or Incognito fields, or anything while learning from typing is off.
- The logs go to the developer through the crash relay, once a day when the keyboard closes, on Wi-Fi or another unmetered network, into a folder named after a random **install id**, not after you or your phone. No GitHub token is needed for this. The logs waiting on the phone take at most 10 MB.
- Logs are checked automatically by Typegrain's engine-debugging script. The developer does not read them; an AI agent looks only at the entries around a mistake the script found. They are deleted after 30 days.
- Turning it off stops the full log and deletes its logs not sent yet. **Anonymous typing stats**, if you turned them on in Help & feedback, go on.
- While it is on, new **dev builds** from the crash relay install by themselves when the keyboard closes, with no token, but only over a dev build. An app installed from a release build does not take them: with no GitHub token saved, tapping **Check for update** then shows "Dev builds install only over a dev build" on the status line under it.

## The page
**Settings > Debug** has:
- what Debug mode records, what it never records, where the logs go and how to stop;
- the **Debug mode** switch and the **install id**. **New install id** starts a new folder of logs on the relay;
- **Share logs**, which puts the logs and the crash reports kept on the phone into one zip and opens Android's share sheet;
- **Send logs now**, which sends the logs at once, on any network. What it did shows on a line right under it: sending, how many logs it sent ("Sent 3 logs"), nothing to send, or what failed. The line keeps the last result, with its time;
- **Dev builds:** where they come from, below;
- **GitHub token:** **How to get a token**, a step-by-step guide with pictures, the token field, **Save token**, **Delete token** and **Check for update**, with a status line;
- in debug builds only, **Test crash**, which closes the app with an error to try the crash report;
- **Vibration test:** buttons that each play one way to vibrate at full strength. Tell the developer by number which ones you feel and which feels like a good key press.

With Debug mode on, the **Try typing here** field on the Settings home page has **Done** and **Send logs** under it. **Done** takes the text as a sent message: the keyboard logs its final text and learns from it, as after an app's Send button, and the field empties. **Send logs** sends the logs at once, as on the Debug page.

## The token
- A token is needed only while the crash relay has no dev build: new dev builds then install from the developer's private GitHub repository. Made as the guide shows, it can only read that repository. Logs do not need it.
- The token is stored **encrypted** with a key from the Android Keystore that cannot be copied off the phone ([#104](https://github.com/TypeGrain-SW/SmartAIKeyboard/issues/104)). A token saved by an older build is encrypted the first time it is used.
- Settings never shows the saved token: the field's hint shows only its last characters. Type a new token and tap **Save token** to replace it; **Delete token** removes it and its key.
- After a factory reset or a move to another phone, the saved token cannot be read any more. Settings says so; type the token again.
- The check for test builds on GitHub runs whenever a token is saved, even with Debug mode off: up to every 15 minutes, when the keyboard closes. Debug mode off stops dev builds from the relay; **Delete token** stops those from GitHub.

## Where the builds come from
- **Dev builds** are debug APKs named `dev-<build number>-<commit>`. CI publishes one after every merge to master, to the crash relay and as a release of the developer's private repository, not of this public one; a maintainer can also publish a branch build with `tools/publish_dev.sh`. They are signed with the developer's dev key, not the release key, so a dev build and a release build cannot update each other: to change from one to the other, uninstall the app first, which deletes its settings and dictionaries.
- **Release builds** are signed by CI from tags named `vX.Y.Z`, and appear on this repository's [Releases page](https://github.com/TypeGrain-SW/SmartAIKeyboard/releases). They look for a new release once a day and install it when you tap **Download and install** in **Settings > About**. See [[Settings reference|Settings]].
- **The Google Play build** is made from the same tags. It leaves out Debug mode, the dev updates, the release updater and the two install permissions; Google Play updates it. The opt-in typing logs in Help & feedback stay.
