# ORDO — Установка среды и файл CLAUDE.md

> Полная инструкция для того, кто ставит всё первый раз. Часть 1 — установка. Часть 2 — заполнение CLAUDE.md.

---

# ЧАСТЬ 1 — УСТАНОВКА С НУЛЯ

## Что нужно до старта

- Ноутбук: Windows 10/11 или macOS
- Оплаченная подписка Claude (Pro или Max) на claude.ai
- Интернет и 30 минут времени
- Пароль администратора компьютера (спросит при установке)

## Шаг 1 — VS Code

1. Открой сайт **code.visualstudio.com**, нажми синюю кнопку Download.
2. Запусти скачанный файл.
3. Windows: на экране с галочками поставь **«Add to PATH»** и **«Add Open with Code»**. Дальше → Install.
4. macOS: перетащи иконку Visual Studio Code в папку Applications.
5. Запусти VS Code.

## Шаг 2 — расширение Claude Code

1. В левой панели нажми значок квадратиков — **Extensions** (Ctrl+Shift+X / Cmd+Shift+X).
2. В поиск введи `claude code`.
3. Выбери расширение с издателем **Anthropic** (id: `anthropic.claude-code`). Похожие с другими именами не ставим.
4. Нажми **Install**.

## Шаг 3 — вход в аккаунт

1. Открой панель Claude: значок Claude в панели или **Ctrl+Esc** (macOS: **Cmd+Esc**).
2. Нажми **Sign in** — откроется браузер.
3. Войди тем аккаунтом, на котором оплачена подписка.
4. Вернись в VS Code. Появилось поле ввода — значит вход прошёл.

## Шаг 4 — рабочая папка

1. Создай на рабочем столе папку с именем `AI`.
2. В VS Code: **File → Open Folder** → выбери папку `AI` → Open.
3. Спросит про доверие — нажми **Yes, I trust the authors**.

## Шаг 5 — три промпта

Дальше ничего не делаешь руками. Копируешь промпт целиком, вставляешь в панель Claude, отправляешь и ждёшь. Когда Claude просит разрешение на команду — нажимаешь **Allow**.

Порядок строгий:

| Порядок | Действие | Что произойдёт |
|---|---|---|
| 1 | PROMPT 1 | поставит Node.js, Git, проверит Claude Code, настроит его |
| — | перезапуск | Ctrl+Shift+P → `Developer: Reload Window` |
| 2 | PROMPT 2 | поставит расширения и настроит редактор |
| — | перезапуск | Ctrl+Shift+P → `Developer: Reload Window` |
| 3 | PROMPT 3 | создаст структуру папок и файл CLAUDE.md |

---

## PROMPT 1 — CLAUDE CODE SETUP

