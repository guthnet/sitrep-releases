# Sitrep

A raid assistant for Tarkov: your tasks, hideout and the items to keep, kept up to date from the game's log files.

Sitrep only reads the game's log files, with sharing that never blocks the game. It never touches game memory, network traffic or game files. TarkovTracker.org sync is optional.

![Home](screenshots/home.png)

## Features

### Updates itself while you play

Sitrep watches the game's log files. Tasks you start, finish or fail, the map you load into, and when a raid starts or ends all show up without you touching anything. PvP and PvE are kept apart, and every change can be undone.

### Tasks

Every task by trader. Each one shows its objectives (tick them off or count them up), what it needs and what it unlocks. Finishing a task also finishes the ones before it.

![Tasks](screenshots/tasks.png)

Turn the map on to see a task's objectives pinned on the map.

![Task on the map](screenshots/tasks-map.png)

The planner puts every open objective on a map at once, and counts them per map, so you can pick the raid that gets the most done.

![Map planner](screenshots/planner.png)

### Hideout

Every station, with its in-game icon and level. Pick one to see what each level needs: items with counts from your stash, and which stations or skills come first.

![Hideout](screenshots/hideout.png)

### Maps

Every map, with place names. Drag to move, scroll to zoom. Buildings with floors, like Interchange's mall, show each floor on its own.

![Interchange](screenshots/maps.png)

![Interchange, 2nd floor](screenshots/maps-floor.png)

### Stash

Every item a task or hideout level still needs, how many, and whether it must be found in raid. Pick one to see exactly what it's for. Keep your counts here and the rest of the app uses them.

![Stash](screenshots/stash.png)

### Raid

Opened from the button in the top bar. It follows the map you load into and lists only what matters there: open objectives, and what to bring to plant, mark or unlock. It can pop out into a small always-on-top window for a second monitor.

When the raid ends, it asks "Found anything?" and lists the items you still need, with a + to count each one you found in raid.

![Found anything?](screenshots/raid-found.png)

### Collector

Every item the Collector task takes, against the same stash counts, so you know what's still missing.

![Collector](screenshots/collector.png)

### Prestige

New Beginning's objectives for each prestige level, with ticks and counts. There's also a guide to every figurine: which hand-ins take it and where it spawns, by map, from the wiki. Search by name or by place ("dorms", "D-2", "Killa").

![Prestige](screenshots/prestige.png)

## Install

1. Download **GuthNet.Sitrep-win-Setup.exe** from the [latest release](https://github.com/guthnet/sitrep-releases/releases/latest).
2. Run it. If Windows says *"Windows protected your PC"*, click **More info → Run anyway**. Sitrep isn't officially code-signed.
3. Sitrep will launch after installation. You can launch it from **Start → GuthNet → Sitrep**.

Needs Windows 10 or 11 (64-bit). Sitrep finds the game folder through the launcher or Steam; if it can't, choose it in **Settings → Game folder**.

## Portable

Download **GuthNet.Sitrep-win-Portable.zip**, unzip it anywhere and run **Sitrep.exe**.

## Uninstall

**Settings → Apps → Installed apps**, find **Sitrep**, click **Uninstall**.
