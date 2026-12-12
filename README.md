# R.E.P.O. - Taxman Collector Terminal & Cheat Table [EN / RU]

Standalone in-game mod menu (`F1` / gamepad `L3 + R3`, no BepInEx or MelonLoader required) and clean bilingual Cheat Engine table (`.CT`) for **R.E.P.O.** (`v0.5.4`), designed for solo runs and private lobbies with friends.

[Русский ↓](#user-content-ru)

## Download

- **Video Demo, Screenshots & Mod Menu:** [neoru-droid.github.io/en/games/repo/](https://neoru-droid.github.io/en/games/repo/)
- **Free Cheat Engine Table (`.CT` v1.0, +17 reversible scripts, EN + RU):** available right here on [GitHub Releases](https://github.com/neoru-droid/repo-mod-ru/releases/latest).
- **Taxman Collector Terminal v1.0 (In-Game Mod Menu):** watch the live demo and open Early Access on [neoru-droid.github.io/en/games/repo/](https://neoru-droid.github.io/en/games/repo/) (7-day Early Access, automatically unlocking here on GitHub Releases on day 8).

## What's Inside

### Cheat Engine Table (`.CT` v1.0, Free Day 0)
- **Player & Survival:** God Mode, Restore Full Health, Infinite Stamina, Infinite Jumps, Sprint & Move Speed (`x1.8`), No Tumble & No Grab Overcharge.
- **Grab, Valuables & Gear:** Super Grab Range (`20m`) & Strength (`x12`), Unbreakable Valuables, Double Held Valuable (`$ x2`), Infinite Batteries & Drone Charges, No Gun Spread / Recoil / Cooldown.
- **Raid, Shop, Enemies & Camera:** Shop Discount (`~1K`), Add `+$50K` Truck Money, Lower Extraction Quota to `$1K`, Freeze Enemy AI & Easy Monster Grab, One-Hit Kill Enemies, Bright Flashlight & No Camera Shake.

### In-Game Mod Menu: Taxman Collector Terminal v1.0
- **Live C.A.R.T. Radar & 3D World ESP (`F2`):** real-time rotating phosphor radar + 3D markers for valuables with `$` prices, monsters with names & HP, extraction points, carts, and lobby teammates.
- **3D Icon Spawner (`EN / RU` search):** spawn weapons, drones, upgrades, health packs, carts, and floor valuables directly from the game's item database with native 3D icons.
- **Private Lobby Crew Panel & 13 Upgrades:** inspect teammates' HP/status, heal or revive dead heads in 1 click, teleport to friends/truck/extraction, and grant any of the 13 networked upgrades to yourself or the whole crew.
- **Monster Director & Loot Delivery:** freeze, banish, eliminate, or spawn monsters for fun in private lobbies, pull nearby valuables cleanly to your C.A.R.T., and create offline save backups in 1 click.
- **Fair-Play Lobby Guard:** host and combat cheats lock automatically in public matchmaking lobbies so only private co-op and solo runs are affected.

## Installation

### Cheat Engine Table (`.CT`)
1. Launch **R.E.P.O.** and open `REPO_EN_v1.0.CT` (or `REPO_RU_v1.0.CT`) in Cheat Engine 7.5+.
2. Attach to `REPO.exe` and enable the options you need one by one (do not use `Ctrl+A`).

### In-Game Mod Menu (Windows)
1. Extract `version.dll` and the `RepoTerminal` folder into the game root (next to `REPO.exe`).
2. Launch the game and press `F1` (or `L3 + R3` on gamepad) to open the terminal.
3. To remove, delete `version.dll` and `RepoTerminal` (`winhttp.dll` remains free for BepInEx).

### Steam Deck / Linux (Proton)
1. Run `./install-steamdeck.sh` or copy `version.dll` and `RepoTerminal` into the game folder.
2. Add to Steam Launch Options:
   ```bash
   WINEDLLOVERRIDES="version=n,b" %command%
   ```

---

<a id="ru"></a>

# R.E.P.O. - Служебный терминал Налоговика и таблица .CT [EN / RU]

Автономное внутриигровое мод-меню (`F1` / геймпад `L3 + R3`, без BepInEx и MelonLoader) и двуязычная таблица для Cheat Engine (`.CT`) для **R.E.P.O.** (`v0.5.4`). Сделано под соло-рейды и приватные лобби с друзьями.

## Скачать

- **Видео-демо, скриншоты и мод-меню:** [neoru-droid.github.io/games/repo/](https://neoru-droid.github.io/games/repo/)
- **Бесплатная таблица для Cheat Engine (`.CT` v1.0, +17 обратимых скриптов, RU + EN):** доступна сразу в [GitHub Releases](https://github.com/neoru-droid/repo-mod-ru/releases/latest).
- **Внутриигровое мод-меню «Служебный терминал Налоговика» v1.0:** демо и ссылка на ранний доступ на [neoru-droid.github.io/games/repo/](https://neoru-droid.github.io/games/repo/) (7 дней раннего доступа, на 8-й день открывается бесплатно здесь в GitHub Releases).

## Возможности

### Таблица `.CT` v1.0 (бесплатная база)
- **Игрок и выживание:** бессмертие, полное восстановление здоровья, бесконечная выносливость, бесконечные прыжки, ускоренный бег (`x1.8`), без падений и перегрузки захвата.
- **Захват, ценности и снаряжение:** супер-захват (`20м`, сила `x12`), неубиваемые ценности, удвоение цены схваченной ценности (`$ x2`), бесконечные батареи и дроны, оружие без разброса, отдачи и задержки.
- **Рейд, магазин и монстры:** скидка в магазине (`~1K`), `+$50K` в бюджет фургона, квота точки сбора `$1K`, заморозка монстров и лёгкий захват, монстры на 1 удар, яркий фонарик и отключение тряски камеры.

### Мод-меню «Служебный терминал Налоговика» v1.0
- **Живой радар Т.Л.Ж.К. и 3D-сканер поверх мира (`F2`):** круглый фосфорный радар в окне + 3D-маркеры ценностей с ценами `$`, монстров с официальными русскими именами, точек сбора, тележек и напарников.
- **Спавнер снаряжения и ценностей:** живой поиск RU / EN по базе игры с родными 3D-иконками (оружие, дроны, апгрейды, аптечки, Т.Л.Ж.К., ценности) и спавн перед собой для хоста.
- **Матрица экипажа и 13 апгрейдов:** живой статус друзей в приватном лобби, лечение и оживление голов в 1 клик, телепорт к напарнику / в фургон / к точке сбора, выдача любого из 13 сетевых апгрейдов себе или всему отряду.
- **Пульт монстров и доставка добычи:** заморозить, убрать, добить или заспавнить монстра для веселья с друзьями, притянуть ближайшие ценности к Т.Л.Ж.К., переход в магазин/следующий уровень и офлайн-бэкап сейвов в 1 клик.
- **Защита публичных лобби:** в открытом подборе с незнакомцами хостовые и боевые функции отключаются автоматически.

## Установка

### Таблица `.CT`
1. Запустите **R.E.P.O.** и откройте `REPO_RU_v1.0.CT` в Cheat Engine 7.5+.
2. Подключитесь к процессу `REPO.exe` и включайте нужные пункты по одному (без `Ctrl+A`).

### Мод-меню (Windows)
1. Распакуйте `version.dll` и папку `RepoTerminal` в корень игры (рядом с `REPO.exe`).
2. Запустите игру и нажмите `F1` (или `L3 + R3` на геймпаде), чтобы открыть терминал.
3. Удаление: удалите `version.dll` и папку `RepoTerminal` (слот `winhttp.dll` остаётся свободным для BepInEx).

### Steam Deck / Linux (Proton)
1. Запустите `./install-steamdeck.sh` или скопируйте `version.dll` и `RepoTerminal` в папку игры.
2. В параметрах запуска Steam добавьте:
   ```bash
   WINEDLLOVERRIDES="version=n,b" %command%
   ```

## Обратная связь

Нашли баг или вышел новый патч игры? Пишите в [Issues](https://github.com/neoru-droid/repo-mod-ru/issues) или в канал обновлений [Telegram @neoru_droid](https://t.me/neoru_droid).