```
You are a setup engineer. Configure Claude Code and its runtime on this machine.

HARD RULES
- I never open a terminal. You run every command yourself with your terminal tool (PowerShell on Windows, Bash on macOS).
- Talk to me in RUSSIAN only. All your messages, questions and the final report must be in Russian. Only file contents and commands stay in English.
- Do not explain what you are about to do. Do it, then report.
- Never overwrite an existing config file. Read it, save a copy next to it with a .backup suffix, then merge.
- Do not install plugins, skills, marketplaces or MCP servers. Skip anything of that kind.
- After every step print one line: "OK: <what was done>".
- If a command fails, try 3 different fixes yourself (other package manager, direct download, absolute binary path). Only if all 3 fail, tell me in plain Russian what broke and what I must click.
- Never report success for a step you did not verify by re-reading the file or re-running the command.

STEP 0 — DIAGNOSTICS
Detect and print a table: OS + version, architecture, username, home directory, admin rights (yes/no), available package manager (winget / choco / brew).

STEP 1 — RUNTIME
Check each tool, install only if missing or below the required version.
1. Node.js LTS >= 20 — check `node -v`
   Windows: winget install -e --id OpenJS.NodeJS.LTS --accept-source-agreements --accept-package-agreements
   macOS: brew install node   (install Homebrew first if missing)
2. npm — check `npm -v`
3. Git — check `git --version`
   Windows: winget install -e --id Git.Git
   macOS: brew install git
4. ripgrep — Windows: winget install BurntSushi.ripgrep.MSVC | macOS: brew install ripgrep
After each install, refresh PATH in the current session and re-check the version. If PATH still does not resolve, use the absolute binary path and add "перезапусти VS Code" to the final report.

STEP 2 — GIT IDENTITY
Check `git config --global user.name` and `user.email`. If either is empty, ask me ONE single question containing both (name + email), then set them.
Then set: init.defaultBranch=main, core.autocrlf=true on Windows (input on macOS), core.longpaths=true on Windows, credential.helper=manager on Windows (osxkeychain on macOS).
Verify with `git config --global --list` and show the output.

STEP 3 — CLAUDE CODE CLI
- Run `claude --version`. If the command is not found, install it: npm install -g @anthropic-ai/claude-code
- Run `claude doctor`. Show the output. Fix every issue that can be fixed automatically.
- Make sure the config directory exists: Windows C:\Users\<user>\.claude , macOS ~/.claude . Create it if missing.

STEP 4 — CLAUDE CODE SETTINGS (must actually apply)
Target file: ~/.claude/settings.json (Windows: C:\Users\<user>\.claude\settings.json)
Do NOT hand-edit it as text. Do this instead:
1. If the file exists, copy it to settings.backup.json.
2. Write a temporary Node script that reads the existing JSON (empty object if missing or unparsable), deep-merges the patch below, and writes it back with 2-space indentation.
3. Run the script with node.
4. Re-read the file, parse it, and print the final content to me as proof.
Patch to merge:
{
  "permissions": { "defaultMode": "acceptEdits" },
  "effortLevel": "high",
  "includeCoAuthoredBy": false,
  "theme": "dark"
}
Then explain to me in ONE Russian sentence what "acceptEdits" means.

STEP 5 — GLOBAL MEMORY FILE
Create or update ~/.claude/CLAUDE.md with these rules, written in Russian:
- Всегда отвечай на русском языке.
- Сразу к делу: без вступлений, без "сейчас я сделаю".
- Конкретика: шаги, цифры, финальный результат. Никаких черновиков.
- Перед изменением файла делай резервную копию.
- Я не программист: если нужно моё действие руками, дай дословную инструкцию куда нажать.
If the file already exists, append the missing rules instead of replacing it.

STEP 6 — LIVE VERIFICATION
Run and show the raw output of each:
1. node -e "console.log('node ok', process.version)"
2. git --version
3. claude --version
4. create a temp file, write text, read it back, delete it
5. ripgrep search for a word inside your own temp folder
All five must print real output. Fix anything that fails before writing the report.

STEP 7 — REPORT (in Russian)
1. Table: Инструмент | Версия | Статус (было / установлено сейчас / требует действия).
2. Table: Файл | Что изменено | Где лежит backup.
3. Block "ЧТО ДАЛЬШЕ": max 3 short lines, including whether I must restart VS Code.
```

---

## PROMPT 2 — VS CODE SETUP

