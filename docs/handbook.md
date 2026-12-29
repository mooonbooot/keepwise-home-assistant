# Keepwise handbook

**Keep the sensor data that matters. Clear out the rest.**

Your database is 10 GB. Most of it is a smart plug.

Every time a sensor or switch changes, Home Assistant saves the new value. That’s what your graphs are made of. It keeps every single reading for 10 days. Alongside, it boils the numbers down to one summary per hour as long-term statistics. Those stay. You can change the 10 days, but only for everything at once. Ask for a year of heat pump, and you get a year of smart plug too. That’s how 10 GB becomes 300.

Keepwise is a Home Assistant integration that adds the missing parts:

- **A global limit for full detail statistics.** 10 days, 45 days, a year.
- **A global limit for long-term statistics.** Forever is optional.
- **Individual limits per device or entity.** Two years for the heat pump, three days for the plug.
- **A memory for lights, switches and windows.** Home Assistant forgets them after 10 days. Keepwise keeps them as long as you like.
- **A cleanup for orphaned data.** The device is gone. Now its data is too.
- **A smaller database file.** Actually smaller, not just emptier.
- **Peace of mind.** Set it once. Keepwise cleans up every night.

![The whole Keepwise page: shorter global limits, three exceptions, cleanup, and the advanced view with a backup that doesn’t fit on the disk](images/handbook-overview.jpg)

## Contents

