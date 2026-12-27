---
name: carousel-builder
description: "Используй, когда просят «сделай карусель», «карусель для инстаграм», «слайды для поста», «собери карусель про», «карусель на тему», «make a carousel», «instagram slides», «carousel post» — то есть нужен многослайдовый визуальный пост для Instagram или LinkedIn. Собирает HTML-превью и экспортирует готовые PNG 1080×1440, которые сразу заливаются в ленту. НЕ для: сценариев видео, обложек YouTube, лендингов, одиночных картинок."
version: 1.0.0
---

# Carousel Builder — карусель для Instagram

Делает **карусель из 10 слайдов** формата 3:4 (1080×1440) в двух видах:
1. HTML-файл — листается стрелками, для проверки перед экспортом
2. 10 PNG-файлов — перетаскиваются в Instagram как есть

Работает по любой теме. Стиль берётся из `references/design-system.md` — этот файл ученик правит один раз под свой бренд, дальше все карусели выходят в одном виде.

---

## Что спросить перед началом

Если в запросе этого нет — задай вопросы одним сообщением, не по одному:

1. **Тема** и в чём главная мысль
2. **Кому** — кто листает эту карусель
3. **Что должен сделать** после — сохранить, написать в директ, подписаться
4. Первый раз: **ник, цвета, шрифт** — если `references/design-system.md` ещё не заполнен

Дальше не спрашивай. Всё остальное решай сам.

---

## Конвейер

### Шаг 1. Текст
Напиши 10 слайдов текстом и **покажи на утверждение до вёрстки**. Переписать текст стоит минуту, перерисовать 10 слайдов — двадцать.

### Шаг 2. Вёрстка
Собери один HTML-файл: `carousels/<slug>/<slug>.html`. Один файл, без внешних зависимостей кроме шрифта.

### Шаг 3. Экспорт
Напиши и запусти `export.py` (код ниже) → 10 PNG в `carousels/<slug>/png/`.

### Шаг 4. Проверка
Открой 3 PNG (первый, средний, последний) и **посмотри глазами**: не обрезан ли текст, не наехали ли элементы, читается ли на маленьком экране. Только потом отдавай.

### Шаг 5. Подпись
Вместе со слайдами всегда дай **готовый текст под пост**: 3–5 строк + призыв. Никогда не отдавай слайды без подписи.

---

## Структура 10 слайдов

| # | Тип | Задача |
|---|-----|--------|
| 01 | **Обложка** | Остановить скролл. Цифра, провокация или обещание |
| 02 | **Проблема** | Почему привычный способ не работает |
| 03 | **Разворот** | Что делать вместо этого — главная мысль карусели |
| 04 | **Доказательство** | Цифра, скриншот, до/после, пример |
| 05 | **Пункт 1** | Первая часть решения |
| 06 | **Пункт 2** | Вторая |
| 07 | **Пункт 3** | Третья |
| 08 | **Инструкция** | 3 конкретных шага — то, ради чего сохраняют |
| 09 | **Удар** | Одна сильная фраза на весь слайд |
| 10 | **Призыв** | Ник + одно действие |

**Чередование фона:** нечётные — тёмные, чётные — светлые. Глаз получает ритм, карусель не выглядит простынёй.

---

## Правила текста

- **Обложка:** конкретика вместо общих слов. «Собрал воронку за 40 минут» сильнее, чем «Как автоматизировать бизнес».
- **Заголовки:** 4–8 слов. Начинай с цифры, глагола или провокации.
- **Тело:** 2–3 предложения. Пример вместо теории. Ноль воды.
- **Слайд 08:** точные шаги, названия инструментов, ссылки. Расплывчатое не сохраняют.
- **Слайд 10:** одно действие. Не «подпишись, сохрани и напиши», а что-то одно.
- Не выдумывай цифры и факты. Не знаешь — спроси или убери.

---

## Технические рамки

| Параметр | Значение |
|---|---|
| Размер в HTML | 600 × 800 px |
| Итоговый PNG | 1080 × 1440 px |
| Множитель при съёмке | `device_scale_factor = 1.8` |
| Слайдов | ровно 10 |
| Безопасные поля | 48 px от каждого края в HTML-размере |

Верстай в **фиксированных пикселях**, не в vw/vh — иначе экспорт поедет.

---

