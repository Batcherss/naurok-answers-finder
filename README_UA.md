<div align="center">
  <h1>InRoute Helper — Naurok Helper</h1>
  <img src="./assets/banner.png" width="520" alt="InRoute Helper Banner" />
  <br><br>
  
  <a href="https://t.me/inrouteofficial">
    <img src="https://img.shields.io/badge/Telegram-@inrouteofficial-111111?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram" />
  </a>
  <a href="https://donatello.to/inroute">
    <img src="https://img.shields.io/badge/Donatello-Support_Project-111111?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Support on Donatello" />
  </a>
  <img src="https://img.shields.io/badge/Platforms-16_Supported-111111?style=for-the-badge" alt="16 Platforms" />
  <img src="https://img.shields.io/badge/Price-Free-111111?style=for-the-badge" alt="Free" />

  <p>
    Помічник, за допомогою якого можна з легкістю проходити завдання.<br>
    <b>Все для студентів.</b>
  </p>

  <p>
    Мова / Язык: <a href="./README.md">Русский</a> | <b>Українська</b> | <a href="./GALLERY.md">Галерея</a>
  </p>
</div>

---

<div align="center">
  <h2>Можливості та функціонал</h2>
  <img src="./assets/functions.jpg" width="520" alt="InRoute Functions" />
</div>

<br>

### Нейромережі та провайдери (6)

В інтерфейсі доступні **3 змінні картки провайдерів** (за замовчуванням: Groq, OpenRouter, Gemini). Для кожного провайдера окремо обирається текстова модель та VL-модель (розпізнавання зображень).

| Провайдер | Доступність | Особливості |
| :--- | :--- | :--- |
| **Groq (GPT OSS 120B)** | Безкоштовний | Пріоритет для миттєвої генерації |
| **Gemini** | Безкоштовний | Швидка робота та підтримка Vision |
| **OpenRouter** | Безкоштовний / Платний | Безкоштовні моделі з позначкою `:free`, окремий розділ VL (фото) |
| **DeepSeek** | Платний | Висока точність у логіці та коді |
| **OpenAI (ChatGPT)** | Платний | Стабільна генерація та розпізнавання |
| **Anthropic (Claude)** | Платний | Просунутий аналіз складних запитань |

<br>

### Точність розпізнавання

```text
Текст і математика ███████████████████░ 96%
Графіка та фото    ███████████████░░░░░ 74%  (обмеження безкоштовних нейромереж)
```

<br>

<details open>
<summary><b>Підтримувані платформи (16)</b></summary>
<br>

| Платформа | Домени |
| :--- | :--- |
| **Naurok** | `naurok.ua`, `naurok.com.ua` |
| **Vseosvita** | `vseosvita.ua` |
| **Kahoot** | `kahoot.it` |
| **JustClass** | `justclass.com.ua`, `justclass.me` |
| **Classtime** | `classtime.com` |
| **Miyklas** | `miyklas.com.ua` |
| **Google Forms** | `docs.google.com`, `forms.gle`, `forms.google.com` |
| **Wayground** | `wayground.com` |
| **Blooket** | `blooket.com` |
| **Gimkit** | `gimkit.com` |
| **Wordwall** | `wordwall.net` |
| **Testix** | `testix.com.ua` |
| **Amplify** | `amplify.com` |
| **Arbook** | `arbook.info` |

</details>

<details>
<summary><b>Функції в меню (вкладка Functions)</b></summary>
<br>

- **GUI** — інтерфейс на сторінці: сповіщення, ватермарка, трекер статусу; відображення пінгу, токенів, швидкості генерації та імені користувача.
- **Panic Button** — миттєво приховує інтерфейс і перемикає на Stealth. Налаштування: позиція (4 кути), розмір (20–120), видимість (невидима / видима до натискання / завжди видима).
- **Recheck Button** — повторно вирішує поточне запитання та заново застосовує відповідь. Налаштування: позиція (4 кути), розмір (20–120), видимість (невидима / видима).
- **Auto Name** — автоматично вставляє ім'я учня (ім'я, прізвище, опціонально по батькові) у форми Naurok, Vseosvita, Classtime, Kahoot та Testix.
- **Auto-Detection** — автовиявлення елементів та запитань на сторінці.
- **Bypasser** — приховує курсор та перемикання вкладки від JS сайту.
- **Blooket** — автовідповіді та автоматизація режимів: *Factory, Crazy Kingdom, Fishing Frenzy, Cafe*.  
  *(WebGL/Canvas режими поки що не працюють: Tower Defense, Tower Defense 2, Monster Brawl, Plushie Panic, Pirate Pool, Zorblitz).*

</details>

<details>
<summary><b>Налаштування (вкладка Settings)</b></summary>
<br>

- **Нейромережа** — 3 змінні картки провайдерів.
- **API ключ** — введення ключа та статус підключення.
- **Режим роботи** — `Auto`, `Highlight`, `Stealth`.
- **Stealth-налаштування:**
  - **Зникання** — крапка зникає через заданий час (таймер 1–10 сек).
  - **Кут точки** — випадково або один із 4 кутів (зліва зверху, справа зверху, зліва знизу, справа знизу).
- **Auto-налаштування:** випадкове КД (випадкова затримка) та повзунки мінімальної/максимальної затримки.
- **Розширені налаштування:** Web Search (Serper), збереження контексту, Auto-Failover із вибором резервного провайдера, ключ Serper.

</details>

<details>
<summary><b>Інші модулі та система</b></summary>
<br>

- **AI Debug** — час генерації, кількість токенів та швидкість відповіді в реальному часі.
- **Автовхід** — автоматичний вхід у тест.
- **Ін'єкція коду** — впровадження в JS та CSS середовище сайту.
- **Vision-модуль (VLM)** — передача зображень на VL-моделі для розпізнавання тексту, формул та графіки.
- **Web Search** — пошук в інтернеті через Serper у разі сумнівів моделі.
- **Auto-Failover** — перемикання на резервного провайдера при помилці API або відсутності ключа.
- **Авторизація** — вхід за токеном доступу з Telegram-бота.
- **Сезонна тема** — під кожен сезон своя тематика.

</details>

---

<div align="center">
  <h2>Вихідний код</h2>
  <img src="./assets/price.jpg" width="520" alt="InRoute Source Code" />
  <p><i>Продукт безкоштовний — але його сурс ні. Звісно, хто вміє деобф, той візьме, я не проти.</i></p>
</div>

| Параметр | Деталі |
| :--- | :--- |
| **Об'єкт** | Повний вихідний код (`HTML` / `CSS` / `JavaScript`) |
| **Вартість** | **\$190.00 USD** (`Litecoin`) — одноразово |
| **Доступ** | Безстроковий |
| **Ліцензія** | Права на модифікацію, ребрендинг та перепродаж похідних продуктів |

<br>

<div align="center">
  <h3>Контакти та реквізити</h3>
  
  <a href="https://t.me/inrouteofficial">
    <img src="https://img.shields.io/badge/Telegram-inrouteofficial-111111?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram" />
  </a>
  <img src="https://img.shields.io/badge/Discord-gaondon55453-111111?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" />
  <a href="https://donatello.to/inroute">
    <img src="https://img.shields.io/badge/Donatello-inroute-111111?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Donatello" />
  </a>

  <p><b>Litecoin (LTC):</b></p>
  <code>LPtHYyDmJUe9inA5uqGRrDysJ9G4dvdp1k</code>
</div>
