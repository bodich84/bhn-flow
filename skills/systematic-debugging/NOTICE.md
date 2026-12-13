# NOTICE: systematic-debugging

Скіл `systematic-debugging` взято з проєкту Superpowers (obra/superpowers) і мінімально адаптовано під правила bhn-flow.

## Джерело

- Репозиторій: https://github.com/obra/superpowers
- Тека: `skills/systematic-debugging/` (гілка `main`)
- Коміт: `522986dabe61efd8bee711a6ffe30df679cf6195` (Release v7.1.0), 2026-12-11
- Дата завантаження: 2026-12-14
- Файли оригіналу: `SKILL.md`, `root-cause-tracing.md`, `defense-in-depth.md`, `condition-based-waiting.md`, `condition-based-waiting-example.ts`, `find-polluter.sh`

## Ліцензія

MIT License

Copyright (c) 2025 Jesse Vincent

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## Внесені зміни

Перевірка на суперечності з нашими правилами: інструкцій `git commit` / `git push` / `git add -A`, мережевих викликів і запису поза проєктом в оригіналі немає (git згадано лише як читання: `git diff`, останні коміти). Решта змін:

1. `SKILL.md`, шапка: лишено `name` і `description`; `description` переписано (до 300 знаків) - коли застосовувати: баг, збій тесту чи збірки, неочікувана поведінка.
2. `SKILL.md`: додано абзац «Local rules (bhn-flow)» - правила проєкту й користувача мають пріоритет; без коміту, пушу й мержу без прямого прохання; тести за `CLAUDE.md` проєкту; без виводу секретів; тимчасові файли - у scratchpad сесії.
3. `SKILL.md`, Phase 1 п. 4: діагностичні вставки тимчасові (прибрати до завершення, мінімальний диф) і не друкують значень секретів, лише SET/UNSET.
4. `SKILL.md`, Phase 1 п. 4: приклад (macOS `security` / `codesign`) позначено як ілюстративний, щоб його команди не запускали буквально.
5. `SKILL.md`, Phase 4 п. 1: прибрано посилання на скіл `superpowers:test-driven-development` (в нашому плагіні його нема) - замість нього «писати тест так, як наявні тести проєкту; він має падати на старому коді».
6. `SKILL.md`, Phase 4 п. 1: разовий тест-скрипт кладеться у scratchpad сесії, а не в корінь проєкту.
7. `SKILL.md`, Phase 4 п. 3: прибрано посилання на скіл `superpowers:verification-before-completion` - замість нього «запустити перевірки й назвати, що саме запускали й що вийшло».
8. `SKILL.md`, Phase 4 п. 5: «обговорити з human partner» замінено на одне питання користувачу з варіантами (у Claude Code - `AskUserQuestion`).
9. `SKILL.md`, заголовок «your human partner's Signals…» → «The User's Signals…» (у нас співрозмовник - користувач).
10. `SKILL.md`, Supporting Techniques: шари `defense-in-depth` понад виправлення першопричини - це додатковий обсяг; їх пропонують користувачу, а не додають самі (правило мінімального диффу).
11. `root-cause-tracing.md`: перед запуском `find-polluter.sh` - спитати користувача (скрипт проганяє тести по одному) і звірити команду тестів; у «Include context» - лише несекретні змінні середовища.
12. `find-polluter.sh`: додано коментар на початку - запускати лише після згоди користувача, `npm test` замінити на команду тестів проєкту. Логіку скрипта не змінено.
13. `condition-based-waiting-example.ts`: додано `// @ts-nocheck` з поясненням - приклад з іншого проєкту (імпорти `~/threads/...` тут не існують), а `tsconfig.json` проєкту зазвичай включає `**/*.ts`, тож без цього `tsc --noEmit` падав би. Решту файлу не змінено.