## Каркас HTML

```html
<!DOCTYPE html><html lang="ru"><head><meta charset="utf-8">
<link href="https://fonts.googleapis.com/css2?family=Manrope:wght@400;600;700;800&display=swap" rel="stylesheet">
<style>
  :root{ --dark:#0A0A0A; --light:#F4F3EF; --accent:#22D3EE; }
  *{box-sizing:border-box;margin:0;padding:0}
  body{background:#151515;display:grid;place-items:center;min-height:100vh;font-family:Manrope,sans-serif}
  .stage{position:relative;width:600px;height:800px}
  .slide{position:absolute;inset:0;display:none;flex-direction:column;justify-content:center;padding:64px 56px}
  .slide.active{display:flex}
  .dark{background:var(--dark);color:var(--light)}
  .light{background:var(--light);color:var(--dark)}
  h2{font-size:52px;font-weight:800;letter-spacing:-.03em;line-height:1.04}
  p{font-size:22px;line-height:1.45;margin-top:22px;opacity:.82}
  .accent{color:var(--accent)}
  .num{position:absolute;top:44px;right:52px;font-size:14px;font-weight:800;opacity:.4}
  .controls{position:fixed;bottom:22px;display:flex;gap:10px}
</style></head><body>
<div class="stage">
  <section class="slide dark active"><div class="num">01</div>
    <h2>Заголовок <span class="accent">обложки</span></h2>
    <p>Подзаголовок в одну-две строки.</p>
  </section>
  <!-- ...ещё 9 секций... -->
</div>
<div class="controls"><button onclick="go(-1)">←</button><button onclick="go(1)">→</button></div>
<script>
  let i=0; const s=[...document.querySelectorAll('.slide')];
  function go(d){ s[i].classList.remove('active'); i=(i+d+s.length)%s.length; s[i].classList.add('active'); }
  addEventListener('keydown',e=>{ if(e.key==='ArrowRight')go(1); if(e.key==='ArrowLeft')go(-1); });
</script></body></html>
```

Класс `.controls` обязателен — скрипт экспорта прячет его по этому имени.

---

## Скрипт экспорта

Сохрани рядом с HTML как `export.py`, подставь имя файла, запусти:

```python
# export.py — снимает 10 слайдов в PNG 1080×1440
import asyncio, pathlib
from playwright.async_api import async_playwright

HTML = pathlib.Path("carousel.html").resolve()   # ← имя своего файла
OUT  = HTML.parent / "png"
TOTAL, W, H, DPR = 10, 600, 800, 1.8

async def main():
    OUT.mkdir(exist_ok=True)
    async with async_playwright() as p:
        b = await p.chromium.launch()
        pg = await b.new_page(viewport={"width": W, "height": H}, device_scale_factor=DPR)
        await pg.goto(HTML.as_uri())
        await pg.wait_for_load_state("networkidle")
        await pg.wait_for_timeout(2000)                       # ждём шрифт
        await pg.add_style_tag(content=".controls{display:none!important}"
                               "body{background:transparent}")
        for i in range(TOTAL):
            if i: await pg.evaluate("go(1)"); await pg.wait_for_timeout(250)
            await pg.locator(".slide.active").screenshot(path=str(OUT / f"slide_{i+1:02d}.png"))
            print("slide_%02d.png" % (i + 1))
        await b.close()

asyncio.run(main())
```

Запуск: `python export.py`

---

## Чек-лист перед выдачей

- [ ] Ровно 10 PNG размером 1080×1440
- [ ] Кнопок листания на картинках нет
- [ ] Шрифт прогрузился — не системный Arial
- [ ] Текст нигде не обрезан и не наехал
- [ ] Ник и призыв на последнем слайде верные
- [ ] Готова подпись под пост

---

## Чего не делать

- Не отдавать HTML вместо PNG — в Instagram грузятся картинки
- Не делать 11 и больше слайдов: досматриваемость падает
- Не ставить мелкий текст: всё меньше 18 px в HTML-размере на телефоне не читается
- Не менять цвета от карусели к карусели — узнаваемость строится повторением
- Не вставлять фото без затемняющей подложки под текстом

---

## Дополнительно

`references/design-system.md` — цвета, шрифты, размеры и правила бренда. Читай его перед вёрсткой, правь под себя один раз.
