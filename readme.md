# Sitrep

A raid assistant for EFT: your tasks, hideout and the items to keep, plus every item in the game, kept up to date from the game's log files.

Sitrep only reads the game's log files, with sharing that never blocks the game. It never touches game memory, network traffic or game files. TarkovTracker.org sync is optional.

![Home](screenshots/home.png)

## Features

### Updates itself while you play

Sitrep watches the game's log files. Tasks you start, finish or fail, the map you load into, and when a raid starts or ends all show up without you touching anything, each with a notice you can undo. PvP and PvE are kept apart.

### Home

One screen for where you stand: your profile, a quick item look-up, the tasks you moved last, where to raid next, hideout and stash progress, the Collector, prestige, and each trader's loyalty level. Every tile opens its own screen.

### Stash

Every item a task or hideout level still needs, how many, and whether it must be found in raid. Pick one to see exactly what it's for. Keep your counts here and the rest of the app uses them.

![Stash](screenshots/stash.png)

### Hideout

Every station, with its in-game icon and level. Pick one to see what each level needs: items with counts from your stash, and which stations or skills come first.

![Hideout](screenshots/hideout.png)

### Tasks

Every task by trader. Each one shows its objectives (tick them off or count them up), the wiki's guide, what it needs and what it unlocks. Finishing a task also finishes the ones before it.

![Tasks](screenshots/tasks.png)

Turn the map on to see a task's objectives pinned on the map.

![Task on the map](screenshots/tasks-map.png)

The planner puts every open objective on a map at once, and counts them per map, so you can pick the raid that gets the most done.

![Map planner](screenshots/planner.png)

### Collector

Every item the Collector task takes, against the same stash counts, so you know what's still missing.

![Collector](screenshots/collector.png)

### Prestige

New Beginning's objectives for each prestige level, with ticks and counts. There's also a guide to every figurine: which hand-ins take it and where it spawns, by map, from the wiki. Search by name or by place ("dorms", "D-2", "Killa"), and filter by category and map.

![Prestige](screenshots/prestige.png)

### Maps

Every map, with place names. Drag to move, scroll to zoom. Buildings with floors, like Interchange's mall, show each floor on its own.

![Interchange](screenshots/maps.png)

![Interchange, 2nd floor](screenshots/maps-floor.png)

### Tardex

Every item in the game. Search, browse by category and sort by value. An item's page shows its prices and the best trader to sell to, what tasks and hideout levels need it, and where to find it: the containers it turns up in, spots by map, bosses that usually carry it and tasks that reward it. Keys show what they unlock and what's behind the door.

![Tardex](screenshots/tardex.png)

Crafts and barters show both ways: how to make or trade for the item, and what it goes into. Hover a picture for its name; click it to open that item.

![Crafts and barters](screenshots/tardex-crafts.png)

Alt+click (or Ctrl+right-click) any item anywhere in Sitrep to slide out its Tardex page over the screen you're on. Click off it to put it away.

![Tardex slide-out](screenshots/tardex-peek.png)

### Raid

Opened from the reticle in the top bar. It follows the map you load into and lists only what matters there: open objectives, and what to bring to plant, mark or unlock. It can pop out into a small always-on-top window for a second monitor.

When the raid ends, it asks "Found anything?" and lists the items you still need, with a + to count each one you found in raid.

![Found anything?](screenshots/raid-found.png)

### Settings and release notes

Profiles for PvP, PvE and seasons, themes, game data and game log options, and TarkovTracker sync. After an update, What's New shows what changed; every version's notes are under **Settings → Release notes**.

![Settings](screenshots/settings.png)

## Install

1. Download **GuthNet.Sitrep-win-Setup.exe** from the [latest release](https://github.com/guthnet/sitrep-releases/releases/latest).
2. Run it. If Windows says *"Windows protected your PC"*, click **More info → Run anyway**. Sitrep isn't officially code-signed.
3. Sitrep will launch after installation. You can launch it from **Start → GuthNet → Sitrep**.

Needs Windows 10 or 11 (64-bit). Sitrep finds the game folder through the launcher or Steam; if it can't, choose it in **Settings → Game logs**.

Sitrep updates itself: when a new version is ready, a bar at the top offers to restart into it.

## Portable

Download **GuthNet.Sitrep-win-Portable.zip**, unzip it anywhere and run **Sitrep.exe**.

## Uninstall

**Settings → Apps → Installed apps**, find **Sitrep**, click **Uninstall**.

Game data from [tarkov.dev](https://tarkov.dev). Item notes, containers, key details and task guides from the EFT wiki. Not affiliated with or endorsed by Battlestate Games.