- [How Home Assistant stores your sensor data](#how-home-assistant-stores-your-sensor-data)
- [What Keepwise does for you](#what-keepwise-does-for-you)
  - [Database size and global limits](#database-size-and-global-limits)
  - [Exceptions per device or entity](#exceptions-per-device-or-entity)
  - [Clean up orphaned data](#clean-up-orphaned-data)
- [Apply your changes](#apply-your-changes)
  - [Simple or advanced view](#simple-or-advanced-view)
  - [What happens after you click Apply](#what-happens-after-you-click-apply)
  - [Free up disk space](#free-up-disk-space)
  - [Clean up every night](#clean-up-every-night)
- [More options](#more-options)
- [Install Keepwise](#install-keepwise)
- [Privacy](#privacy)
- [Technical reference](#technical-reference)

## How Home Assistant stores your sensor data

Picture a drawer full of shopping receipts. Every receipt lists every little thing, right down to the chewing gum. Keep them all and the drawer stops closing. So every evening, you write the totals in your household budget book. And the old receipts can go.

Now you can see exactly what you bought yesterday and still compare it with the whole year. And the drawer closes.

Home Assistant does the same. It keeps every change of every value for 10 days. Alongside, it writes a summary every hour: the average, the lowest and the highest value. After 10 days, the details go and the summary stays.

**For example:** Yesterday at 2:07 pm, somebody opened a window. The temperature graph shows the dip, to the minute. January three years ago? The minute is gone. But you can still see whether it was colder than this one.

### Full detail vs. long-term statistics

|  | Full detail statistics | Long-term statistics |
| --- | --- | --- |
| What is saved? | Every change of every sensor and switch, with its exact time | One summary per hour: average, lowest and highest value. Meters get a reading and a running total instead |
| For which entities? | All of them: sensors, switches, lights, windows | Only sensors with numbers and a `state_class`. A light switch gets no summary |
| When? | The moment something changes | Every hour, from day one. Not just after 10 days |
| For how long? | 10 days, then Home Assistant deletes it | Forever |
| Best for | The last hours and days, and finding out what went wrong | Months and years. Even long graphs load quickly |
| The catch | Some devices report every few seconds. That adds up fast | Look at a single day and the curve turns into a staircase |
| One busy smart plug, 10 days | About 50 MB | Less than 1 MB |
| One busy smart plug, 1 year | **About 2 GB** | About 5 MB |
| Database table | `states` | `statistics` |
| Setting in Home Assistant | `purge_keep_days` | None |

### Orphaned data: leftovers from devices you removed

The device is gone. Its data didn’t get the memo.

- **Full detail statistics:** Deleted after 10 days, like all other full detail data.
- **Long-term statistics:** They stay forever, unless you delete them by hand.

### What Home Assistant does by itself

Every night at 4:12 am, Home Assistant deletes all full detail data older than 10 days. The long-term statistics stay. Your part of the job: sleep.

### The problem

For many homes, this is great. Nothing to set up, nothing to worry about.

But the 10 days apply to every device. What if you want to keep one of them for longer? Then you have to raise the limit for all of them. And your database explodes.

And some things are gone completely after 10 days. Lights, switches and window contacts have no long-term statistics, so nothing is left of them. Was the window open on the night of the storm? No idea.

**For example:** The average Home Assistant has [about 430 entities](https://analytics.home-assistant.io/). Say each of them changes every two minutes. That adds about 1.6 GB. Every month. Keep it all for a year, and you’re at 19 GB. All because you wanted to know more about your heat pump.

That’s where Keepwise comes in.

## What Keepwise does for you

Remember the drawer full of shopping receipts? Smart people don’t treat them all the same. The one from the bakery goes straight in the bin. The one for the washing machine stays until the warranty runs out.

Keepwise does that with your sensor data. You decide what’s a bakery receipt and what’s a washing machine. Keepwise does the tidying.

### Database size and global limits

The ring shows you how big your database is and what’s in it:

| Color | Meaning |
| --- | --- |
| Blue | **Full detail statistics:** every value your sensors and switches have delivered |
| Pink | **Long-term statistics:** one summary per hour for sensors with numbers, with the average, lowest and highest value |
| Yellow | **Orphaned data:** old data from devices and entities you’ve deleted |
| Gray | **Free space:** room inside the database file that’s left over after deleting. New data fills it first, so it comes back after every nightly cleanup |

#### Set global statistics limits

These limits apply to everything. Make them longer or shorter, so they fit most of your devices. The odd ones out get an exception later.

- **Full detail statistics:** The default is 10 days. Drag the handle, or tap it to type an exact duration, such as 45 days.
- **Long-term statistics:** The default is Forever. That’s usually fine, because they only need a few megabytes a month. If you do shorten them, the minimum is 7 days, and never less than full detail.
- **Orphaned data:** Got leftovers in your database? Turn on **Clean up**. Then you can choose further down what gets deleted.

The number next to each bar is the space it needs. Move the handle, and the number moves too. If you keep more, it’s an estimate. Keepwise is good, but it can’t see the future.

### Exceptions per device or entity

An exception replaces the global limit for one device or entity. Use it to keep important data longer, or to cut the biggest space hogs shorter.

![The Exceptions table: a heat pump with longer full detail, a smart plug with shorter full detail and a washing machine plug with shorter long-term statistics](images/handbook-exceptions.jpg)

1. **Add +:** Search, tick, add. The largest come first.
2. **Duration:** Starts as **Global**. Click to change it, separately for full detail and long-term.
3. **Size:** Now, and after the change.
4. **Checkboxes:** Change or remove several exceptions at once.

**No long-term statistics?** Lights, switches and window contacts don’t have any. To keep their data for longer than 10 days, add an exception and set a longer **Full detail** duration. They rarely change, so this usually takes very little space.

### Clean up orphaned data

By default, the cleanup deletes all orphaned data, except what the Energy dashboard uses.

![The Clean up switch and the card Cleanup rules](images/handbook-orphaned.jpg)

1. **Clean up:** Turns the cleanup on and opens the card “Cleanup rules”.
2. **Keep if newer than 30 days:** Keeps entities that still had data in the last 30 days.
3. **Keep if on a dashboard:** Keeps entities you still show somewhere.
4. **View and pick:** Add or remove single entities.

**Important:** Shortening long-term statistics does delete Energy dashboard data, because the dashboard is built on them. Add an exception for those devices first.

## Apply your changes

Nothing is deleted until you click **Apply** and then **Start now**.

### Simple or advanced view

The simple view offers ready-made cards. It only shows what fits on your disk. Pick one and click **Apply**.

![The simple view with two cards: back up the database, or back it up and shrink it](images/handbook-simple-view.jpg)

Click **Advanced** to choose every step yourself.

![The advanced view: the plan needs 3.8 GB more than the disk has, and Keepwise suggests three fixes](images/handbook-advanced-view.jpg)

1. **Disk chart:** Your whole disk, now and afterwards. Red means it doesn’t fit. Click the suggested fix, such as “Delete 3.8 GB to fit”.
2. **Delete old backups:** Only deletes the copies on this disk. Old backups still contain the data you delete from the database.
3. **Database backup first:** Needs about half the size of the database. Your regular backups only include the database if history is selected.
4. **Shrink database:** Deleting only frees space inside the file. Shrinking gives it back to your disk. It temporarily needs up to twice the size of the remaining data.

### What happens after you click Apply

![The window What happens next with six steps](images/handbook-window-ask.jpg)

1. **Steps:** Everything Keepwise will do, in this order. Deleting old backups and restarting only show up if they’re needed.
2. **Fast delete or Normal:** See below.
3. **Start now:** Without a backup, you have to confirm a warning first.

![The same window while Keepwise is deleting: step 5 of 6, 42 percent done](images/handbook-window-run.jpg)

4. **Progress:** Current step, percentage, time left and how much is deleted.
5. **Details:** All steps and a live log.

- **If a step fails,** all later steps are skipped. If the backup fails, nothing is deleted from the database.
- **While it runs,** you can close the window and use Home Assistant. Just don’t restart it. A notification tells you when it’s done.
- **Restart** only if the longest full detail duration has changed, exceptions included. The window then shows a button for it. If it got longer, restart soon. Until then, Home Assistant deletes by the old value.

#### Normal delete or fast delete?

|  | Normal delete | Fast delete |
| --- | --- | --- |
| Method | Home Assistant’s own tools | Keepwise’s own method |
| Speed | Very slow | Much faster |
| Tested | Well | Less. Back up first |

The choice only affects full detail data. Long-term statistics are always deleted the same way. The nightly cleanup always uses normal delete.

### Free up disk space

1. Turn on **Clean up** for orphaned data.
2. Not enough? Add exceptions for what you want to keep, then shorten full detail statistics.
3. Click **Apply** and choose a way that includes **Shrink database**. Otherwise the file stays as big as it is until Home Assistant shrinks it, on the second Sunday of the month.

| Problem | Solution |
| --- | --- |
| No room to shrink | Delete old backups, or shorten full detail even more for now. The less data is left, the less room shrinking needs. |
| No room for a backup | In **Settings → System → Storage**, add another disk or network storage with the usage **Backup**. Then choose **Advanced → Database backup first → Another disk**. Cloud storage doesn’t help, because Home Assistant writes the backup to this disk first. |
| Nothing fits | Clean up without shrinking. The file stays the same size, but new data uses the free space inside it. |

### Clean up every night

Every night at 4:30 am, Keepwise applies your global limits and exceptions. The switch sits at the top right, above the first card. Next to it, a green check mark or a red cross shows how the last night went, with a link to the log.

- **Not included:** deleting orphaned data, shrinking the database and deleting old backups. These only run when you apply them.
- **Lock symbol:** The switch stays on as soon as your settings differ from Home Assistant’s defaults. Home Assistant can’t apply them on its own.

## More options

![The open menu](images/handbook-menu.jpg)

1. **Set to Home Assistant defaults:** Resets everything. Takes effect after **Apply**.
2. **Scan again:** Measures the database again. Keepwise also does this by itself after changes.
3. **Database details:** More numbers, plus **Measure exactly**. It’s very slow, and you only need it when your disk is almost full.
4. **Last cleanup log:** What Keepwise has deleted.
5. **Look:** Dark, Light or your Home Assistant theme.

![The three looks side by side: Dark, Light and Home Assistant](images/handbook-looks.jpg)

## Install Keepwise

**You need:** Home Assistant with its default SQLite database (no MariaDB or PostgreSQL), an administrator account and a recent backup. Keepwise is an early version.

1. Open the **Marketplace**, then **⋮ → Custom repositories**.
2. Add `https://github.com/mooonbooot/keepwise-home-assistant` with type **Integration**.
3. Search for **Keepwise**, download it and restart Home Assistant.
4. Add **Keepwise** under **Settings → Devices & services → Add integration**.

**Without the Marketplace:** Copy `custom_components/keepwise` into your `custom_components` folder, restart, then continue with step 4.

The first scan starts by itself. A notification tells you when it’s done.

### Remove Keepwise

1. Choose **⋯ → Set to Home Assistant defaults** and apply. Otherwise your longest duration, such as two years, stays in place for all entities.
2. Remove the integration and restart Home Assistant.

## Privacy

Keepwise sends nothing anywhere. No telemetry, no automatic error reports. The diagnostics file you can attach to a problem report contains settings and sizes, but no entity names.

## Technical reference

- **Sizes:** Read from the file structure, read-only. Sizes per entity are estimated from the number of entries. **Measure exactly** uses SQLite’s `dbstat` and reads the whole file.
- **Full detail limits:** Home Assistant has one global value, `purge_keep_days`. Keepwise sets it to your longest duration and deletes everything shorter itself, every night.
- **Long-term limits:** Home Assistant has no setting for them. Keepwise deletes older values every night, in small batches inside the recorder.
- **Normal delete:** Uses `recorder.purge_entities` for orphaned data, and the same purge with an exact cutoff time for older data.
- **Fast delete:** Goes through the database once, using internal recorder functions. If a Home Assistant update removes them, Keepwise uses normal delete instead.
- **Orphaned data:** Only deleted if the entity is neither in the entity registry nor has a state, the Energy dashboard doesn’t use it, the calculation is at most 24 hours old, Home Assistant has finished starting and no database migration is running.
- **Backup:** A Home Assistant backup with the database, without apps or folders. It uses the password from your automatic backup settings.

### Recorder configuration file

Home Assistant reads `purge_keep_days` only from YAML, and only at startup. So Keepwise moves the `recorder:` section of `configuration.yaml` into its own file and leaves one line:

```yaml
recorder: !include keepwise_recorder.yaml
```

- All options, comments and `!secret` references stay unchanged. From then on, Keepwise only changes `purge_keep_days`.
- The original is saved as `configuration.yaml.keepwise-backup`. If Home Assistant’s configuration check fails, it is restored.
- Packages and other unusual setups are not modified. Keepwise shows you the line to add.
- If you remove Keepwise, it writes the settings back into `configuration.yaml`.

### Report a problem

[Open an issue on GitHub](https://github.com/mooonbooot/keepwise-home-assistant/issues/new/choose). For problems, attach the diagnostics file: **Settings → Devices & services → Keepwise → ⋮ → Download diagnostics**.
