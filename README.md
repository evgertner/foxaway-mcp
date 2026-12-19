## FoxAway Trip · FoxAway

Можно сравнить даты перелета, выбрать направление или посчитать расходы в поездке.

**Скачайте один ZIP** и [загрузите его в Claude](https://claude.ai/plugins/new/upload). Распаковывать архив не нужно.

- Если коннектор [foxaway.app](https://foxaway.app/) уже подключен, [скачайте навык](https://github.com/evgertner/foxaway-mcp/releases/download/claude-trip-v1.0.0/foxaway-trip-skill.zip).
- Если подключаете впервые, [скачайте плагин с коннектором](https://github.com/evgertner/foxaway-mcp/releases/download/claude-trip-v1.0.0/foxaway-trip-plugin.zip). Проверьте адрес `https://foxaway.app/mcp` и разрешите подключение в Claude.

Откройте новый чат и спросите

> Еду один в Лиссабон в мае на три дня. Сколько заложить на еду и городской транспорт без отеля и трансфера? Покажи расходы за день и за всю поездку.

Для поиска не нужен аккаунт FoxAway. Не указывайте личные и платежные данные. Цены могут измениться. [Как обрабатываются данные](https://foxaway.app/privacy/)

### Claude Code

Для установки через терминал выполните команды и перезапустите Claude Code. ZIP в этом случае не нужен.

```sh
claude plugin marketplace add 'https://github.com/evgertner/foxaway-mcp.git#claude-marketplace-v1'
claude plugin install foxaway-trip@foxaway-app
```

Лицензия MIT распространяется на инструкции, документацию и конфигурацию. Права на название, логотип, сервер и данные сервиса остаются у их владельцев.

---

# FoxAway MCP

**English** · [Русский](#русский)

FoxAway finds cheap flights from Russia, Central Asia, the Caucasus and the CIS (300+ departure cities) and puts them into your AI assistant: fares, price calendars, deals of the day, visa rules and trip briefs.

- Server: `https://foxaway.app/mcp` (streamable HTTP, no key, no sign-in)
- Registry name: `app.foxaway/foxaway`
- Site and connection guide: https://foxaway.app/go/uunm6

## Connect

**ChatGPT.** Open the FoxAway card in the ChatGPT app directory and press *Install*. Then just ask: «cheap flights from Tashkent to Istanbul next month».

**Claude.** Settings → Connectors → *Add custom connector* → paste `https://foxaway.app/mcp`.

**Any MCP client.** Add a remote server with the URL above.

## Tools

| Tool | What it does |
|---|---|
| `find_cheap_flights` | Price of a flight on a route: one day, a month or the next 90 days, within a budget. Without a destination, the cheapest places to fly. |
| `explore_destinations` | Where to fly cheaply when you have no destination yet: by budget, period, sea, warm weather, visa-free, weekend or mood. |
| `price_calendar` | Cheapest days of a month on a route, or up to 10 destinations compared in one call. |
| `deals_now` | Fresh fares noticeably cheaper than the route's usual price, from your city. |
| `trip_brief` | Visa for RU, UZ, KZ, BY passports, best season, weather, money, eSIM, customs, daily costs, checklist. |
| `travel_services` | Where to book hotels, eSIM, insurance, transfers and excursions for a destination. |
| `follow_price` | One-tap link to the FoxAway Telegram bot that tracks a fare and writes when it drops. |

Flights only: no trains, flight status or booking. Prices are per person.

## Try asking

1. Cheap flights from Tashkent to Istanbul next month.
2. Where can I fly from Almaty this weekend under $300?
3. I want the sea on a budget in December. Where from Moscow?
4. Which days in January are cheapest to Bangkok?
5. Compare Istanbul, Dubai and Antalya for the second half of March.
6. Do I need a visa for Georgia with a Kazakh passport?
7. Warm places without a visa for a Uzbek passport, up to $400.
8. Show today's hot deals from Tashkent.
9. I have $200 and a few free days. Surprise me.
10. Tell me when Phuket gets cheaper.

More in [examples.md](examples.md).

---

## Русский

FoxAway ищет дешевые авиабилеты из России, Центральной Азии, Закавказья и СНГ (300+ городов вылета) и отдает их вашему ИИ-помощнику: цены, календарь цен, горящие находки, визы и справка по поездке.

- Сервер: `https://foxaway.app/mcp` (streamable HTTP, без ключа и входа)
- Имя в реестре: `app.foxaway/foxaway`
- Сайт и инструкция по подключению: https://foxaway.app/go/4bju7

### Как подключить

**ChatGPT.** Откройте карточку FoxAway в каталоге приложений ChatGPT и нажмите «Установить». Дальше просто спросите: «сколько стоит билет из Ташкента в Стамбул в следующем месяце».

**Claude.** Настройки → Коннекторы → «Добавить свой коннектор» → вставьте `https://foxaway.app/mcp`.

**Любой MCP-клиент.** Добавьте удаленный сервер с этим адресом.

### Инструменты

| Инструмент | Что делает |
|---|---|
| `find_cheap_flights` | Цена билета на маршруте: на день, на месяц или на 90 дней вперед, в рамках бюджета. Без пункта назначения — самые дешевые места, куда можно улететь. |
| `explore_destinations` | Куда улететь недорого, если направления еще нет: по бюджету, периоду, морю, теплу, безвизу, выходным или настроению. |
| `price_calendar` | Самые дешевые дни месяца на маршруте или сравнение до 10 направлений за один запрос. |
| `deals_now` | Свежие находки заметно дешевле обычной цены маршрута из вашего города. |
| `trip_brief` | Виза для паспортов РФ, UZ, KZ, BY, лучший сезон, погода, деньги, eSIM, таможня, расходы по дням, чек-лист. |
| `travel_services` | Где забронировать отель, eSIM, страховку, трансфер и экскурсии в точке назначения. |
| `follow_price` | Ссылка в Telegram-бот FoxAway в одно касание: бот следит за ценой и пишет, когда она упадет. |

Только авиабилеты: без поездов, статуса рейса и бронирования. Цены указаны за одного человека.

### Что спросить

1. Сколько стоит билет из Ташкента в Стамбул в следующем месяце?
2. Куда улететь из Алматы на выходные до $300?
3. Хочу на море недорого в декабре. Откуда из Москвы?
4. В какие дни января дешевле лететь в Бангкок?
5. Сравни Стамбул, Дубай и Анталью на вторую половину марта.
6. Нужна ли виза в Грузию с паспортом Казахстана?
7. Теплые места без визы для паспорта Узбекистана до $400.
8. Покажи горящие билеты из Ташкента.
9. Есть $200 и несколько свободных дней. Удиви меня.
10. Напиши, когда Пхукет подешевеет.

Еще примеры — в [examples.md](examples.md).
