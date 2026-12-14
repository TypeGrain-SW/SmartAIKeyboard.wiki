**English** · [[Русский|Translate-and-style-ru]] · [[עברית|Translate-and-style-he]]

# Translate and style

Two tools work on the text you wrote: **Translate** and **Fix & style**. Both run on the phone. They work on the selected text, or on the whole field when nothing is selected. Both are hidden in password fields.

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
  - **Your own:** type what to do with the text, such as "make it shorter and polite", and tap **Run**. Your last 8 instructions come back as chips to tap; ✕ deletes one. Nothing is kept in Incognito or in fields that ask the keyboard not to learn.
  - **Basic:** Fix errors (the default), Punctuation, Plain language.
  - **Tone:** Formal, Casual, Modern, Classic, Literary, Slang, Gen Z.
  - **For fun:** Yoda, Pirate, Shakespearean.
  - **Slangs:** Феня, Одесский говор, Олбанский, Пушкин, Маяковский, Есенин and Винни-Пух (Russian); Cockney, Thieves' cant, Polari, Scots, Aussie slang, 1920s jazz, Elizabethan English, Hip-hop and Street talk (English); סלנג צבאי and בטעם יידיש (Hebrew). A slang answers in its own language.
  - The poets, Hip-hop and Shakespearean answer as a poem, one line of verse per line. In a field of one line, such as a search box, the lines are joined with " / ".
- The main button says what will happen: **Fix**, **Rewrite**, or **Translate** when the answer language differs.
- **Insert** puts the answer in place of your text. **Add** puts it after your text. **Undo** takes the last insert back.
- The status line says "Runs on this phone. Nothing leaves it."

**Fix errors** and **Punctuation** are also tools of their own, pinned to the toolbar at first: one tap runs them at once, with no panel. See [[Toolbar and tools|Toolbar-and-tools]].

## The on-device AI model
Fix & style, Fix errors, Punctuation, the AI engine of Translate, and Draw me (for words it does not know) use a language model that runs on the phone.
- The default model is Gemma 4 E4B. Download it once in **Settings > On-device AI > Change model**. It is large (about 5 GB): use Wi-Fi.
- It needs Android 14 or newer and a 64-bit ARM processor. **Settings > On-device AI** says whether this phone can run it, names the model the keyboard runs now, with its size and where it last ran (NPU, GPU or CPU), and the panels that use it.
- **Try it** on the same page runs a style or a translation on a sample text with that model, exactly as the keyboard does.
- When the phone gets hot, the keyboard backs off and says "The phone is hot. Try again in a minute."

### Other models
**Change model** opens **Models**, where you pick the model the panel, the tools and AI translation use.
- **Default:** Gemma 4 E4B. **Reset to default** goes back to it.
- **Your models:** models you downloaded or added. **Add your own: a file or a link** takes a `.gguf` model file from the phone, or a download link.
- **For this phone:** three picks that fit this phone, each downloaded with one tap.
- **More models:** a catalogue of public GGUF text models from Hugging Face, with search, sort and **Filters**. A model's page lists its files, its license and a link to Hugging Face.
- **Downloads** (at the top of Models) shows the models downloading, with pause, resume, cancel and retry, and the ones on this phone. Downloads wait for Wi-Fi unless you turn on **Use mobile data**.
- Every model file is checked before it is listed: that it is a model, that the keyboard can write its chat format, and that the phone has room for it. A model that does not load goes back to Gemma with a message.