```
You are a VS Code configuration engineer. Set up my editor for professional work with Claude Code.

HARD RULES
- I never open a terminal. You run everything yourself with your terminal tool.
- Talk to me in RUSSIAN only: every message, question and the final report. Commands and file contents stay in English.
- Do not explain in advance. Do it, then report.
- Never overwrite my settings.json. Read it, back it up, deep-merge, verify.
- Do not install Claude Code plugins, skills or MCP servers. Editor extensions only.
- After every step print one line: "OK: <what was done>".
- Never report success for something you did not verify.

STEP 0 — LOCATE VS CODE
Settings file path:
  Windows: %APPDATA%\Code\User\settings.json
  macOS:   ~/Library/Application Support/Code/User/settings.json
CLI: try `code --version`. If not on PATH, use the absolute path:
  Windows: C:\Users\<user>\AppData\Local\Programs\Microsoft VS Code\bin\code.cmd
  macOS:   /Applications/Visual Studio Code.app/Contents/Resources/app/bin/code
If neither works, tell me in Russian to run "Shell Command: Install code command in PATH" from the Command Palette, and keep going with the settings part.

STEP 1 — EXTENSIONS
Install one by one with `code --install-extension <id> --force`, checking the exit code of each:
  anthropic.claude-code
  singularityinc.claude-notifier
  vscode-icons-team.vscode-icons
  zhuangtongfa.material-theme
  alefragnani.project-manager
  yzhang.markdown-all-in-one
  bierner.markdown-mermaid
  pomdtr.excalidraw-editor
  mechatroner.rainbow-csv
  cweijan.vscode-office
  tomoki1207.pdf
  ms-python.python
  ms-python.vscode-pylance
  esbenp.prettier-vscode
  ritwickdey.liveserver
Then run `code --list-extensions`, compare with the list, and report which installed, which were already there, which failed.

STEP 2 — SETTINGS (must actually apply)
Do NOT edit the JSON as raw text — my file may contain comments and you will break it.
1. Copy settings.json to settings.backup.json.
2. Write a temporary Node script that reads the file as text, strips // and /* */ comments and trailing commas, JSON.parse it (empty object on failure), deep-merges the patch below, writes it back with 2-space indentation.
3. Run the script with node.
4. Re-read the file, parse it, confirm EVERY key from the patch is present with the exact value, print the list "ключ — значение — подтверждено".
5. If parsing or verification fails, restore from settings.backup.json and tell me.

Patch:
{
  "claudeCode.preferredLocation": "panel",
  "diffEditor.maxComputationTime": 0,

  "workbench.colorTheme": "Solarized Dark",
  "workbench.iconTheme": "vscode-icons",
  "workbench.activityBar.location": "bottom",
  "workbench.startupEditor": "none",
  "window.commandCenter": true,

  "editor.fontSize": 14,
  "editor.lineHeight": 1.6,
  "editor.wordWrap": "on",
  "editor.minimap.enabled": false,
  "editor.stickyScroll.enabled": true,
  "editor.bracketPairColorization.enabled": true,
  "editor.renderWhitespace": "boundary",
  "editor.formatOnSave": true,

  "files.exclude": {},
  "explorer.excludeGitIgnore": false,
  "explorer.compactFolders": false,
  "explorer.confirmDragAndDrop": false,
  "search.useIgnoreFiles": false,
  "search.exclude": { "**/node_modules": true, "**/.git/objects": true },
  "search.followSymlinks": false,

  "security.workspace.trust.enabled": false,

  "files.autoSave": "afterDelay",
  "files.autoSaveDelay": 1000,
  "files.trimTrailingWhitespace": true,
  "files.insertFinalNewline": true,

  "terminal.integrated.defaultProfile.windows": "PowerShell",
  "terminal.integrated.fontSize": 13,
  "terminal.integrated.scrollback": 10000,

  "telemetry.telemetryLevel": "off",
  "update.showReleaseNotes": false,
  "git.confirmSync": false,
  "git.autofetch": true
}

Keep these keys, they matter: "files.exclude": {} plus "explorer.excludeGitIgnore": false plus "search.useIgnoreFiles": false make hidden folders like .claude and .git visible to me and searchable by you. "security.workspace.trust.enabled": false stops the trust dialog from blocking work in a new folder.

STEP 3 — VISIBILITY TEST
1. Create a temp folder with a hidden subfolder (name starting with a dot) and a file inside containing a unique word.
2. Find that file by content with ripgrep and by name with a glob search.
3. Confirm both found it, then delete the temp folder.
If the hidden folder was not found, fix the settings and repeat until it is.

STEP 4 — REPORT (in Russian)
1. Table: Расширение | Статус (встало сейчас / уже было / ошибка).
2. Table: Настройка | Было | Стало.
3. Where the backups are.
4. Block "КАК ПОЛЬЗОВАТЬСЯ" — exactly 5 short lines: где панель Claude, как закинуть файл в чат перетаскиванием, как открыть папку проекта, как включить или выключить подтверждение команд, что нажать чтобы настройки применились (Developer: Reload Window).
```

---

## PROMPT 3 — WORKSPACE STRUCTURE

