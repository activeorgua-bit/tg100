# Дані до статті «Чорнуха на мільйон»

Сирі дописи й коментарі з розміткою, на яких побудовано всі графіки [статті](https://activeorgua-bit.github.io/tg100/). Період: 1 липня – 30 грудня 2026 року. Канали: вибірка топ-100 Telemetrio.

Файли у форматі CSV: кома між полями, кодування UTF-8. В Excel відкривайте через «Дані → З тексту/CSV», у Google Таблицях через «Файл → Імпортувати». Щоб завантажити файл, натисніть на його назву.

## Файли

| Файл | Що всередині | Рядків |
|---|---|---|
| [posts_nabu_sap.csv](https://activeorgua-bit.github.io/tg100/csv/posts_nabu_sap.csv) | дописи про НАБУ і САП | 6 579 |
| [posts_sbu.csv](https://activeorgua-bit.github.io/tg100/csv/posts_sbu.csv) | дописи про СБУ | 6 878 |
| [posts_hur.csv](https://activeorgua-bit.github.io/tg100/csv/posts_hur.csv) | дописи про ГУР | 3 189 |
| [posts_natspolitsiia.csv](https://activeorgua-bit.github.io/tg100/csv/posts_natspolitsiia.csv) | дописи про Нацполіцію | 12 131 |
| [posts_dbr.csv](https://activeorgua-bit.github.io/tg100/csv/posts_dbr.csv) | дописи про ДБР | 1 306 |
| [posts_ohp.csv](https://activeorgua-bit.github.io/tg100/csv/posts_ohp.csv) | дописи про Офіс Генпрокурора | 5 092 |
| [posts_beb.csv](https://activeorgua-bit.github.io/tg100/csv/posts_beb.csv) | дописи про БЕБ | 609 |
| [comments_nabu_sap.csv](https://activeorgua-bit.github.io/tg100/csv/comments_nabu_sap.csv) | коментарі під дописами про НАБУ і САП | 102 760 |
| [comments_sbu.csv](https://activeorgua-bit.github.io/tg100/csv/comments_sbu.csv) | коментарі під дописами про СБУ | 126 030 |
| [golden_set.csv](https://activeorgua-bit.github.io/tg100/csv/golden_set.csv) | золотий набір: що відповіла людина і що модель | 914 |
| [waves.csv](https://activeorgua-bit.github.io/tg100/csv/waves.csv) | хвилі: той самий наратив щонайменше в 4 каналах за 12 годин | 481 |
| [wave_posts.csv](https://activeorgua-bit.github.io/tg100/csv/wave_posts.csv) | дописи кожної хвилі | 4 495 |
| [narrative_claims.csv](https://activeorgua-bit.github.io/tg100/csv/narrative_claims.csv) | твердження в дописах і наративи, до яких їх зараховано | 6 493 |
| [channels.csv](https://activeorgua-bit.github.io/tg100/csv/channels.csv) | канали: група, підписники, кількість дописів про кожен орган | 91 |
| [experts.csv](https://activeorgua-bit.github.io/tg100/csv/experts.csv) | негативні дописи про НАБУ і САП із цитатами коментаторів | 602 |
| [network_accounts.csv](https://activeorgua-bit.github.io/tg100/csv/network_accounts.csv) | акаунти п'яти мереж | 351 |
| [network_comments.csv](https://activeorgua-bit.github.io/tg100/csv/network_comments.csv) | усі знайдені коментарі цих акаунтів | 16 611 |
| [network_waves.csv](https://activeorgua-bit.github.io/tg100/csv/network_waves.csv) | хвилі коментарів мереж (точки на графіку «Про що і де писали») | 153 |
| [network_links.csv](https://activeorgua-bit.github.io/tg100/csv/network_links.csv) | зв'язки між акаунтами (лінії на графі) | 3 379 |

Як кодували: [codebook.md](codebook.md).

## Поля дописів

| Поле | Значення |
|---|---|
| `post_id`, `body`, `url` | номер запису, орган, посилання на допис |
| `channel`, `channel_handle`, `channel_group`, `channel_subscribers` | канал, його адреса, група у статті (четвірка, мережа «Труха», дев'ятка, решта), підписники |
| `published_kyiv`, `published_utc` | час публікації за Києвом і за Гринвічем |
| `chart_date` | дата, за якою допис рахували на графіках (Гринвіч + 2 години цілий рік) |
| `views`, `reactions`, `comments`, `shares` | лічильники на момент збору |
| `forwarded_from`, `text` | звідки переслано, повний текст |
| `relevant`, `relevance_why` | чи допис справді про цей орган (1 або 0) і чому. Порожньо: розмітити не вдалося |
| **`tone`** | **тональність на графіках**: `negative`, `neutral`, `positive`. Порожньо: допис не про орган і в графіки не потрапив |
| `sentiment_model` | власна тональність допису: `negative`, `neutral`, `mixed`, `positive` |
| `retold` | що допис переказує: `accuse` звинувачення проти органу, `defend` захист, `both` обидва, `action` новина про дії органу, `other` інше |
| `target`, `focus` | на кого спрямовано оцінку (`subject` орган, `third_party` хтось інший) і чи орган головна тема (`main`) чи згаданий побіжно (`passing`) |
| `category`, `tags`, `summary`, `evidence` | рубрика, теги, стислий опис і цитата-підстава |
| `sbu_front` | лише СБУ: бойова чи тилова робота |
| `wave_ids` | номери хвиль із `waves.csv` |
| `copy_group`, `copy_channels` | група майже однакових текстів у всьому масиві і в скількох каналах вона є |
| `ad_price_uah`, `ad_price_basis` | ціна розміщення для дописів у хвилях: з каталогу Telegator або оцінка за підписниками |
| `found_by_words` | за якими словами знайдено |
| `label_model`, `label_prompt`, `labelled_at`, `retold_model` | яка модель розмітила, версія завдання, коли |
| `same_text_hash` | однакове значення означає однаковий текст |

`tone` складено так: негативний, якщо негативна `sentiment_model` або якщо допис нейтральний чи змішаний, але переказує звинувачення (`retold = accuse`). Позитивний, якщо позитивна `sentiment_model` або нейтральний чи змішаний допис переказує захист (`defend`). Решта нейтральні. Одну мітку, у дописі t.me/lachentyt/67800, виправлено вручну на нейтральну, і до хвиль проти НАБУ його не зараховано.

`summary`, `relevance_why`, `tags`, `claim` і назви наративів написала мовна модель. Це переказ того, що стверджують канали, а не встановлені факти.

## Поля коментарів

| Поле | Значення |
|---|---|
| `comment_url`, `post_url`, `post_id`, `comment_id`, `reply_to` | посилання, номер допису в `posts_*.csv`, номер коментаря і коментаря, на який відповідають |
| `posted_utc`, `posted_kyiv`, `text`, `reactions` | час, текст, реакції |
| `by_channel` | 1: написав сам канал. На графіках таких немає |
| `type` | `meaningful` змістовний, `flame` перепалка, `ritual` без змісту, `ad` реклама, `spam` спам |
| `about_body`, `sentiment_to_body` | чи коментар про сам орган і ставлення до нього |
| `theme`, `comment_tone` | тема і загальний тон |
| `stance_to_post` | `agree` вірить сказаному в дописі, `doubt` не вірить, `none` не про це |
| `post_tone` | `tone` допису |
| `label_model`, `stance_prompt`, `labelled_at` | модель, версія завдання для `stance_to_post`, час розмітки |
| `author_no` | випадковий номер автора замість імені, однаковий в обох файлах |
| `network`, `network_account_id`, `network_account_handle` | мережа А–Д, Telegram id і @handle, лише для акаунтів із п'яти мереж |

Імен, @handle та id звичайних коментаторів тут немає. У текстах коментарів приховано телефони, номери карток та електронні адреси. Якщо текст починався знаком, який таблиця могла б сприйняти за формулу, перед ним стоїть апостроф.

Один коментар може бути в обох файлах, якщо допис згадує і НАБУ, і СБУ. Унікальних коментарів 207 443. У `waves.csv` стаття рахує 480 хвиль, ще одна нейтральна. У `network_comments.csv` стаття рахує 16 503 рядки, де `counted_in_article = 1`. Мережі мають ознаки скоординованості, але це не доведені боти.

## Наскільки точна розмітка

Частину дописів і коментарів наосліп, не бачачи відповіді моделі, розмітила людина. Збіг на випадковій вибірці, у дужках 95% довірчий інтервал (метод Вілсона):

| | НАБУ і САП | СБУ |
|---|---|---|
| тональність дописів | 94% (87–97%), 82 дописи | 74% (66–80%), 142 дописи |
| згода чи незгода в коментарях | 71% (63–78%), 152 коментарі | 62% (51–71%), 86 коментарів |

- Негатив із позитивом модель переплутала у 2 дописах із 224. Решта помилок між сусідніми мітками: нейтральний чи ні.
- Загальний баланс тону за людиною й за моделлю майже той самий: −0,40 і −0,44 для НАБУ і САП, +0,10 і +0,11 для СБУ.
- Інтервал описує точність міток, а не кількість дописів: дописи ми не вибирали, а зібрали всі знайдені.
- Розмічала одна людина, у середині грудня 2026 року. Дописи про ГУР, Нацполіцію, ДБР, ОГП і БЕБ вручну не перевіряли.

У `golden_set.csv` поля `human_*` містять відповідь людини, `model_*` відповідь моделі. `sample`: «випадкова» вибірка, за якою пораховано інтервали, або «складні випадки», які добирали навмисно, тому для оцінки точності вони не годяться.
