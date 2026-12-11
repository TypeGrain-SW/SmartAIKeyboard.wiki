**English** · [[Русский|Translate-and-style-ru]] · [[עברית|Translate-and-style-he]]

# Translate and style

Two tools work on the text you wrote: **Translate** and **Fix & style**. Both run on the phone. They work on the selected text, or on the whole field when nothing is selected. Both are hidden in password and private fields.

## Translate
Tap **Translate** on the toolbar. The panel opens where the keys are.

- **From** and **To** pick the languages. Your recent pairs come first, then the keyboard's languages, then all the others. Type in **Search** to find a language by its own name, its English name or its code.
- **Detect** in From finds the text's language for you.
- The **swap** button between them swaps From and To.
- The **engine** button switches between **Fast** (Google's language packs) and **AI** (the on-device AI model). Fast is the default.
- **Type** opens a line above the keys: type a new text there and tap **Translate**, without touching the field.
- **Copy** copies the translation. **Use** puts it in place of exactly the text it came from. If that text has changed meanwhile, nothing is replaced and the panel says so.
- **Stop** stops a translation that is running. **ABC** goes back to the keys.
- The panel keeps the last pair you used.

### Fast: Google's language packs
- Translation with Google ML Kit runs on the phone once the language pack is there.
- Each language needs a pack of about 30 MB from Google. English is built in. Nothing is downloaded until you tap **Download**, in the panel or in **Settings > On-device AI > Translation language packs**.
- **Wi-Fi only** is on by default: the download waits for Wi-Fi.
- The Settings list shows every language, with **Download** or **Delete**.
- ML Kit starts only when you first open the Translate panel, or tap Download in Settings. See [[Privacy]] for what it sends to Google once it runs.

### AI: the on-device model
- Languages that Google's packs do not cover (Yiddish, Armenian, Latin and more) use the on-device AI model. So does any pair when you pick **AI**.
- You need to download the model first. See "The on-device AI model" at the end of this page.

### Just for fun
The **To** list also has:
- **Fan languages** on the AI model, marked "for fun: may be inexact": Klingon, Elvish (Quenya and Sindarin), Dothraki, High Valyrian, Na'vi and Toki Pona.
- **Exact encoders** that need no model and work offline: Runes (Elder Futhark), Morse code, Braille, Leet (1337), Upside-down text, ASCII codes, Binary, Hex and Base64.
- **ASCII-art banners** that draw your text in big letters: Standard, Small, Big, Slant, Block and Shadow.

These can only be a To choice.

## Fix & style
Tap **Fix & style** on the toolbar. It needs the on-device AI model.

- The first drop-down picks the **answer language**: **Same language** (the default), the keyboard's languages, or many others.
- The second drop-down picks the **style**:
  - **Basic:** Fix errors (the default), Punctuation, Plain language.
  - **Tone:** Formal, Casual, Modern, Classic, Literary, Slang, Gen Z.
  - **For fun:** Yoda, Pirate, Shakespearean.
  - **Slangs:** Феня, Одесский говор and Олбанский (Russian); Cockney, Thieves' cant, Polari, Scots, Aussie slang and 1920s jazz (English); סלנג צבאי and בטעם יידיש (Hebrew). A slang answers in its own language.
- The main button says what will happen: **Fix**, **Rewrite**, or **Translate** when the answer language differs.
- **Insert** puts the answer in place of your text. **Add** puts it after your text. **Undo** takes the last insert back.
- The status line says "Runs on this phone. Nothing leaves it."

## The on-device AI model
Fix & style, the AI engine of Translate, and Draw me (for words it does not know) use a language model that runs on the phone.
- Download it once in **Settings > On-device AI** with **Download**. It is large (about 5 GB): use Wi-Fi. **Delete** removes it.
- It needs Android 14 or newer and a 64-bit ARM processor. The page says whether this phone can run it, and on what: NPU, GPU or CPU.
- **Try it** on the same page runs a style or a translation on a sample text, exactly as the keyboard does.
- When the phone gets hot, the keyboard backs off and says "The phone is hot. Try again in a minute."