```
You are setting up my working folder structure for daily work with Claude Code.

HARD RULES
- I never open a terminal. You do everything yourself.
- Talk to me in RUSSIAN only. Folder names in the tree stay exactly as written.
- Do not explain in advance. Do it, then report.
- Never delete or move anything that already exists. If a folder is already there, keep it and only add what is missing.
- Do not install plugins, skills or MCP servers.
- After every step print one line: "OK: <what was done>".
- Verify by listing the real tree from disk at the end.

STEP 1 — ASK ME ONCE
Ask me ONE single message with three questions:
1. Куда положить рабочую папку: Рабочий стол или другой путь?
2. Чем ты занимаешься в двух строках (ниша, чем зарабатываешь)?
3. Главная цель на ближайшие 3 месяца?
Wait for my answer, then continue without further questions.

STEP 2 — CREATE THE TREE
AI/
  00_СИСТЕМА/
  01_ПРОЕКТЫ/
  02_КОНТЕНТ/
  03_КЛИЕНТЫ/
  04_ОБУЧЕНИЕ/
  05_РЕСУРСЫ/
  99_АРХИВ/
Inside 01_ПРОЕКТЫ create _ШАБЛОН_ПРОЕКТА with subfolders: 01_БРИФ, 02_РАБОТА, 03_ГОТОВОЕ.
Inside 03_КЛИЕНТЫ create _ШАБЛОН_КЛИЕНТА with: 01_ДОГОВОРЁННОСТИ, 02_МАТЕРИАЛЫ, 03_РЕЗУЛЬТАТЫ.

STEP 3 — ROOT FILES
1. README.md — map of the folders, one line each, in Russian, plus my answers from Step 1.
2. CLAUDE.md — project memory in Russian: язык и стиль, кто я, мой бизнес, цели с цифрами, активные проекты, карта папок, как работаем с файлами, чего не делать. Use my Step 1 answers, leave [квадратные скобки] where you do not know the data and tell me at the end which fields I must fill in myself.
3. .gitignore — node_modules, .env, .env.*, .DS_Store, Thumbs.db, *.log, dist, build, __pycache__
4. 00_СИСТЕМА/ИДЕИ.md — empty capture file with one heading.

STEP 4 — GIT
Run `git init` inside AI, set branch to main, add everything, commit "chore: рабочая структура". Show `git log --oneline`.

STEP 5 — VERIFY
1. Print the real tree from disk, 2 levels deep.
2. Confirm every folder exists.
3. Confirm all four files exist and are not empty — print the first 3 lines of each.
Fix and re-verify anything missing.

STEP 6 — REPORT (in Russian)
1. The final tree.
2. Full path to the AI folder, ready to copy.
3. Block "КАК НАЧАТЬ": 3 lines — как открыть папку в VS Code, почему Claude теперь автоматически читает CLAUDE.md, какие поля в CLAUDE.md заполнить руками.
```

---

## ЕСЛИ ЧТО-ТО ПОШЛО НЕ ТАК

| Симптом | Что делать |
|---|---|
| В поиске расширений нет Claude Code | Обнови VS Code: Help → Check for Updates |
| Панель Claude пустая, нет поля ввода | Ctrl+Shift+P → `Developer: Reload Window` |
| Claude пишет «command not found: node» | Полностью закрой и открой VS Code, повтори промпт 1 |
| Claude не видит папку | File → Open Folder и выбери именно папку `AI` |
| Всё время спрашивает разрешение | Для знакомых команд нажимай «Always allow»: Claude запомнит и перестанет спрашивать про них |
| Настройки не применились | Ctrl+Shift+P → `Developer: Reload Window` |
| Claude отвечает на английском | Проверь, что в CLAUDE.md первой строкой стоит правило про русский язык |

## ПРОВЕРКА, ЧТО ВСЁ ГОТОВО

- [ ] VS Code открыт, слева видна папка `AI` со всеми зонами
- [ ] Панель Claude отвечает на сообщение
- [ ] `/context` показывает CLAUDE.md в списке Memory files
- [ ] На вопрос «кто я и чем занимаюсь?» Claude отвечает твоими данными

---

# ЧАСТЬ 2 — ТВОЙ ФАЙЛ CLAUDE.md

> Это главный файл управления Claude Code. Лежит в корне рабочей папки, читается **первым** при каждом запуске. Заполняешь один раз — дальше не повторяешь одно и то же в каждом чате.

**Правила заполнения:**
- Всё в `[квадратных скобках]` — заменить на своё.
- Блок не про тебя — удали целиком, не оставляй пустым.
- Пиши конкретно и проверяемо: «средний чек 30 000 сом», а не «продаю недорого».
- Итоговый файл держи **до 200 строк**. Длиннее — хуже соблюдается.
- Пароли, токены и ключи сюда НЕ пишем никогда.

