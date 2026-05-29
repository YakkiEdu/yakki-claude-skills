---
name: design
description: Generate production-quality HTML/CSS with zero dependencies. Single-file output, responsive, accessible. Use for landing pages, presentations, UI components.
invoke: /design
argument-hint: "type (landing|presentation|component|form) [description]"
---

# Design HTML Skill

> Адаптировано из gstack `/design-html`. Создаёт production-ready HTML без зависимостей.

## Scope

**USE FOR:** Static web pages, landing pages, HTML presentations, prototypes, documentation pages.

**DO NOT USE FOR:** Android Compose UI, React components, dynamic web apps.

**YAKKI Output Location:** `yakki-intel/web/` for production site files.

## When to Use

- Создание landing page
- HTML презентации
- UI компоненты (статические)
- Формы и интерфейсы
- Прототипы без фреймворков

## Quick Reference

```bash
/design landing "SaaS product for teachers"
/design presentation "Quarterly review, 10 slides"
/design component "Pricing table with 3 tiers"
/design form "Contact form with validation"
```

---

## Core Principles

### 1. Zero Dependencies
- Один HTML файл
- Встроенный CSS (no external stylesheets)
- Vanilla JS только если необходимо
- Никаких CDN, npm, frameworks
- **Цель:** <30KB total

### 2. Production Quality
- Semantic HTML5
- CSS Grid/Flexbox для layout
- CSS Variables для theming
- Responsive (mobile-first)
- Accessible (WCAG 2.1 AA)

### 3. No AI Slop
**Избегать:**
- Фиолетовые градиенты по умолчанию
- Roboto как единственный шрифт
- Безликие stock illustrations
- "Lorem ipsum" вместо реального контента
- Чрезмерный glassmorphism без причины

**Вместо этого:**
- Продуманная цветовая палитра
- System fonts или 1-2 Google Fonts
- Осмысленная типографика
- Реальный placeholder текст
- Минималистичный, функциональный дизайн

---

## Design Process

### Step 1: Clarify Requirements

Спросить (если не указано):
1. **Цель** — что должен делать пользователь?
2. **Аудитория** — для кого?
3. **Стиль** — modern/classic/playful/professional?
4. **Цвета** — есть brand guidelines?
5. **Контент** — текст, изображения, данные?

### Step 2: Design System

Создать CSS variables:

```css
:root {
  /* YAKKI Spy Theme Colors (optional) */
  /* --color-primary: #0D1B2A; */
  /* --color-secondary: #1B263B; */
  /* --color-accent: #FFD700; */
  /* --color-text: #E0E1DD; */

  /* Default Colors */
  --color-primary: #2563eb;
  --color-primary-dark: #1d4ed8;
  --color-secondary: #64748b;
  --color-background: #ffffff;
  --color-surface: #f8fafc;
  --color-text: #1e293b;
  --color-text-muted: #64748b;
  --color-border: #e2e8f0;
  --color-error: #ef4444;
  --color-success: #22c55e;

  /* Color scheme for dark mode */
  color-scheme: light dark;

  /* Typography */
  --font-sans: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  --font-mono: ui-monospace, 'Cascadia Code', 'Source Code Pro', monospace;

  /* Spacing */
  --space-xs: 0.25rem;
  --space-sm: 0.5rem;
  --space-md: 1rem;
  --space-lg: 1.5rem;
  --space-xl: 2rem;
  --space-2xl: 3rem;

  /* Layout */
  --max-width: 1200px;
  --border-radius: 0.5rem;

  /* Shadows */
  --shadow-sm: 0 1px 2px rgba(0,0,0,0.05);
  --shadow-md: 0 4px 6px rgba(0,0,0,0.1);
  --shadow-lg: 0 10px 15px rgba(0,0,0,0.1);
}

/* Dark mode */
@media (prefers-color-scheme: dark) {
  :root {
    --color-background: #0f172a;
    --color-surface: #1e293b;
    --color-text: #f1f5f9;
    --color-text-muted: #94a3b8;
    --color-border: #334155;
  }
}
```

