# Keepwise

**Free Up Space, Not Your Graphs**

Keepwise is a Home Assistant integration that shows how long Home Assistant keeps history and statistics, how much space that takes, and how small your database could be. Then it keeps the database at that size, without losing the graphs you care about.

> [!NOTE]
> **Early version.** Everything below works, but test it on a copy or with a fresh backup first.
>
> **[Read the handbook](https://github.com/mooonbooot/keepwise-home-assistant/blob/main/docs/handbook.md)** for a full walkthrough.

## What it does

Keepwise is one page with one **Apply** button. Set how long Home Assistant keeps its history, make exceptions where it matters, clear out what is left of old devices, and apply it all in a way that fits on your disk.

### Set how long history stays

The top of the page shows your database as a ring and three bars below "Set history retention". Drag a handle and see the new size right away.

![The top of the page: the ring shows your database, three bars set how long full detail statistics, long-term statistics and orphaned data stay](https://raw.githubusercontent.com/mooonbooot/keepwise-home-assistant/main/docs/screenshots/keepwise-history.png)

- **Set history retention:** three bars, one each for full detail (every single change), long-term statistics (one value per hour) and orphaned data (history of entities that no longer exist). Drag a handle to change how long data is kept. **Tap a handle to type your own duration**, for example 45 days. Stops go up to 5 and 10 years and forever. Long-term statistics start at 7 days and are never kept shorter than full detail: the two handles pull each other along. Keep in mind that history graphs and the logbook show full detail; further back they only have the hourly long-term values. The ring and the sizes next to the bars show right away what the database will be: a smaller size shows the old one struck through, a larger one shows how much is added.

### Exceptions and orphaned data

Not every sensor needs the same history. Give single entities or whole devices their own times, and decide which leftovers of removed devices go.

![Exceptions with their own durations for single devices or entities, and the card "Cleanup rules" for orphaned data](https://raw.githubusercontent.com/mooonbooot/keepwise-home-assistant/main/docs/screenshots/keepwise-exceptions.png)

- **Exceptions:** keep single entities or devices longer or shorter than the bars. **Add +** opens a list you can search, sort (largest first, by name, by entity ID, devices first) and filter (only entities, only devices). New exceptions start at *Global*; pick their own times in the table. Tick several rows to set the same times or remove them together.
- **Orphaned data:** switch on "Clean up" on the third bar and the card "Cleanup rules" opens with **All orphaned data** switched on. You can also keep entities that still had data in the last 30 days or appear on a dashboard. The total shows how many go. "View and pick" lists every entity to pick single ones. Data used by the Energy dashboard is never offered. Entities you deliberately keep are remembered.

### Apply the way that fits

Before anything is deleted, Keepwise checks the free space on your disk: for a backup, for shrinking the file, and for the history that grows when you keep more.

![Apply your changes: the simple view offers ready-made ways, the advanced view shows your whole disk](https://raw.githubusercontent.com/mooonbooot/keepwise-home-assistant/main/docs/screenshots/keepwise-apply.png)

- **The bar at the bottom** answers one question: how do you want to apply your new settings? It only offers ways that fit on your disk, as cards: for example "Back up database" or "Back up database, Shrink database", each with the free space afterwards. Only if a backup and a shrink do not fit together, it also offers ways that lose something: without a backup, or deleting all old backups. Nothing happens until you press **Apply** and **Start now**.
- **Advanced** (button in the bar; back to the simple view in the ⋯ menu) shows your whole disk to scale: the rest, old backups, the new backup, the database, its empty part and the room a shrink needs for a moment. Switch **Delete old backups** (pick which ones), **Database backup first** (on this disk or on another disk) and **Shrink database** yourself. If something does not fit, the part that sticks out is red and a suggestion such as "Delete 6 GB to fit" fixes it with one click.
- **The window after Apply** lists the steps in the order they run: delete old backups, back up, change history and delete orphaned data, shrink. They tick off one by one. You can close the window; it keeps running and the bar shows the current step. If a step fails, everything after it is skipped; if the backup fails, nothing is deleted. Without a backup, the list ends with a warning you have to tick before the orange button starts.

### And also

- **Clean up every night** (04:30, switch at the top right, next to how the last night went): applies your settings. As soon as anything differs from Home Assistant's defaults (10 days of full detail, long-term forever, no exceptions), it is required and stays on. At night Keepwise only deletes; the file is shrunk only when you choose it with Apply. The ⋯ menu also has "Discard changes" and "Set to Home Assistant defaults" (takes effect with Apply).
- **Scanning:** while Keepwise scans the database (on the first start or with "Scan again"), the page shows the progress and some cards about where the data comes from. Home Assistant sends a notification when the scan is done. The ⋯ menu has the database details, "Scan again", the documentation and the version.
- Follows Home Assistant's light and dark theme and works on phones. Keepwise adds its own icon to the sidebar.

The panel is in English. A German version follows.

## Handbook

The [handbook](https://github.com/mooonbooot/keepwise-home-assistant/blob/main/docs/handbook.md) explains everything in detail: how Home Assistant stores history, every part of the page, what happens after Apply, how to free up disk space, the nightly cleanup and how Keepwise works inside.

## Privacy

Keepwise runs completely locally. It sends nothing anywhere: no telemetry, no error reports.

## Installation

### Via the Marketplace (custom repository)

1. In Home Assistant, open the **Marketplace** → menu (⋮) → **Custom repositories**.
2. Add `https://github.com/mooonbooot/keepwise-home-assistant` with type **Integration**.
3. Search for **Keepwise**, download it and restart Home Assistant.
4. Go to **Settings → Devices & services → Add integration** and add **Keepwise**.

Keepwise then appears in the sidebar (admins only). The first scan starts once Home Assistant has finished starting. The panel shows the progress and the remaining time. You can close the page meanwhile: the scan runs in Home Assistant, which sends a notification when it is done.

### Manual

Copy `custom_components/keepwise` into the `custom_components` folder of your Home Assistant configuration, restart Home Assistant and add the integration as above.

## Requirements

- Home Assistant with the built-in SQLite database (MariaDB and PostgreSQL are not supported yet).

## Feedback

Found a problem or have an idea? [Open an issue](https://github.com/mooonbooot/keepwise-home-assistant/issues/new/choose). For problems, please attach the diagnostics file: **Settings → Devices & services → Keepwise → ⋮ → Download diagnostics**. It contains settings and sizes, no entity names.

## Translations

All texts live in [`translations/keepwise.csv`](translations/keepwise.csv) (one row per text, one column per language). After a change, run:

```bash
python3 tools/build_translations.py
```

## Development

```bash
python -m pytest            # integration and analysis tests (needs pytest-homeassistant-custom-component)
node --test tests/js/*.test.mjs   # panel helper tests
```

## Credits

Keepwise started as a fork of [GUI Recorder](https://github.com/martinandersen84/gui-recorder) (copyright ideaalab), released under the MIT License. Thank you!

## License

MIT, see [LICENSE](LICENSE).
