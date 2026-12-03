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
    Помощник, с помощью которого можно с лёгкостью проходить задания.<br>
    <b>Всё для студентов.</b>
  </p>

  <p>
    Язык / Мова: <b>Русский</b> | <a href="./README_UA.md">Українська</a> | <a href="./GALLERY.md">Галерея</a>
  </p>
</div>

---

<div align="center">
  <h2>Возможности и функционал</h2>
  <img src="./assets/functions.jpg" width="520" alt="InRoute Functions" />
</div>

<br>

### Нейросети и провайдеры (6)

В интерфейсе доступны **3 заменяемые карточки провайдеров** (по умолчанию: Groq, OpenRouter, Gemini). Для каждого провайдера отдельно выбирается текстовая модель и VL-модель (распознавание изображений).

| Провайдер | Доступность | Особенности |
| :--- | :--- | :--- |
| **Groq (GPT OSS 120B)** | Бесплатный | Приоритет для мгновенной генерации |
| **Gemini** | Бесплатный | Быстрая работа и поддержка Vision |
| **OpenRouter** | Бесплатный / Платный | Бесплатные модели с пометкой `:free`, отдельный раздел VL (фото) |
| **DeepSeek** | Платный | Высокая точность в логике и коде |
| **OpenAI (ChatGPT)** | Платный | Стабильная генерация и распознавание |
| **Anthropic (Claude)** | Платный | Продвинутый анализ сложных вопросов |

<br>

### Точность распознавания

```text
Текст и математика ███████████████████░ 96%
Графика и фото     ███████████████░░░░░ 74%  (ограничения бесплатных нейросетей)
```

<br>

<details open>
<summary><b>Поддерживаемые платформы (16)</b></summary>
<br>

| Платформа | Домены |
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
<summary><b>Функции в меню (вкладка Functions)</b></summary>
<br>

- **GUI** — интерфейс на странице: уведомления, ватермарка, трекер статуса; отображение пинга, токенов, скорости генерации и имени пользователя.
- **Panic Button** — мгновенно скрывает интерфейс и переключает на Stealth. Настройки: позиция (4 угла), размер (20–120), видимость (невидимая / видима до нажатия / всегда видима).
- **Recheck Button** — повторно решает текущий вопрос и заново применяет ответ. Настройки: позиция (4 угла), размер (20–120), видимость (невидимая / видима).
- **Auto Name** — автоматически вставляет имя ученика (имя, фамилия, опционально отчество) в формы Naurok, Vseosvita, Classtime, Kahoot и Testix.
- **Auto-Detection** — авто-обнаружение элементов и вопросов на странице.
- **Bypasser** — скрывает курсор и переключение вкладки от JS сайта.
- **Blooket** — авто-ответы и автоматизация режимов: *Factory, Crazy Kingdom, Fishing Frenzy, Cafe*.  
  *(WebGL/Canvas режимы пока не работают: Tower Defense, Tower Defense 2, Monster Brawl, Plushie Panic, Pirate Pool, Zorblitz).*

</details>

<details>
<summary><b>Настройки (вкладка Settings)</b></summary>
<br>

- **Нейросеть** — 3 заменяемые карточки провайдеров.
- **API ключ** — ввод ключа и статус подключения.
- **Режим работы** — `Auto`, `Highlight`, `Stealth`.
- **Stealth-настройки:**
  - **Зникання** — точка исчезает через заданное время (таймер 1–10 сек).
  - **Кут точки** — случайно или один из 4 углов (слева сверху, справа сверху, слева снизу, справа снизу).
- **Auto-настройки:** випадкове КД (случайная задержка) и ползунки минимальной/максимальной задержки.
- **Розширені налаштування:** Web Search (Serper), збереження контексту, Auto-Failover с выбором резервного провайдера, ключ Serper.

</details>

<details>
<summary><b>Прочие модули и система</b></summary>
<br>

- **AI Debug** — время генерации, количество токенов и скорость ответа в реальном времени.
- **Автовход** — автоматический вход в тест.
- **Инъекция кода** — внедрение в JS и CSS среду сайта.
- **Vision-модуль (VLM)** — передача изображений на VL-модели для распознавания текста, формул и графики.
- **Web Search** — поиск в интернете через Serper при сомнении модели.
- **Auto-Failover** — переключение на резервного провайдера при ошибке API или отсутствии ключа.
- **Авторизация** — вход по токену доступа из Telegram-бота.
- **Сезонная тема** — под каждый сезон своя тематика.

</details>

---

<div align="center">
  <h2>Исходный код</h2>
  <img src="./assets/price.jpg" width="520" alt="InRoute Source Code" />
  <p><i>Продукт бесплатный — но его сурс нет. Конечно, кто умеет деобф, тот возьмёт, я не против.</i></p>
</div>

| Параметр | Детали |
| :--- | :--- |
| **Объект** | Полный исходный код (`HTML` / `CSS` / `JavaScript`) |
| **Стоимость** | **$190.00 USD** (`Litecoin`) — единоразово |
| **Доступ** | Бессрочный |
| **Лицензия** | Права на модификацию, ребрендинг и перепродажу производных продуктов |

<br>

<div align="center">
  <h3>Контакты и реквизиты</h3>
  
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
