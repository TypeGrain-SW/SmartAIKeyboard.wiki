**English** · [[Русский|Typing-and-autocorrect-ru]] · [[עברית|Typing-and-autocorrect-he]]

# Typing and autocorrect

All correction runs **on the phone**. It uses a dictionary for each language, a model of which word follows which, the layout of the keys, and the words you type yourself. English, Russian and Hebrew have dictionaries today; more languages are coming.

## What happens when you type
- Letters build the current word. The strip above the keys shows three suggestions:
  - the **middle** one is what space will type, highlighted when it is a correction;
  - the **left** one shows what you typed, in «quotes», when a correction is waiting;
  - the **right** one can finish a whole phrase, for example "good m" offers "morning".
  - An emoji for the word can sit at the right end. See [[Clipboard and emoji|Clipboard-and-emoji]].
- **Space or punctuation** finishes the word. If autocorrect is on and the word looks like a typo, it is replaced.
- **Delete right after a correction** puts back exactly what you typed. The keyboard then does not make that correction again in the same field, though the strip can still offer it. Picking your own word back from the strip works the same way.
- **Tap into a word you already typed** (at its start, middle or end) and the strip shows suggestions for that word. Tapping one replaces the whole word, keeps its capital letter and puts the cursor after it; one **Undo** takes it back.
- A word you edit after a correction is checked again.
- **A space typed inside a word by mistake** ("пр ивет") is joined back.
- **A missed space** is put back ("незнал" becomes "не знал", "upthere" becomes "up there"), even when one of the two words also has a typo. A word made of a prefix and a known word that never go together stays as typed; the split is only offered above the keys.
- **Hyphens come back:** "ктото" or "кто то" becomes "кто-то" when the dictionary knows the hyphenated word.
- **Known abbreviations** get their usual form: usa becomes USA, сша becomes США, צהל becomes צה״ל. When the letters are also an ordinary word (us and US), it is only suggested, never put in by itself.
- **Abbreviations with periods** keep their letters: `a.m.`, `e.g.`, `i.e.`, `т.е.`, `т.к.` stay as typed, also after a short word.
- **Names get their capital letter** when you press space: `paris` becomes `Paris`, `youtube` becomes `YouTube`. In English, days, months, languages and nationalities get it too, and so does `i`; in Russian they stay in lower case. A word that is also an ordinary word, such as `turkey`, is only offered above the keys. Press Delete right after to keep a word in lower case. Turn this off with **Capitalize names** in **Settings > Typing**.
- **Words you typed right are kept:** a correct word is not changed just because another word is more common. Words in capitals (acronyms) are never changed.
- **Drawn-out words** such as "nooo" or "дааа" stay as typed and are never learned as new words.
- **A space before . , ! ?** is removed when you type the mark.
- The words around a typo are used as context, so the same typo can become different words in different sentences.
- A word typed across a language switch is put in one alphabet, the one most of its letters use.
- A word finished while the dictionary is still loading is checked once it has loaded.
- A tap in the gap between two keys presses the nearest key.
- **E-mail addresses and links** are never corrected, in any field: a word right before `@`, or glued to a link, stays as typed.
- In **password, e-mail, web address and similar fields**, nothing is corrected: you get exactly the keys you pressed.
- In **private fields** (passwords, and fields that ask the keyboard not to learn, such as a browser's private tab), nothing is learned or remembered.

## Autocorrect levels
Set the level in **Settings > Autocorrect & suggestions**.

| Level | What it does |
|---|---|
| Off | Nothing is replaced. Suggestions still show above the keys. |
| Gentle | Fixes only clear typos, such as a letter next to the one you meant. |
| Normal | Fixes common typos and missing or swapped letters. This is the default. |
| Strong | Also fixes words that are far off, using the words around them. Expect more replacements. |

On the same page:
- **Personal suggestions:** use what was learned from your typing, such as the words and phrases you use most and the typos you usually make. Off: only the dictionary and your saved words count.
- **Emoji suggestions:** show an emoji for the word you type.
- **Emoticons ↔ emoji:** a typed emoticon such as `:)` offers its emoji, and an emoji you put in offers its text form. See [[Clipboard and emoji|Clipboard-and-emoji]].

## Learning
With **Learn from my typing** on (in **Settings > Dictionary & learning**), the keyboard learns:
- the words you use. A new word joins your learned words only once it comes up again in another message: one edit, undo or pick is not enough. Strings that are not words (a letter three times in a row, letters of two alphabets, digits or punctuation) are never learned on their own;
- the words you bring back over a correction. If you keep your word over the same correction in three different fields, it is added to your words and is no longer corrected;
- the final text you leave in a field, including what you changed after a correction;
- the typos you usually make;
- where on each key your finger lands, so near-misses are read better.

It stays on this phone and is never learned in password or private fields, or while **Incognito** is on.

## Learned words
**Settings > Dictionary & learning > Learned words** lists every learned word, per language, with where it came from.
- Search the list, and sort it by **Newest** or **Most used**.
- **Add word** adds a word of your own.
- Tap a word for **Keep**, **Edit** or **Delete**. A kept word is never taken out by a clean-up.
- **Removed** lists the words you deleted or changed, and the words a clean-up took out. They are not learned again on their own. Tap **Restore** to bring one back.

**Forget everything learned**, at the bottom of **Dictionary & learning**, deletes your saved words and everything learned from your typing, in every language, also which long-press options you pick most. It cannot be undone. See [[Privacy]].

To keep your words when you change phones, save them to a file with **Settings > Backup and restore**. See [[Settings reference|Settings]].

## Incognito
Turn on **Incognito** with the Incognito tool (its button lights up while it is on) or in **Settings > Typing > Privacy**. While it is on, nothing you type is learned or remembered in any field, new copies stay out of the clipboard history, and recent emoji and the language per app are not saved. A field where Incognito was on is never logged, even after you turn it off.

## Typing helpers
Set these in **Settings > Typing**.
- **Capitalize the start of sentences**.
- **Capitalize names** (on by default): names typed in lower case get their capital letter.
- **Double space types a period:** two quick spaces after a word type ". ".
- **Hold space and slide to move the cursor:** sideways by characters, up or down by lines.
- **Faster delete while holding** (on by default): a held Delete goes from letters to whole words to sentences. See [[Keys and long press|Keys-and-long-press]].
- **Enlarged letter while pressing:** a bubble above the key you press.
- **Most picked long-press option first** (off by default): see [[Keys and long press|Keys-and-long-press]].
- **Beside the space bar:** **Comma key** and **Period key**. Turn one off and the space bar grows into its place.
- **Language:** which language the keyboard opens in.
  - **Each app's own** (the default): the language you last used in that app. A new app gets the language you used last.
  - **Last used:** the language you used last, in any app.
  - **Always one:** always the language you pick.
  - Private fields, such as passwords, are never remembered.
- **Privacy:** the **Incognito** switch, the same as the Incognito tool.