### Step 3: Build Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Page Title</title>
  <meta name="description" content="Page description for SEO">
  <style>
    /* CSS here */
  </style>
</head>
<body>
  <header><!-- Nav --></header>
  <main><!-- Content --></main>
  <footer><!-- Footer --></footer>
  <script>
    // Minimal JS if needed
  </script>
</body>
</html>
```

### Step 4: Responsive Breakpoints

```css
/* Mobile first */
.container {
  padding: var(--space-md);
}

/* Tablet */
@media (min-width: 768px) {
  .container {
    padding: var(--space-lg);
  }
}

/* Desktop */
@media (min-width: 1024px) {
  .container {
    max-width: var(--max-width);
    margin: 0 auto;
  }
}
```

---

## Templates

### Landing Page Structure

```html
<body>
  <header class="header">
    <nav class="nav">
      <a href="/" class="logo">Brand</a>
      <ul class="nav-links">
        <li><a href="#features">Features</a></li>
        <li><a href="#pricing">Pricing</a></li>
        <li><a href="#contact" class="btn btn-primary">Get Started</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <section class="hero">
      <h1>Main Headline</h1>
      <p>Supporting text that explains the value proposition</p>
      <a href="#" class="btn btn-primary btn-large">CTA Button</a>
    </section>

    <section id="features" class="features">
      <h2>Features</h2>
      <div class="feature-grid">
        <!-- 3-4 feature cards -->
      </div>
    </section>

    <section id="pricing" class="pricing">
      <h2>Pricing</h2>
      <div class="pricing-grid">
        <!-- Pricing tiers -->
      </div>
    </section>

    <section id="contact" class="cta">
      <h2>Ready to start?</h2>
      <form><!-- Contact form --></form>
    </section>
  </main>

  <footer class="footer">
    <p>&copy; 2026 Brand. All rights reserved.</p>
  </footer>
</body>
```

### Presentation Structure

```html
<body>
  <div class="slides">
    <section class="slide" id="slide-1">
      <h1>Title Slide</h1>
      <p class="subtitle">Subtitle or date</p>
    </section>

    <section class="slide" id="slide-2">
      <h2>Slide Title</h2>
      <ul>
        <li>Point 1</li>
        <li>Point 2</li>
        <li>Point 3</li>
      </ul>
    </section>

    <!-- More slides -->
  </div>

  <nav class="slide-nav">
    <button id="prev">←</button>
    <span id="current">1</span> / <span id="total">10</span>
    <button id="next">→</button>
  </nav>

  <script>
    // Keyboard navigation: Arrow keys, Space
    // Click navigation: Buttons, slide areas
  </script>
</body>
```

---

## Accessibility Checklist

- [ ] All images have `alt` text
- [ ] Color contrast ratio ≥ 4.5:1
- [ ] Focus states visible (`:focus-visible`)
- [ ] Skip links for keyboard navigation
- [ ] ARIA labels where needed
- [ ] Semantic HTML (`<nav>`, `<main>`, `<article>`)
- [ ] Form labels associated with inputs
- [ ] Error messages announced to screen readers

---

## Output Format

После создания HTML:

1. **Сохранить** в указанный файл
2. **Показать превью** — открыть в браузере если возможно
3. **Проверить размер** — должен быть <30KB
4. **Валидация** — HTML и CSS должны быть валидными

```bash
# Проверка размера
wc -c output.html

# Валидация (если есть)
npx html-validate output.html
```

---

## Integration with Other Skills

- `/brainstorm` → `/planning` → `/design` — сначала идея, потом план, потом дизайн
- `/design` → `/deploy site` — задеплоить статику
- `/design` → accessibility/visual check — для статического HTML проверка важнее TDD
