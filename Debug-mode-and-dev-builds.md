# Debug mode and dev builds

Debug mode is for testers who help tune the keyboard. It is **off by default**; [[Privacy]] says exactly what it sends.

## What it does
- Records keys (with where on each key it was touched and how long it was held), corrections and the final text of each field. It never records password fields.
- **Send logs** uploads the records to the developer's private repository, using the GitHub token you enter.
- **Check for update** looks for a newer **dev build** in that repository and offers to install it. The keyboard also checks on its own while a token is saved, even with Debug mode off.
- Uploads need a token with access to that private repository, so they work only for invited testers.

## The token
- The token is stored **encrypted** with a key from the Android Keystore that cannot be copied off the phone ([#104](https://github.com/dm17ryk/SmartAIKeyboard/issues/104)). A token saved by an older build is encrypted the first time it is used.
- Settings never shows the saved token: the field's hint shows only its last 4 characters. Type a new token and tap **Save token** to replace it; **Delete token** removes it and its key, which stops all network use.
- After a factory reset or a move to another phone, the saved token cannot be read any more. Settings says so; type the token again.
- Encryption protects the token on the phone, not what it can do: whoever holds it can read the repository it writes to. That is why each tester gets a repository of their own.

## Where the builds come from
- **Dev builds** are debug APKs named `dev-<build number>`. They are published as releases of the private repository that Debug mode uses, not of this public one. CI publishes one after every merge to master ([#62](https://github.com/dm17ryk/SmartAIKeyboard/issues/62)); a maintainer can also publish a branch build with `tools/publish_dev.sh`. Both are signed with the same debug key, so a phone moves between them as plain updates.
- **Release builds** are signed by CI from tags named `vX.Y.Z`, and appear on this repository's [Releases page](https://github.com/dm17ryk/SmartAIKeyboard/releases).
