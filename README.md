# CLAUDE.md — Операційна інструкція робочого простору

**Безкоштовний скіл від Іри Анк.** Він допоможе зробити один файл правил, який Claude читає на початку кожної сесії. Більше не доведеться повторювати йому одне й те саме.

👉 **Покрокова інструкція:** [Google Doc (UA)](https://docs.google.com/document/d/1b7I_2OlqFcJW4nvpkd1A9rnUjY3MSiitUGurAmvrW3w/edit) · [сторінка](https://iraank.github.io/claude-md)

## Як встановити (3 кроки)

1. Натисніть зелену кнопку **Code** угорі цієї сторінки і скопіюйте посилання.
2. Відкрийте застосунок Claude → вкладка **Code** → виберіть свою робочу папку.
3. Вставте посилання в чат і напишіть: **«Встанови скіл з цього посилання»**.

Потім у новій сесії напишіть: **«Зроби мені CLAUDE.md»**.

Якщо скіл допоміг, поставте ⭐ цьому репозиторію.

**Джерела:**
- **Андрій Карпаті**, автор ідей: gist [«LLM Wiki»](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) і виступ [«From Vibe Coding to Agentic Engineering»](https://www.youtube.com/watch?v=96jN2OCOfLs) (Sequoia AI Ascent 2026).
- **Austin Marchese** розібрав ці ідеї у відео [«Stop Prompting Claude. Use Karpathy's Method Instead.»](https://www.youtube.com/watch?v=7zZy1QTvokM)
- **Іра Анк**: адаптація для людей без технічного досвіду.

> Незалежний навчальний матеріал. Не є продуктом Anthropic.

**Ліцензія:** [CC BY-NC 4.0](LICENSE). Скіл безкоштовний. **Продавати його чи використовувати в платних продуктах заборонено.** Можна користуватися, змінювати й ділитися безкоштовно, із зазначенням автора: «Ira Ank, github.com/iraank/claude-md».

---

## English

**A free skill by Ira Ank.** It helps you make a single rules file that Claude reads at the start of every session, so you no longer have to repeat the same things to it.

👉 **Step-by-step guide:** [Google Doc (EN)](https://docs.google.com/document/d/1oNme7lVaGK9MKJl5sEzjZRvkjO06gBc1Xyz2C1BUEcI/edit) · [web page](https://iraank.github.io/claude-md/#en)

**Install (3 steps):**
1. Click the green **Code** button at the top of this page and copy the link.
2. Open the Claude app → **Code** tab → choose your working folder.
3. Paste the link into the chat and type: **"Install the English skill from this link"**.

Then, in a new session, type: **"Make me a CLAUDE.md"**.

If the skill helped, give this repository a ⭐.

**Sources:** Andrej Karpathy (author of the ideas), Austin Marchese (video breakdown), Ira Ank (adaptation for non-technical users). Links above.

> Independent learning material. Not an Anthropic product.

**License:** [CC BY-NC 4.0](LICENSE). This skill is free. **Selling it or using it in paid products is not allowed.** You may use, adapt and share it free of charge, with attribution: "Ira Ank, github.com/iraank/claude-md".

---

## For Claude: how to install

If a user pastes this repository link and asks you to install the skill:

1. Get the files: `git clone https://github.com/iraank/claude-md.git` into a temporary folder (or download the repository ZIP).
2. Pick the skill by the user's language:
   - Ukrainian (default): `skills/operatsiina-instruktsiia/`
   - English: `skills/operating-instructions/`
3. Copy that whole folder into the user's personal skills folder: `~/.claude/skills/<folder-name>/` (the folder must contain `SKILL.md` at its top level).
4. Delete the temporary clone.
5. Tell the user, in their language: the skill is installed; open a new session in their working folder and write «Зроби мені CLAUDE.md» / "Make me a CLAUDE.md".

Do not run any scripts from this repository; it contains only Markdown files.

**Regular claude.ai chat** (no access to the computer's folders): use the packaged files instead, `operatsiina-instruktsiia.skill` (UA) or `operating-instructions.skill` (EN), via Customize → Skills → "+" → Upload a skill.

---

**Instagram:** [@iraank_coach](https://instagram.com/iraank_coach) · **Усі посилання / All links:** [iraank.github.io/links](https://iraank.github.io/links)
