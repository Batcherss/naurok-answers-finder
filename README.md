<div align="center">
  <h1>InRoute Helper - Бесплатно не значит плохо</h1>
  <img src="./assets/banner.png" width="520" alt="InRoute Helper Banner" />
  <br><br>
  
  <a href="https://t.me/inrouteofficial">
    <img src="https://img.shields.io/badge/Telegram-@inrouteofficial-111111?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram" />
  </a>
  <a href="https://donatello.to/inroute">
    <img src="https://img.shields.io/badge/Donatello-Support_Project-111111?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Support on Donatello" />
  </a>
  <a href="./GALLERY.md">
    <img src="https://img.shields.io/badge/Gallery-Open-111111?style=for-the-badge&logo=googlephotos&logoColor=white" alt="Gallery" />
  </a>
  <img src="https://img.shields.io/badge/Platforms-17_Supported-111111?style=for-the-badge" alt="17 Platforms" />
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
  <h2>Крупное обновление 0.6.9</h2>
</div>

- **MathJax / MathML / KaTeX** — формулы теперь декодируются на всех платформах: дроби (`32/x`), степени (`x^2`), корни (`sqrt(...)`), системы и таблицы. В модель попадает читаемый текст, а не склеенные символы.
- **Optima Osvita** — новая поддерживаемая платформа (Moodle-уроки: одиночный/множественный выбор и текстовый ввод).
- **Classtime Essay** — поддержка эссе: короткий ответ, учёт изображения, формат `ответ / так|ні`. Подсказка больше не исчезает при вводе текста.
- **Пул API-ключей** — несколько ключей на каждого провайдера, ротация «лестницей» при лимите, затем Auto-Failover.
- **Кастомные провайдеры** — OpenAI-совместимые API с отдельной текстовой и VL-моделью.
- **Цвет подсветки** — 8 пресетов + выбор любого цвета (только для режима Highlight).
- **Gemini 3.8 Flash** — модель по умолчанию.
- **Web Search** — улучшенный классификатор YES/NO и резервный провайдер.

---

<div align="center">
  <h2>Возможности и функционал</h2>
  <img src="./assets/functions.jpg" width="520" alt="InRoute Functions" />
</div>

<br>

### Нейросети и провайдеры (6 + кастомные)

В интерфейсе доступны **3 заменяемые карточки провайдеров** (по умолчанию: Groq, OpenRouter, Gemini). Для каждого провайдера отдельно выбирается текстовая модель и VL-модель (распознавание изображений).

| Провайдер | Доступность | Особенности |
| :--- | :--- | :--- |
| **Groq (GPT OSS 120B)** | Бесплатный | Приоритет для мгновенной генерации |
| **Gemini 3.8 Flash** | Бесплатный | Быстрая работа и поддержка Vision |
| **OpenRouter** | Бесплатный / Платный | Бесплатные модели с пометкой `:free`, отдельный раздел VL (фото) |
| **DeepSeek** | Платный | Высокая точность в логике и коде |
| **OpenAI (ChatGPT)** | Платный | Стабильная генерация и распознавание |
| **Anthropic (Claude)** | Платный | Продвинутый анализ сложных вопросов |
| **Custom API** | Любой | OpenAI-совместимый сервер: Base URL, текстовая модель и VL-модель |

**Пул ключей:** для каждого провайдера можно хранить несколько API-ключей. При лимите ключ автоматически меняется на следующий, а после исчерпания пула срабатывает Auto-Failover.

**Кастомные провайдеры:** можно добавить свой OpenAI-совместимый API, указать отдельную модель для текста и для изображений (VL). Чекбокс объединяет их в один список моделей.

<br>

### Точность распознавания

```text
Текст и математика ███████████████████░ 96%
Графика и фото     ███████████████░░░░░ 74%  (ограничения бесплатных нейросетей)
```

<br>

<details open>
<summary><b>Поддерживаемые платформы (17)</b></summary>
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
| **Optima Osvita** | `optima-osvita.org` |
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

- **Нейросеть** — 3 заменяемые карточки провайдеров + кастомные OpenAI-совместимые провайдеры.
- **API-ключи (пул)** — несколько ключей на провайдера, счётчик и выпадающий список, выбор/добавление/удаление, ротация при лимите и Auto-Failover.
- **Режим работы** — `Auto`, `Highlight`, `Stealth`.
- **Цвет подсветки** — 8 готовых цветов и собственный color picker. Цвет применяется только в режиме Highlight.
- **Stealth-настройки:**
  - **Зникання** — точка исчезает через заданное время (таймер 1–10 сек).
  - **Кут точки** — случайно или один из 4 углов (слева сверху, справа сверху, слева снизу, справа снизу).
- **Auto-настройки:** випадкове КД (случайная задержка) и ползунки минимальной/максимальной задержки.
- **Розширені налаштування:** Web Search (Serper), збереження контексту, Auto-Failover с выбором резервного провайдера, ключ Serper.

</details>

<details>
<summary><b>Прочие модули и система</b></summary>
<br>

- **MathJax / MathML / KaTeX декодер** — преобразует формулы в линейный читаемый текст (`32/x`, `x^2`, `sqrt(...)`, `10^(−4)`) на всех поддерживаемых сайтах.
- **Classtime Essay** — короткий ответ в поле эссе; при наличии изображения формат `ответ / так|ні`; подсказка с ответом остаётся видимой во время ввода.
- **AI Debug** — время генерации, количество токенов и скорость ответа в реальном времени.
- **Автовход** — автоматический вход в тест.
- **Инъекция кода** — внедрение в JS и CSS среду сайта.
- **Vision-модуль (VLM)** — передача изображений на VL-модели для распознавания текста, формул и графики.
- **Web Search** — поиск в интернете через Serper при сомнении модели.
- **Auto-Failover** — переключение на резервного провайдера при ошибке API или отсутствии ключа.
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
