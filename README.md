# ATHENA AI — Landing Page

Pre-launch landing page for ATHENA AI crowdfunding campaign.

## 🚀 Deploy to GitHub Pages (5 minutes)

### Step 1: Create GitHub Repository
1. Go to https://github.com/new
2. Name: `athena-ai` (or whatever you prefer)
3. Set to **Public**
4. Click **Create repository**

### Step 2: Upload Files
1. Click **"uploading an existing file"** link
2. Drag & drop `index.html` (and any images later)
3. Click **Commit changes**

### Step 3: Enable GitHub Pages
1. Go to repository **Settings** → **Pages**
2. Source: **Deploy from a branch**
3. Branch: **main** / **(root)**
4. Click **Save**
5. Wait 1-2 minutes → your site is live at:
   `https://YOUR_USERNAME.github.io/athena-ai/`

### Step 4: (Optional) Custom Domain
1. Buy a domain (e.g. `athena-ai.care` — ~$10/year on Namecheap or Porkbun)
2. In GitHub Pages settings, enter your custom domain
3. Add DNS records as GitHub instructs
4. Enable **Enforce HTTPS**

---

## 📧 Connect Email Collection

### Option A: Formspree (simplest, free 50/month)
1. Go to https://formspree.io → Sign up
2. Create new form → Copy your form ID (e.g. `xpzvqkdl`)
3. In `index.html`, find `YOUR_FORMSPREE_ID` and replace with your ID
4. Done! Emails appear in Formspree dashboard

### Option B: MailerLite (free up to 1,000 subscribers)
1. Go to https://mailerlit.com → Sign up
2. Create an embedded form
3. Replace the `<form>` tag in index.html with MailerLite's embed code
4. Better for: email campaigns, automation, newsletters

### Option C: ConvertKit (free up to 10,000 subscribers)
1. Go to https://convertkit.com → Sign up
2. Best for: creators, campaign sequences

---

## 📸 Placeholders to Replace

Before launch, replace these placeholders in `index.html`:

| Placeholder | What to add | Where in code |
|---|---|---|
| Hero device image | Product photo or 3D render of ATHENA station | Search for `hero-device-placeholder` |
| AURA screenshot | Screenshot of AURA running on phone | Search for `proto-mockup-inner` |
| Team photos | Photos of 3 founders | Search for `team-avatar` — uncomment `<img>` tags |
| Pitch video | YouTube embed or hosted video | Search for `videoPlaceholder` |
| OG image | 1200x630px social sharing image | Search for `og-image.jpg` |
| Formspree ID | Your form endpoint | Search for `YOUR_FORMSPREE_ID` |
| GitHub URL | Your actual GitHub Pages URL | Search for `YOUR_USERNAME` |

---

## 🌍 Languages

The site supports 3 languages (EN / DE / UA) with:
- Manual switcher in the navbar
- Auto-detection from browser language
- Saved preference in localStorage

---

## 📁 File Structure

```
athena-ai/
├── index.html          ← The entire site (single file)
├── og-image.jpg        ← Social sharing image (add later)
├── README.md           ← This file
└── images/             ← Create this folder for photos
    ├── team-volodymyr.jpg
    ├── team-khmura.jpg
    ├── team-pelenhas.jpg
    └── product-render.jpg
```

---

© 2026 ATHENA AI


# ATHENA AI — Лендинг

Предстартовая страница для краудфандинговой кампании ATHENA AI.

## 🚀 Деплой на GitHub Pages (5 минут)

### Шаг 1: Создай репозиторий на GitHub
1. Перейди на https://github.com/new
2. Название: `athena-ai` (или любое другое)
3. Поставь **Public**
4. Нажми **Create repository**

### Шаг 2: Загрузи файлы
1. Нажми ссылку **"uploading an existing file"**
2. Перетащи `index.html` (и картинки позже)
3. Нажми **Commit changes**

### Шаг 3: Включи GitHub Pages
1. Зайди в **Settings** → **Pages**
2. Source: **Deploy from a branch**
3. Branch: **main** / **(root)**
4. Нажми **Save**
5. Подожди 1-2 минуты → сайт живёт по адресу:
   `https://ТВОЙ_ЛОГИН.github.io/athena-ai/`

### Шаг 4: (Опционально) Свой домен
1. Купи домен (например `athena-ai.care` — ~$10/год на Namecheap или Porkbun)
2. В настройках GitHub Pages введи свой домен
3. Добавь DNS-записи как указано в инструкции GitHub
4. Включи **Enforce HTTPS**

---

## 📧 Подключение сбора email

### Вариант А: Formspree (самый простой, бесплатно 50 писем/мес)
1. Зайди на https://formspree.io → зарегистрируйся
2. Создай новую форму → скопируй ID формы (например `xpzvqkdl`)
3. В `index.html` найди `YOUR_FORMSPREE_ID` и замени на свой ID
4. Готово! Все email появятся в панели Formspree

### Вариант Б: MailerLite (бесплатно до 1 000 подписчиков)
1. Зайди на https://mailerlit.com → зарегистрируйся
2. Создай встраиваемую форму
3. Замени тег `<form>` в index.html на код от MailerLite
4. Лучше подходит для: рассылок, автоматизации, email-кампаний

### Вариант В: ConvertKit (бесплатно до 10 000 подписчиков)
1. Зайди на https://convertkit.com → зарегистрируйся
2. Лучше подходит для: создателей продуктов, цепочек писем

---

## 📸 Плейсхолдеры, которые нужно заменить

Перед запуском замени эти заглушки в `index.html`:

| Заглушка | Что добавить | Где искать в коде |
|---|---|---|
| Изображение устройства | Фото продукта или 3D-рендер станции ATHENA | Ищи `hero-device-placeholder` |
| Скриншот AURA | Скриншот AURA на телефоне | Ищи `proto-mockup-inner` |
| Фото команды | Фотографии 3 основателей | Ищи `team-avatar` — раскомментируй теги `<img>` |
| Питч-видео | YouTube embed или своё видео | Ищи `videoPlaceholder` |
| OG-картинка | Картинка 1200×630px для соцсетей | Ищи `og-image.jpg` |
| Formspree ID | Твой endpoint формы | Ищи `YOUR_FORMSPREE_ID` |
| URL на GitHub | Твой реальный адрес на GitHub Pages | Ищи `YOUR_USERNAME` |

---

## 🌍 Языки

Сайт поддерживает 3 языка (EN / DE / UA):
- Ручное переключение в навбаре
- Автоопределение по языку браузера
- Сохранение выбора в localStorage

---

## 📁 Структура файлов

```
athena-ai/
├── index.html          ← Весь сайт (один файл)
├── og-image.jpg        ← Картинка для соцсетей (добавить позже)
├── README.md           ← Этот файл
└── images/             ← Создай папку для фото
    ├── team-volodymyr.jpg
    ├── team-khmura.jpg
    ├── team-pelenhas.jpg
    └── product-render.jpg
```

---

© 2026 ATHENA AI