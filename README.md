# ordo-skills

Скиллы Claude Code на русском для предпринимателей. Скилл - это папка с инструкцией: Claude читает её и делает задачу по готовому порядку. Программировать не нужно.

| Скилл | Что делает | Как позвать |
|---|---|---|
| [`carousel-builder`](skills/carousel-builder) | Карусель для Instagram: 10 слайдов, готовые PNG 1080×1440 | «сделай карусель про...» |
| [`video-editor`](skills/video-editor) | Монтаж своей съёмки: вырезает паузы, ставит субтитры и карточки | «смонтируй это видео» |
| [`kinetic-reels`](skills/kinetic-reels) | Ролик с динамичным текстом под озвучку, без камеры | «сделай ролик про... с динамичным текстом» |
| [`kino-site`](skills/kino-site) | Сайт бизнеса с видео-переходами при прокрутке и публикация на Vercel | «собери кино-сайт по брифу» |
| [`frontend-design`](skills/frontend-design) | Дизайн лендингов. Официальный скилл Anthropic, на английском | «сделай лендинг про...» |

## Установка

Открой Claude Code и напиши:

```
Поставь все скиллы из github.com/aliaskarbekov/ordo-skills в мою глобальную папку ~/.claude/skills и покажи список
```

Перезапусти Claude Code и спроси: «Какие скиллы тебе доступны?»

Для видео нужны Python и ffmpeg. Что поставить и как проверить, написано в [INSTALL.md](INSTALL.md).

Claude Code ещё не стоит? Начни с [CLAUDE_TEMPLATE.md](CLAUDE_TEMPLATE.md): установка с нуля и шаблон файла CLAUDE.md под свой бизнес.

## Обучение

Практикумы и курсы ORDO: [ordoacademy.com](https://ordoacademy.com). Автор в Instagram: [@aliaskarbekov_](https://instagram.com/aliaskarbekov_).

Нашёл ошибку - напиши в [Issues](https://github.com/aliaskarbekov/ordo-skills/issues).

## Лицензия

MIT: можно брать, менять и использовать в работе. У `frontend-design` своя лицензия, Apache 2.0, файл лежит в его папке.