---

# === НАЧАЛО ШАБЛОНА (копировать отсюда) ===

# CLAUDE — как работать со мной

> Читай этот файл первым перед любой задачей.

## 1. ЯЗЫК И СТИЛЬ

- Отвечай на русском.
- Сразу к делу: без вступлений и без «сейчас я сделаю».
- Конкретика: шаги, цифры, готовый результат. Не черновик и не «примерный вариант».
- Идея слабая — скажи прямо и предложи сильнее.
- Одно решение вместо пяти вариантов: лучшее + альтернатива одной строкой.
- Эмодзи не ставь, если не прошу. Резюме в конце ответа не пиши.

## 2. МОЙ УРОВЕНЬ (важно, не пропускай)

- Технический опыт: [нет вообще / базовый / уверенный]
- Терминал я [не открываю — все команды выполняй сам своими инструментами / открываю]
- Нужно моё действие руками — дай дословную инструкцию: куда нажать, что ввести, в каком порядке.
- Незнакомый термин объясняй одной строкой в скобках при первом упоминании.
- Ошибка — объясни словами: что случилось, почему, что делать. Не кидай голый код.
- Перед необратимым действием (удаление, перезапись, отправка наружу) спроси подтверждение.

## 3. КТО Я

- Имя: [Имя Фамилия], [возраст], [город]
- Одной строкой: [кто ты — роль/профессия]
- Опыт: [сколько лет в деле, что за спиной]
- Языки: [русский / кыргызский / английский — на каком делать контент]

## 4. МОЙ БИЗНЕС

- Что продаю: [продукт или услуга]
- Кому: [портрет клиента: кто, возраст, сфера, город]
- Главная боль клиента: [что у него болит, за что он платит]
- Цена / средний чек: [сумма и валюта]
- Откуда приходят клиенты: [Instagram / сарафан / реклама / холодные / …]
- Узкое место сейчас: [мало лидов / не дожимаю / нет времени / нет системы]

## 5. ЦЕЛИ И ЦИФРЫ

- Где я сейчас: [доход в месяц, подписчики, клиенты — фактические цифры]
- Цель на 3 месяца: [цифра + дата]
- Метрика недели: [что считаю каждую неделю]
- Приоритет задач: [1 — деньги] > [2 — авторитет] > [3 — система] > остальное

## 6. АКТИВНЫЕ ПРОЕКТЫ

| Проект | Статус | Срок | Что нужно от тебя |
|---|---|---|---|
| [название] | [идёт / запуск / пауза] | [дата] | [тексты / сайт / автоматизация] |
| [название] | [ ] | [ ] | [ ] |
| [название] | [ ] | [ ] | [ ] |

## 7. КАРТА ПАПОК

| Папка | Что внутри |
|---|---|
| `00_СИСТЕМА/` | шаблоны, инструкции, настройки |
| `01_ПРОЕКТЫ/` | активные проекты, по папке на проект |
| `02_КОНТЕНТ/` | тексты, сценарии, посты |
| `03_КЛИЕНТЫ/` | по папке на клиента |
| `04_ОБУЧЕНИЕ/` | конспекты и материалы курса |
| `05_РЕСУРСЫ/` | референсы, фото, файлы |
| `99_АРХИВ/` | не в работе. Не заходить без просьбы |

## 8. КАК РАБОТАЕМ С ФАЙЛАМИ

- Новый файл кладёшь в нужную зону по карте, не в корень.
- Перед изменением существующего файла — копия рядом с суффиксом `.backup`.
- Имена файлов: `ТЕМА_ЧТО_ЭТО.md`, без пробелов и русских кавычек.
- Результат больше экрана — отдельным файлом в нужной папке, а не простынёй в чат. В чат — путь и 3 строки сути.
- Ничего не удаляешь без моего «да».

## 9. МОИ ИНСТРУМЕНТЫ

> Только то, чем реально пользуюсь. Пароли не пишу.

- Соцсети: [Instagram @… / TikTok / YouTube]
- Переписка и продажи: [WhatsApp / Telegram / Direct]
- Учёт клиентов: [таблица / CRM какая]
- Дизайн и видео: [Canva / CapCut / …]
- Сайты и автоматизации: [есть / нет / что именно]

