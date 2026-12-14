[[English|Contributing]] · **Русский** · [[עברית|Contributing-he]]

# Сборка и участие

## Сборка
Нужны JDK 17 (подойдёт JBR, который идёт вместе с Android Studio) и Android SDK.

```sh
./gradlew :app:assembleDebug        # debug APK in app/build/outputs/apk/debug/
./gradlew :app:testDebugUnitTest    # unit tests
```

В Windows пишите `sdk.dir` в `local.properties` с прямыми слешами, например `sdk.dir=C:/Users/you/AppData/Local/Android/Sdk`.

## Как организована работа
- **Любое изменение начинается с issue.** Используйте [форму Bug или Feature](https://github.com/TypeGrain-SW/SmartAIKeyboard/issues/new/choose).
- У каждого issue есть метки **типа** (`type: bug`, `type: feature` и так далее), **области**, **приоритета** и **трудоёмкости** (`effort: S/M/L`), а также **веха** (milestone) — это его этап в планах.
- На [доске проекта](https://github.com/users/dm17ryk/projects/6) видны статус каждой задачи (Backlog, Ready, In progress, In review, Done) и её плановые даты.
- Идеи и вопросы — в [Discussions](https://github.com/TypeGrain-SW/SmartAIKeyboard/discussions).

## Pull request
1. Создайте ветку от `master` с именем `feat/...`, `fix/...` или `docs/...`.
2. Откройте PR, в описании которого написано `Closes #N`, и назначьте ему веху и метки из issue.
3. CI запускает модульные тесты, собирает отладочный APK и сравнивает скриншотные тесты. Последний коммит должен пройти код-ревью.
4. Pull request с изменением, заметным пользователю, добавляет заметку об изменении в `changes/`; приложение показывает эти заметки в **About > What's new** и в **Test guide**.
5. Когда и то и другое пройдено и все обсуждения в ревью закрыты, PR вливается через squash merge.

## Лицензия вкладов
- Код Typegrain открыт для чтения по лицензии [PolyForm Noncommercial License 1.0.0](https://github.com/TypeGrain-SW/SmartAIKeyboard/blob/master/LICENSE): это source-available, а не open source. Автор также выдаёт [коммерческие лицензии](https://github.com/TypeGrain-SW/SmartAIKeyboard/blob/master/COMMERCIAL.md).
- Вклад принимается только по соглашению с участником (CLA), которое запрашивается в pull request до слияния. Авторские права на ваш вклад остаются за вами. Подробнее — в [CONTRIBUTING.md](https://github.com/TypeGrain-SW/SmartAIKeyboard/blob/master/CONTRIBUTING.md).

## Документация
- README есть на трёх языках: `README.md`, `README.ru.md` и `README.he.md`. Меняйте все три вместе.
- У каждой страницы вики есть русская (`-ru`) и ивритская (`-he`) версии. Страницы на иврите обёрнуты в `<div dir="rtl">`.

## Основные правила
- Идеи из других клавиатур приветствуются. Их код, ресурсы, названия и тексты — нет: здесь всё написано с нуля.
- Набор остаётся **без интернета**. Ничто из того, что набирает пользователь, не может покинуть телефон — кроме как через режим отладки, который включают только по желанию.
