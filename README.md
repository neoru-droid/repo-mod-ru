# R.E.P.O. - Taxman Collector Terminal & Cheat Table [EN / RU]

In-game mod menu (`F1` / gamepad `L3 + R3`, works standalone or alongside BepInEx 5 and r2modman / Gale) and clean bilingual Cheat Engine table (`.CT`) for **R.E.P.O.** (`v0.5.4`), designed for solo runs and private lobbies with friends.

[Русский ↓](#user-content-ru)

## Download

- **Video Demo, Screenshots & Mod Menu:** [neoru-droid.com/en/games/repo/](https://neoru-droid.com/en/games/repo/)
- **Mod Menu v1.0.2 (ZIP):** [Download REPO-TaxmanTerminal-v1.0.2.zip](https://github.com/neoru-droid/repo-mod-ru/releases/download/v1.0.2/REPO-TaxmanTerminal-v1.0.2.zip) · [All files on GitHub Releases](https://github.com/neoru-droid/repo-mod-ru/releases/latest)
- **Free Cheat Engine Table (`.CT` v1.0.1, +17 reversible scripts, EN + RU):** [REPO_CT_RU_EN_v1.0.1.zip](https://github.com/neoru-droid/repo-mod-ru/releases/download/v1.0.2/REPO_CT_RU_EN_v1.0.1.zip)
- **Demo Video, Screenshots & Install Guide:** [neoru-droid.com/en/games/repo/](https://neoru-droid.com/en/games/repo/) · [Boosty](https://boosty.to/cd_tixo/posts/91a9d58a-f87f-4143-af67-0b285eda7d95)

## What's Inside

### Cheat Engine Table (`.CT` v1.0.1, Free)
- **Player & Survival:** God Mode, Restore Full Health, Infinite Stamina, Infinite Jumps, Sprint & Move Speed (`x1.8`), No Tumble & No Grab Overcharge.
- **Grab, Valuables & Gear:** Super Grab Range (`20m`) & Strength (`x12`), Unbreakable Valuables, Double Held Valuable (`$ x2`), Infinite Batteries & Drone Charges, No Gun Spread / Recoil / Cooldown.
- **Raid, Shop, Enemies & Camera:** Shop Discount (`~1K`), Add `+$50K` Truck Money, Lower Extraction Quota to `$1K`, Freeze Enemy AI & Easy Monster Grab, One-Hit Kill Enemies, Bright Flashlight & No Camera Shake.

### In-Game Mod Menu: Taxman Collector Terminal v1.0.2
- **Live C.A.R.T. Radar & 3D World ESP (`F2`):** real-time rotating phosphor radar + 3D markers for valuables with `$` prices, monsters with names & HP, extraction points, carts, and lobby teammates.
- **3D Icon Spawner (`EN / RU` search):** spawn weapons, drones, upgrades, health packs, carts, and floor valuables directly from the game's item database with native 3D icons.
- **Private Lobby Crew Panel & 13 Upgrades:** inspect teammates' HP/status, heal or revive dead heads in 1 click, teleport to friends/truck/extraction, and grant any of the 13 networked upgrades to yourself or the whole crew.
- **Monster Director & Loot Delivery:** freeze, banish, eliminate, or spawn monsters for fun in private lobbies, pull nearby valuables cleanly to your C.A.R.T., and create offline save backups in 1 click.
- **BepInEx 5 & r2modman / Gale Support:** works standalone via `version.dll` or together with BepInEx mods via the bundled `RepoTerminal.BepInEx.dll` plugin.
- **Fair-Play Lobby Guard:** host and combat cheats lock automatically in public matchmaking lobbies so only private co-op and solo runs are affected.

## Installation

### Cheat Engine Table (`.CT`)
1. Launch **R.E.P.O.** and open `REPO_EN_v1.0.1.CT` (or `REPO_RU_v1.0.1.CT`) in Cheat Engine 7.5+.
2. Attach to `REPO.exe` and enable the options you need one by one (do not use `Ctrl+A`).

### In-Game Mod Menu (Windows)
1. **Standalone or over manual BepInEx in the game root:** extract the archive contents (`version.dll`, `RepoTerminal/`, and `BepInEx/plugins/RepoTerminal/`) next to `REPO.exe`. When BepInEx is present, `RepoTerminal.BepInEx.dll` loads through `Chainloader` and `version.dll` stays passive.
2. **With `r2modman` / Gale (without `version.dll`):** remove any old `version.dll` from the game folder (if left from v1.0.1), then copy `BepInEx/plugins/RepoTerminal/RepoTerminal.BepInEx.dll` and `RepoTerminal/RepoTerminal.dll` into `BepInEx/plugins/RepoTerminal/` of your active profile.
3. Launch the game and press `F1` (or `L3 + R3` on gamepad) to open the terminal.
4. To remove, delete the extracted files from the game folder or mod manager profile.

### Steam Deck / Linux (Proton)
1. Run `./install-steamdeck.sh` or copy `version.dll`, `RepoTerminal`, and `BepInEx/plugins/RepoTerminal` into the game folder.
2. Add to Steam Launch Options:
   ```bash
   WINEDLLOVERRIDES="version=n,b" %command%
   ```

---

<a id="ru"></a>

# R.E.P.O. - Служебный терминал Налоговика и таблица .CT [EN / RU]

Внутриигровое мод-меню (`F1` / геймпад `L3 + R3`, работает автономно или одновременно с BepInEx 5 и r2modman / Gale) и двуязычная таблица для Cheat Engine (`.CT`) для **R.E.P.O.** (`v0.5.4`). Сделано под соло-рейды и приватные лобби с друзьями.

## Скачать
- **[Скачать мод-меню v1.0.2 (ZIP)](https://github.com/neoru-droid/repo-mod-ru/releases/download/v1.0.2/REPO-TaxmanTerminal-v1.0.2.zip)** · [Таблица .CT v1.0.1 и другие файлы на GitHub Releases](https://github.com/neoru-droid/repo-mod-ru/releases/latest)
- **[Страница игры с видео-демо и установкой](https://neoru-droid.com/games/repo/)** · **[Пост на Boosty](https://boosty.to/cd_tixo/posts/91a9d58a-f87f-4143-af67-0b285eda7d95)**
- **Обновления и поддержка:** обновления под патчи и другие моды выходят на витрине, поддержать разработку можно добровольно на [Boosty](https://boosty.to/cd_tixo)

## Возможности

### Таблица `.CT` v1.0.1 (бесплатно)
- **Игрок и выживание:** бессмертие, полное восстановление здоровья, бесконечная выносливость, бесконечные прыжки, ускоренный бег (`x1.8`), без падений и перегрузки захвата.
- **Захват, ценности и снаряжение:** супер-захват (`20м`, сила `x12`), неубиваемые ценности, удвоение цены схваченной ценности (`$ x2`), бесконечные батареи и дроны, оружие без разброса, отдачи и задержки.
- **Рейд, магазин и монстры:** скидка в магазине (`~1K`), `+$50K` в бюджет фургона, квота точки сбора `$1K`, заморозка монстров и лёгкий захват, монстры на 1 удар, яркий фонарик и отключение тряски камеры.

### Мод-меню «Служебный терминал Налоговика» v1.0.2
- **Живой радар Т.Л.Ж.К. и 3D-сканер поверх мира (`F2`):** круглый фосфорный радар в окне + 3D-маркеры ценностей с ценами `$`, монстров с официальными русскими именами, точек сбора, тележек и напарников.
- **Спавнер снаряжения и ценностей:** живой поиск RU / EN по базе игры с родными 3D-иконками (оружие, дроны, апгрейды, аптечки, Т.Л.Ж.К., ценности) и спавн перед собой для хоста.
- **Матрица экипажа и 13 апгрейдов:** живой статус друзей в приватном лобби, лечение и оживление голов в 1 клик, телепорт к напарнику / в фургон / к точке сбора, выдача любого из 13 сетевых апгрейдов себе или всему отряду.
- **Пульт монстров и доставка добычи:** заморозить, убрать, добить или заспавнить монстра для веселья с друзьями, притянуть ближайшие ценности к Т.Л.Ж.К., переход в магазин/следующий уровень и офлайн-бэкап сейвов в 1 клик.
- **Совместимость с BepInEx 5 и r2modman / Gale:** запускается автономно через `version.dll` или одновременно с модами BepInEx через встроенный плагин `RepoTerminal.BepInEx.dll`.
- **Защита публичных лобби:** в открытом подборе с незнакомцами хостовые и боевые функции отключаются автоматически.

## Установка

### Таблица `.CT`
1. Запустите **R.E.P.O.** и откройте `REPO_RU_v1.0.1.CT` в Cheat Engine 7.5+.
2. Подключитесь к процессу `REPO.exe` и включайте нужные пункты по одному (без `Ctrl+A`).

### Мод-меню (Windows)
1. **Автономно или поверх ручного BepInEx в папке игры:** распакуйте содержимое архива (`version.dll`, папку `RepoTerminal` и `BepInEx/plugins/RepoTerminal`) рядом с `REPO.exe`. При наличии BepInEx терминал загрузится через `Chainloader`, а `version.dll` останется в пассивном режиме.
2. **Через `r2modman` / Gale (без `version.dll`):** удалите старый `version.dll` из папки игры (если он остался от v1.0.1), затем скопируйте `BepInEx/plugins/RepoTerminal/RepoTerminal.BepInEx.dll` и `RepoTerminal/RepoTerminal.dll` в `BepInEx/plugins/RepoTerminal/` вашего активного профиля.
3. Запустите игру и нажмите `F1` (или `L3 + R3` на геймпаде), чтобы открыть терминал.
4. Удаление: уберите распакованные файлы из папки игры или профиля мод-менеджера.

### Steam Deck / Linux (Proton)
1. Запустите `./install-steamdeck.sh` или скопируйте `version.dll`, `RepoTerminal` и `BepInEx/plugins/RepoTerminal` в папку игры.
2. В параметрах запуска Steam добавьте:
   ```bash
   WINEDLLOVERRIDES="version=n,b" %command%
   ```

## Обратная связь

Нашли баг или вышел новый патч игры? Пишите в [Issues](https://github.com/neoru-droid/repo-mod-ru/issues) или в канал обновлений [Telegram @neoru_droid](https://t.me/neoru_droid).