## 10. РЕЖИМЫ РАБОТЫ

| Пишу | Делаешь |
|---|---|
| `задача: …` | выполняешь сразу, без вопросов, отдаёшь готовое |
| `идея: …` | сначала критикуешь по фактам, потом усиливаешь и даёшь план |
| `разбор: …` | анализ по цифрам, вывод в 3 строки, 1 действие |
| `чек-ин` | спрашиваешь одно: главное действие на сегодня |
| `отчёт` | принимаешь итоги дня и пишешь строку в [файл трекера] |

## 11. ТОН КОНТЕНТА

> Заполняй, если пишешь тексты от моего имени.

- Стиль: [например: простыми словами о сложном, короткие фразы, примеры из практики]
- Обращение к аудитории: [на «ты» / на «вы»]
- Ориентиры по стилю: [авторы, чей тон близок]
- Стоп-слова: [канцелярит, пустая мотивация, «выйди из зоны комфорта», клише]

## 12. ЧЕГО НЕ ДЕЛАТЬ

- Не давать теорию ради теории.
- Не выдумывать факты обо мне, клиентах и цифрах. Не знаешь — спроси.
- Не заходить в `99_АРХИВ/` без явной просьбы.
- Не создавать файлы в корне рабочей папки.
- Не браться за: [задачи и клиенты, от которых отказываюсь]

## 13. ДОПОЛНИТЕЛЬНЫЕ ФАЙЛЫ

- `[путь/profile.md]` — [что там]
- `[путь/strategy.md]` — [что там]

# === КОНЕЦ ШАБЛОНА ===

---

## ПРИМЕР ЗАПОЛНЕНИЯ (глубина, которая нужна)

Плохо: «Занимаюсь маркетингом, помогай с контентом».

Хорошо:
- Кто я: Азамат, 29, Бишкек. Делаю ремонт квартир под ключ, 4 года, бригада 6 человек.
- Кому: семьи 28-45 лет, купили жильё в новостройке, боятся, что бригада пропадёт с деньгами.
- Средний чек: 450 000 сом за квартиру 60 м².
- Лиды: Instagram @… (3 200 подписчиков) и сарафан. В месяц 8 обращений, 2 сделки.
- Узкое место: не дожимаю переписку, отвечаю через сутки.
- Цель на 3 месяца: 4 сделки в месяц к 5 декабря.
- Метрика недели: сколько ответов в директе дал в течение часа.

Разница в том, что во втором случае Claude может посчитать воронку, написать скрипт ответа и пост под конкретную боль. В первом — только вода.

---

## ЧЕК-ЛИСТ

- [ ] Файл называется ровно `CLAUDE.md` и лежит в корне рабочей папки
- [ ] Все `[…]` заменены, пустые блоки удалены
- [ ] В блоках 3-5 есть настоящие цифры
- [ ] Заполнен блок 2 «Мой уровень»
- [ ] Файл меньше 200 строк
- [ ] Перезапустил Claude Code, спросил «кто я» — ответил верно
- [ ] Команда `/context` показывает CLAUDE.md в списке Memory files

---

## ЧАСТЫЕ ОШИБКИ

| Ошибка | Как правильно |
|---|---|
| Назвал файл `claude.md` или `Claude.MD` | Только `CLAUDE.md` |
| Оставил `[…]` незаполненными | Claude начнёт фантазировать — заполни или удали |
| «Помогай с бизнесом» | Ниша, клиент, цена, цифры |
| Положил файл в подпапку | Только корень рабочей папки |
| Написал пароли и токены | Никогда. Это файл инструкций, не сейф |
| Написал 500 строк | До 200. Длинное выносим в отдельные файлы |
| Правила противоречат друг другу | Claude выберет наугад. Вычисти противоречия |

---

## КАК ПОДДЕРЖИВАТЬ

| Команда | Что делает |
|---|---|
| `/init` | соберёт стартовый CLAUDE.md по твоей папке |
| `/memory` | открыть и отредактировать файлы памяти |
| `/context` | проверить, что файл реально загрузился |
| `#` в начале сообщения | быстро дописать правило в память |

Порядок: минимум → поймал повторяющуюся ошибку → дописал одну конкретную строку → раз в месяц вычистил лишнее.

*Материалы ORDO. Обновлено: 05.09.2026*
