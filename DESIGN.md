# Стиль «Таймер» — палітра + типографіка + патерни

Дизайн-система з застосунку **Таймер** (https://pavlozibro.github.io/TIMER/).
Естетика: тепла, мінімалістична — кремове тло, **кораловий** акцент, шрифт **Onest**,
величезні цифри на весь екран, круглі «пігулки» (`border-radius:999px`), нічого зайвого.
Один екран = одна дія. Темна тема — тепла димчасто-коричнева, не чорна.

---

## 1. Шрифт

**Onest** (Google Fonts), ваги 400–800. Фолбек: Avenir Next → Segoe UI → system-ui.

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Onest:wght@400;500;600;700;800&display=swap" rel="stylesheet">
```

```css
--font-display:"Onest","Avenir Next","Segoe UI",system-ui,sans-serif; /* заголовки, цифри, великий текст */
--font-body:"Onest","Avenir Next","Segoe UI",system-ui,sans-serif;    /* кнопки, дрібний текст */
```

Великі цифри/текст: `font-weight:800`, `letter-spacing:-.02em`, `line-height:1`.
Для цифр, що змінюються (таймер, лічильник), обовʼязково `font-variant-numeric:tabular-nums` —
щоб не «стрибали» під час відліку.

---

## 2. Палітра

### Світла тема

| Змінна | Значення | Роль |
|---|---|---|
| `--bg` | `#fbfbf9` | тло сторінки (тепле майже-біле) |
| `--ink` | `#16130f` | основний текст |
| `--muted` | `#5c5a54` | вторинний текст |
| `--faint` | `#8a857c` | тьмяний текст / плейсхолдер / неактивне |
| `--accent` | `#f0502e` | **кораловий — головний акцент** |
| `--accent-bright` | `#ff6a45` | яскравіший (hover, увага) |
| `--tint` | `20,18,14` | RGB-триплет чорнила для поверхонь |

### Темна тема

| Змінна | Значення |
|---|---|
| `--bg` | `#181410` (тепла димчасто-коричнева, не чорна) |
| `--ink` | `#f2ede3` |
| `--muted` | `#a49b8c` |
| `--faint` | `#736b5d` |
| `--accent` | `#ff6a45` (яскравіший коралловий — краще на темному) |
| `--accent-bright` | `#ff835f` |
| `--tint` | `236,231,221` |

### Трюк `--tint` (поверхні, що інвертуються)

Усі напівпрозорі поверхні/бордери — через **RGB-триплет** `--tint`:

```css
--ring:      rgba(var(--tint),.12);  /* бордер */
--ring-hi:   rgba(var(--tint),.22);  /* бордер акцентніший */
--surface:   rgba(var(--tint),.04);  /* легка підкладка (пігулки) */
--surface-hi:rgba(var(--tint),.07);  /* підкладка hover */
```

У світлій `--tint:20,18,14` (чорнило), у темній `--tint:236,231,221` (світло) — один
перемикач інвертує всі поверхні. **Тіні НЕ роби через `--tint`** — вони мають лишатись
темними в обох темах.

### Готовий блок змінних

```css
:root{
  --font-display:"Onest","Avenir Next","Segoe UI",system-ui,sans-serif;
  --font-body:"Onest","Avenir Next","Segoe UI",system-ui,sans-serif;
  --bg:#fbfbf9;
  --ink:#16130f; --muted:#5c5a54; --faint:#8a857c;
  --accent:#f0502e; --accent-bright:#ff6a45;
  --tint:20,18,14;
  --ring:rgba(var(--tint),.12); --ring-hi:rgba(var(--tint),.22);
  --surface:rgba(var(--tint),.04); --surface-hi:rgba(var(--tint),.07);
  color-scheme:light;
}
:root[data-theme="dark"]{
  --bg:#181410;
  --ink:#f2ede3; --muted:#a49b8c; --faint:#736b5d;
  --accent:#ff6a45; --accent-bright:#ff835f;
  --tint:236,231,221;
  color-scheme:dark;
}
```

---

## 3. Перемикач теми (SVG сонце/місяць, не емодзі)

Тема ставиться атрибутом `data-theme` на `<html>` і запамʼятовується в `localStorage`.
Дефолт — системна. **Скрипт — у `<head>` до стилів**, інакше сторінка блимне при завантаженні:

```html
<script>
document.documentElement.dataset.theme =
  localStorage.getItem("app-theme") ||
  (matchMedia("(prefers-color-scheme: dark)").matches ? "dark" : "light");
</script>
```

Кнопка — маленька, фіксована праворуч зверху. Обидві іконки в розмітці, CSS показує потрібну:

```css
.theme-btn{
  position:fixed; top:1.1rem; right:1.1rem; width:2.5rem; height:2.5rem;
  display:grid; place-items:center; background:none; border:none; border-radius:999px;
  color:var(--faint); cursor:pointer; transition:color .2s,background .2s;
}
.theme-btn:hover{ color:var(--ink); background:var(--surface-hi); }
.theme-btn svg{ width:1.25rem; height:1.25rem; }
.theme-btn .icon-sun{ display:none; }
:root[data-theme="dark"] .theme-btn .icon-sun{ display:block; }
:root[data-theme="dark"] .theme-btn .icon-moon{ display:none; }
```

```html
<button class="theme-btn" id="themeBtn" aria-label="Перемкнути тему">
  <svg class="icon-moon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
    <path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z"/>
  </svg>
  <svg class="icon-sun" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true">
    <circle cx="12" cy="12" r="4"/>
    <path d="M12 2v2M12 20v2M4.93 4.93l1.41 1.41M17.66 17.66l1.41 1.41M2 12h2M20 12h2M4.93 19.07l1.41-1.41M17.66 6.34l1.41-1.41"/>
  </svg>
</button>
```

```js
themeBtn.addEventListener("click", () => {
  const next = document.documentElement.dataset.theme === "dark" ? "light" : "dark";
  document.documentElement.dataset.theme = next;
  localStorage.setItem("app-theme", next);
});
```

---

## 4. Величезні цифри / великий текст ⭐

Головний елемент екрана — один, величезний, по центру:

```css
.big{
  font-family:var(--font-display); font-weight:800; letter-spacing:-.02em; line-height:1;
  font-size:clamp(6rem,26vw,22rem); font-variant-numeric:tabular-nums; color:var(--ink);
}
```

### Автопідбір розміру під кількість символів

Коли символів більше — шрифт меншає, щоб влазило на екран (0.62 ≈ ширина цифри Onest в em):

```js
function applySize(el, chars){
  el.style.fontSize = "min(" + (96 / (0.62 * chars)).toFixed(1) + "vw, 26vw, 22rem)";
}
```

### Стани кольору

```css
.timer-num{ transition:color .3s; }
.timer-num.warn{ color:var(--accent); }  /* увага (останні 10 с) */
.timer-num.done{ color:var(--accent); }  /* фінал */
```

### «Привиди» — ненабрані розряди

Плейсхолдерні символи — тим самим шрифтом, але бліді:

```css
.ghost{ color:var(--faint); opacity:.4; }
```

### Активна зона вводу — підкреслення

Не border (він тоне під базовою лінією величезного шрифту), а `text-decoration` —
воно тулиться до гліфів:

```css
.seg{ cursor:pointer; }
.seg.active{ text-decoration:underline; text-decoration-color:var(--accent);
  text-decoration-thickness:.045em; text-underline-offset:.1em; }
```

---

## 5. Кнопки

```css
.btn{ font-family:var(--font-body); font-weight:600; letter-spacing:.01em; border:none;
  border-radius:999px; cursor:pointer; transition:background .2s,box-shadow .2s,transform .2s,color .2s; }

/* головна — коралова заливна, одна на екран */
.btn.primary{ background:var(--accent); color:#fff; padding:1rem 3rem; font-size:1.05rem;
  box-shadow:0 10px 28px rgba(240,80,46,.28); }
.btn.primary:hover{ background:var(--accent-bright); }
.btn.primary:active{ transform:translateY(1px); }

/* вторинна — тиха підкладка з бордером */
.btn.secondary{ background:var(--surface); color:var(--ink); padding:.6rem 1.05rem; font-size:.95rem;
  box-shadow:inset 0 0 0 1px var(--ring); }
.btn.secondary:hover{ background:var(--surface-hi); box-shadow:inset 0 0 0 1px var(--ring-hi); }

/* лінк — підкреслений текст, для другорядних дій (Скинути) */
.btn.link{ background:none; color:var(--muted); padding:.4rem .75rem; font-size:.9rem; font-weight:500;
  text-decoration:underline; text-underline-offset:3px; }
.btn.link:hover{ color:var(--ink); }

.btn:disabled{ opacity:.4; cursor:default; box-shadow:none; }
```

Коралова тінь `rgba(240,80,46,.28)` — це `--accent` у RGB, лишай темною в обох темах.

---

## 6. Тло-«атмосфера»

Мʼяке тепле тло з ледь помітним кораловим світінням угорі:

```css
body{ background:var(--bg); color:var(--ink); font-family:var(--font-body); }

.atmosphere{ position:fixed; inset:0; z-index:-1; pointer-events:none;
  background:
    radial-gradient(85% 65% at 12% 0%, rgba(240,80,46,.07), transparent 58%),
    linear-gradient(170deg,#fefdfb 0%,#fbfbf9 45%,#f5f3ee 100%); }

:root[data-theme="dark"] .atmosphere{
  background:
    radial-gradient(85% 65% at 12% 0%, rgba(255,106,69,.10), transparent 58%),
    linear-gradient(170deg,#1d1811 0%,#181410 45%,#120f0a 100%); }
```

---

## 7. Каркас сторінки

Один стовпчик по центру екрана, все інше ховається класом `.hidden`:

```css
body{
  min-height:100dvh; display:flex; flex-direction:column; align-items:center; justify-content:center;
  gap:clamp(1.2rem,4vh,2.6rem); -webkit-font-smoothing:antialiased; user-select:none;
}
.hidden{ display:none !important; }
```

Стани застосунку — просто перемикання видимості блоків (`set` → `run` → `done`),
без роутингу й бібліотек. Один файл, нуль залежностей.

---

## 8. Поведінкові патерни (JS)

### Час — від якоря, не лічильником

`setInterval`-лічильник збивається у фоні. Рахуй від `performance.now()`:

```js
let anchor = performance.now();
const elapsed = () => (performance.now() - anchor) / 1000; // секунди, точно завжди
```

### Подвійний тік: RAF + setInterval

`requestAnimationFrame` дає плавність, але **не виконується у фоновій вкладці** —
тому паралельно `setInterval` (у фоні тротлиться до ~1/с, але живе):

```js
function startTicking(){
  rafId = requestAnimationFrame(function tick(){ step(); rafId = requestAnimationFrame(tick); });
  intervalId = setInterval(step, 250);
}
```

`step()` — ідемпотентна: все обчислює від якоря, тож подвійний виклик безпечний.

### Звук — тільки з жесту користувача

`AudioContext` створюй у клік-хендлері (Старт), інакше браузер заблокує звук:

```js
audioCtx = audioCtx || new (window.AudioContext || window.webkitAudioContext)();
if (audioCtx.state === "suspended") audioCtx.resume();
```

Сигнал — синусоїдний біп ~880 Гц з експоненційним згасанням, без аудіофайлів:

```js
function beep(freq, dur, when = 0){
  const t = audioCtx.currentTime + when;
  const osc = audioCtx.createOscillator(), gain = audioCtx.createGain();
  osc.type = "sine"; osc.frequency.value = freq;
  gain.gain.setValueAtTime(0, t);
  gain.gain.linearRampToValueAtTime(.28, t + .015);
  gain.gain.exponentialRampToValueAtTime(.001, t + dur);
  osc.connect(gain).connect(audioCtx.destination);
  osc.start(t); osc.stop(t + dur + .05);
}
beep(880,.25); beep(880,.25,.35); beep(880,.45,.7);  // потрійний «час вийшов»
```

### Мобільна клавіатура без видимого поля

Прихований `<input inputmode="numeric">` тримає фокус і викликає цифрову клавіатуру;
значення читається з подій, сам інпут завжди порожній:

```css
#buf{ position:fixed; top:0; left:0; width:1px; height:1px; opacity:0; border:none; }
```

### Дрібниці

- Заголовок вкладки = стан застосунку: `document.title = "0:47"` — видно з іншої вкладки.
- Налаштування (тема, останнє значення) — у `localStorage`.
- Клавіатура дублює мишку: Enter — старт, Esc/R — скинути, стрілки/Tab — перемикання зон.
- Перша цифра після скидання **замінює** старе значення, а не дописується.

---

## Шпаргалка

- **Акцент** — кораловий `#f0502e` (світла) / `#ff6a45` (темна). Один акцент на екран.
- **Форма** — усе кругле: `border-radius:999px` для кнопок, іконки в круглих хітбоксах.
- **Цифри/великий текст** — Onest 800, `tabular-nums`, `letter-spacing:-.02em`, `line-height:1`.
- **Головний елемент — один і величезний**, `clamp(6rem,26vw,22rem)` + автозменшення від довжини.
- **Стани** — колір, не декорація: увага/фінал → `--accent`; неактивне → `--faint` з `opacity:.4`.
- **Теми** — `data-theme` на `<html>`, скрипт у `<head>` до стилів; поверхні через `rgba(var(--tint),X)`; тіні лишай темними.
- **Темна** — тепла коричнева `#181410`, не `#000`.
- **Час** — від `performance.now()` якоря; тік = RAF + `setInterval` (фонова вкладка).
- **Звук** — WebAudio-біп, контекст створюй з кліку.
- **Нуль залежностей** — один HTML-файл, системні можливості браузера.
