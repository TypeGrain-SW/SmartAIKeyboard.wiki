<div dir="rtl">

[[English|Contributing]] · [[Русский|Contributing-ru]] · **עברית**

# בנייה ותרומה לפרויקט

## בנייה
צריך JDK 17 (ה-JBR שמגיע עם Android Studio מתאים) ואת Android SDK.

```sh
./gradlew :app:assembleDebug        # debug APK in app/build/outputs/apk/debug/
./gradlew :app:testDebugUnitTest    # unit tests
```

ב-Windows, כתבו את `sdk.dir` בקובץ `local.properties` עם לוכסנים רגילים (/), למשל `sdk.dir=C:/Users/you/AppData/Local/Android/Sdk`.

## איך העבודה מאורגנת
- **כל שינוי מתחיל ב-issue.** השתמשו ב[טופס Bug או Feature](https://github.com/TypeGrain-SW/SmartAIKeyboard/issues/new/choose).
- לכל issue יש תוויות של **סוג** (`type: bug`, `type: feature` וכן הלאה), **תחום**, **עדיפות** ו**מאמץ** (`effort: S/M/L`), וגם **אבן דרך** (milestone), שהיא השלב שלו במפת הדרכים.
- [לוח הפרויקט](https://github.com/users/dm17ryk/projects/6) מציג את הסטטוס של כל פריט (Backlog, Ready, In progress, In review, Done) ואת התאריכים המתוכננים שלו.
- רעיונות ושאלות מקומם ב-[Discussions](https://github.com/TypeGrain-SW/SmartAIKeyboard/discussions).

## Pull requests
1. צרו ענף מ-`master`, בשם `feat/...`, `fix/...` או `docs/...`.
2. פתחו PR שבתיאור שלו כתוב `Closes #N`, ותנו לו את אבן הדרך ואת התוויות של ה-issue.
3. ה-CI מריץ את בדיקות היחידה, בונה APK מסוג debug ומשווה את בדיקות צילומי המסך. סקירת קוד חייבת לעבור על הקומיט האחרון.
4. pull request עם שינוי שהמשתמש רואה מוסיף הערת שינוי בתיקייה `changes/`; האפליקציה מציגה את ההערות ב-**About > What's new** וב-**Test guide**.
5. כששניהם עוברים וכל שרשורי הסקירה נסגרו, ה-PR ממוזג ב-squash.

## רישיון התרומות
- הקוד של Typegrain גלוי לכולם (source-available) תחת [PolyForm Noncommercial License 1.0.0](https://github.com/TypeGrain-SW/SmartAIKeyboard/blob/master/LICENSE), והוא לא קוד פתוח (open source). המחבר מציע גם [רישיונות מסחריים](https://github.com/TypeGrain-SW/SmartAIKeyboard/blob/master/COMMERCIAL.md).
- תרומה מתקבלת רק לפי הסכם רישיון לתורמים (CLA), שמתבקש ב-pull request לפני המיזוג. זכויות היוצרים בתרומה נשארות שלכם. פרטים ב-[CONTRIBUTING.md](https://github.com/TypeGrain-SW/SmartAIKeyboard/blob/master/CONTRIBUTING.md).

## תיעוד
- ה-README קיים בשלוש שפות: `README.md`, `README.ru.md` ו-`README.he.md`. שנו את שלושתם יחד.
- לכל דף בוויקי יש גרסה ברוסית (`-ru`) וגרסה בעברית (`-he`). הדפים בעברית עטופים ב-`<div dir="rtl">`.

## כללי יסוד
- רעיונות ממקלדות אחרות יתקבלו בשמחה. הקוד, הנכסים (assets), השמות והטקסטים שלהן לא: כל מה שיש כאן נכתב מאפס.
- ההקלדה נשארת **בלי אינטרנט**. אסור שמשהו שמשתמש מקליד ייצא מהטלפון, חוץ מאשר דרך מצב ניפוי הבאגים, שמפעילים רק מבחירה.

</div>
