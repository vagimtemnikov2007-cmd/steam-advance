# Steam Advance 0.2.0

[Скачать / Download v0.2.0](https://github.com/vagimtemnikov2007-cmd/steam-advance/releases/tag/v0.2.0)

В настольном Steam слева от кнопки новостей появится **счётчик игровых дней подряд**. Наведите курсор, чтобы увидеть подсказку и отметки за последние семь дней. Жёлтая кнопка означает, что сегодня вы уже играли. До первой игры сохраняется вчерашняя серия. Полностью пропущенный день обнуляет её.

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

In the Steam desktop client, the number to the left of the news button shows your **play streak**. Hover to see the last seven days. Yellow means you have played today. Yesterday’s streak stays visible until you play again or miss a full day.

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
