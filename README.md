# Steam Advance 0.4.0

[Скачать / Download v0.4.0](https://github.com/vagimtemnikov2007-cmd/steam-advance/releases/tag/v0.4.0)

**Аналитика аккаунта** доступна в настольном Steam. Нажмите на число слева от кнопки новостей. В отдельном окне откроется график игрового времени, достижений, покупок и активаций, а также запусков игр. Выберите 7, 30 или 90 дней. Стрелки переключают периоды, календарь задаёт последний день. Нажимайте на показатели, чтобы скрывать и возвращать линии. Наведите курсор на день для разбивки по играм, нажмите для закрепления. Клавиши ← и → переключают дни, Esc закрывает окно.

Время считается по сеансам на этом ПК. Сеанс делится по местной полуночи, одновременные игры учитываются в сумме один раз. Достижения берутся из локального кэша Steam, включая игры с ограниченными функциями профиля. Покупки и активации считаются по датам получения игр в библиотеку, включая подарки и бесплатные игры. Данные о платежах не читаются. Журналы и кэш могут быть неполными. Аналитика сохраняет локально номера игр и время сеансов отдельно для каждого аккаунта. При нескольких аккаунтах общий журнал запусков не используется.

Наведите курсор на **Игры** в профиле, чтобы увидеть суммарное время в часах и минутах. Наведите на **уровень**, чтобы узнать точное количество XP. Данные берутся из доступных вам страниц игр и значков Steam. Для просмотра игр может потребоваться вход в Steam.

**Нажмите на уровень**, чтобы открыть рейтинг по XP. Вкладка **Мир** показывает общий рейтинг, а **Страна** предлагает страну из профиля и позволяет выбрать другую. Данные этих вкладок загружаются из [SteamSets](https://steamsets.com/leaderboards/highest-level). В таблице представлены отслеживаемые сервисом профили, доступны до 100 страниц по 50 мест. Данные сервиса могут отставать от Steam. Для загрузки рейтинга плагин передаёт SteamSets только выбранную страну и номер страницы.
Если SteamSets недоступен, плагин загружает [топ-2 000 Steam Tracker](https://steam-tracker.com/ranking/level) по уровню. В этом режиме страна фильтрует только эту выборку, а кнопка **Показать** в столбце XP запрашивает точный опыт у Steam. Браузерному расширению нужен доступ к steamsets.com и steam-tracker.com.

На вкладке **Друзья** сравниваются владелец открытого профиля и его друзья. Поставьте галочку **Включить друзей друзей**, чтобы расширить круг. Источник для этой вкладки — Steam Community. Приватные списки и скрытый опыт недоступны. На больших списках используйте **Загрузить ещё**. Места пересчитываются по мере загрузки. Ссылка **Значки Steam** открывает обычную страницу значков.

Наведите курсор на **Друг друга** в столбце **Круг**, чтобы увидеть имена общих друзей. Список учитывает уже загруженные открытые связи. Если нажать **Загрузить ещё**, могут появиться дополнительные имена.

Steam Advance кэширует загруженные страницы рейтинга, списки друзей, связи между игроками, XP и время в играх на пять минут. Кэш хранится локально, отдельно для каждого аккаунта, и работает после перезагрузки страницы. Когда срок истекает, данные обновляются при следующем обращении. Если хранилище недоступно, кэш работает в пределах открытой страницы.

В настольном Steam слева от кнопки новостей появится **счётчик игровых дней подряд**. Наведите курсор, чтобы увидеть подсказку с отметками за последние семь дней поверх окон Steam. Жёлтое число означает, что сегодня вы уже играли. До первой игры сохраняется вчерашняя серия. Полностью пропущенный день обнуляет её.

Счётчик учитывает игры Steam, демоверсии и игровые тесты по местной дате. Если игра запущена в полночь, засчитывается новый день. Даты хранятся локально отдельно для каждого аккаунта. При загрузке плагин сверяется с последними запусками в библиотеке. Если в папке Steam есть данные только одного аккаунта, он дополнительно читает локальный журнал запусков. Старых записей может не хватать для восстановления всей серии. Эта функция доступна только в плагине Millennium.

Steam Advance добавляет **Пресеты профиля** сразу под **Менеджером витрин** в редакторе своего профиля Steam. Сохраните текущее оформление под именем, примените другой пресет или переключитесь на чистый профиль. Перед переключением сохраняется резервная копия.

Наведите курсор на **Средний процент завершённости игр** в витрине достижений, чтобы увидеть процент до сотых. Steam Advance сверяет число игр и достижений с витриной и дополняет недостающие данные из наборов достижений Steam. Если целая часть отличается, подсказка показывает оба значения. Знак ≈ означает, что данные не удалось полностью сверить.

Пресет включает имя профиля, описание, настоящее имя и регион, аватар, анимацию и рамку, избранный значок и группу, тему, фоны профиля и мини-профиля, оформление из магазина очков и доступные витрины с содержимым и порядком. Для чистого профиля используется стандартное изображение Steam и нейтральное имя «Пользователь Steam» или `Steam User`. Изменения профиля отправляются в Steam при подтверждении применения пресета.

Steam Advance выбирает русский или английский по языку Steam. Пресеты и резервные копии хранятся локально отдельно для каждого аккаунта. Для восстановления оформления нужные предметы и витрины должны оставаться доступными в Steam.

## Установка в настольный Steam

1. Установите [Millennium](https://docs.steambrew.app/users/getting-started/installation) версии 3.6 или новее.
2. Полностью закройте Steam. Скопируйте `steam-advance.star` в папку плагинов Millennium:
   - Windows — `<папка Steam>\millennium\plugins\`
   - Linux — `~/.local/share/millennium/plugins/`
3. Запустите Steam. В меню **Steam → Millennium → Plugins** включите **Steam Advance**. Перезапустите Steam, если Millennium предложит это сделать.
4. Откройте **Профиль → Редактировать профиль → Пресеты профиля**. При отсутствии доступа к витринам пункт появится после последнего доступного раздела оформления.

## Установка в Chrome или Edge

1. Распакуйте ZIP-архив.
2. Откройте `chrome://extensions` или `edge://extensions` и включите режим разработчика.
3. Нажмите **Загрузить распакованное расширение** и выберите папку `browser`.
4. Войдите в Steam Community и откройте редактор своего профиля.

## English

**Account analytics** is available in the desktop Steam client. Click the number to the left of the news button for one chart of playtime, achievements, purchases and activations, and launches. Choose 7, 30 or 90 days. Use the arrows for previous periods or the calendar to select an end date. Click a metric to toggle it. Hover over a day for a per-game breakdown, or click to pin it. The left and right arrow keys move between days. Esc closes the window.

Playtime is calculated from sessions on this PC, split at local midnight. Overlapping sessions count once toward the daily total. Achievements come from the local Steam cache and include games with limited profile features. Purchases and activations use the dates games were added to your library, including gifts and free games. No payment details are read. History may be incomplete. Steam Advance saves app IDs and session times locally per account, and skips shared launch logs on multi-account installations.

Hover over **Games** on a profile to see total playtime in hours and minutes. Hover over the **level** to see exact XP. Steam Advance uses the games and badges visible to you. Sign in to Steam to access game data.

**Click the level** to open the XP leaderboard. **Global** and **Country** use [SteamSets](https://steamsets.com/leaderboards/highest-level). The country defaults to the profile's flag when available and can be changed. These rankings cover tracked profiles, with up to 100 pages of 50 entries. The data may lag behind Steam. Leaderboard queries send only the country filter and page number to SteamSets.
If SteamSets is unavailable, the plugin loads the [Steam Tracker top 2,000](https://steam-tracker.com/ranking/level) by level. The country filter then applies to this list only. Use **Show** in the XP column to request exact XP from Steam. The browser extension requires access to steamsets.com and steam-tracker.com.

**Friends** compares the profile owner with their Steam friends. Select **Include friends of friends** for a wider comparison. This tab uses Steam Community. Private lists and unavailable XP are excluded. Select **Load more** for large networks. Rankings update as profiles load. The **Steam badges** link opens the usual badges page.

Hover over **Friend of a friend** in the **Connection** column to see mutual friends by name. The list reflects the visible connections loaded so far. **Load more** can reveal additional names.

Steam Advance caches ranking pages, friends lists, connections, XP and playtime locally for five minutes per account. The cache survives page reloads. Expired data is refreshed on the next request. If local storage is unavailable, caching is limited to the current page.

In the Steam desktop client, the number to the left of the news button shows your **play streak**. Hover to see the last seven days above other Steam windows. Yellow means you have played today. Yesterday’s streak stays visible until you play again or miss a full day.

Steam games, demos and playtests count once per local calendar day. A game running across midnight counts toward both days. Dates are stored locally per account. The plugin uses last-played dates from the library and, on single-account installations, the local Steam game process log. Older days may be missing when records are incomplete. This feature requires Millennium.

Steam Advance adds **Profile Presets** beneath **Showcase Manager** in Steam’s profile editor. Save your current appearance as a named preset, apply a saved preset, or switch to a clean profile. Steam Advance saves a recovery copy before switching.

Hover over **Avg. Game Completion Rate** in an achievement showcase to see two decimal places. Steam Advance checks the game and achievement counts against the showcase and uses Steam’s achievement sets to recover missing games. If the whole percentages differ, the tooltip shows both values. The ≈ symbol marks an estimate when the counts could not be verified.

Presets include the profile name, summary, real name and location, static avatar, animation and frame, featured badge and group, theme, profile and mini-profile backgrounds, Points Shop profile bundle, and available showcases with their contents and order. The clean profile uses Steam’s default avatar image and the name `Steam User` or `Пользователь Steam`. Steam receives changes when you confirm that you want to apply a preset.

The interface follows Steam’s language and supports English and Russian. Presets and recovery copies stay in local storage, separately for each Steam account. Restoring a preset requires continued access to its Steam items and showcases.

For desktop Steam, install [Millennium](https://docs.steambrew.app/users/getting-started/installation) 3.6 or later. Exit Steam, copy `steam-advance.star` to the Millennium plugins folder listed above, and enable **Steam Advance** in **Steam → Millennium → Plugins**. Open **Profile → Edit Profile → Profile Presets**.

For Chrome or Edge, extract the ZIP, enable developer mode at `chrome://extensions` or `edge://extensions`, and choose the `browser` directory with **Load unpacked**. Sign in to Steam Community and open your profile editor.

## Сборка / Build

```sh
npm ci
npm run build
```

`dist/steam-advance.star` — Millennium. `dist/browser/` — Chrome / Edge.
