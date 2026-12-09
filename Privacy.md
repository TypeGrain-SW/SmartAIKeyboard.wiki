# Privacy

**In short:** typing, correction and learning all happen on the phone. The keyboard has no account, no analytics and no ads, and it does not send what you type anywhere.

## What is stored on the phone
- The words you add or restore, per language.
- A small model of your typing: the words you use, which word follows which, and where on the keys you tap.
- Your settings.

All of it lives in the app's private storage. **Dictionary & learning > Forget everything learned** erases the learned data. Uninstalling the app removes everything.

Learned words, the debug logs and the debug token are left out of Android's own device backup (to your Google account) and of moving to a new phone ([#71](https://github.com/dm17ryk/SmartAIKeyboard/issues/71)). Recent emoji and skin tones are still backed up. A backup made by an older build may hold learned words until the next backup replaces it.

## What is never learned
- Anything typed in **password** fields.
- Anything typed in fields that ask for **private / incognito** input.
- Anything at all while **Learn from my typing** is off.

## The one exception: Debug mode
Debug mode is **off by default** and meant for the developer and testers. If you turn it on and enter your own GitHub token, the keyboard records keys (with where on each key it was touched and how long it was held), corrections and the final text, and uploads them to the developer's **private** repository so that typing problems can be fixed. It never records password fields. When you turn it off, no more logs are sent. The check for dev builds still runs while a token is saved; delete the token to stop all network use. See [[Debug mode and dev builds|Debug-mode-and-dev-builds]].
