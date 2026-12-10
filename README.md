# Major Alerts for WoW Forever

Fourteen addons for World of Warcraft: Forever, and a small program that installs them and keeps them up to date. One minimap button opens a menu of all of them (`/major`).

| Addon | What it does | In game |
|---|---|---|
| Major Bag Alert | Clears your bags: quest items you don't need, your cheapest junk | `/mba` |
| Major Quest Alert | Your quest item at its objective, a button that targets and marks quest mobs (and your farm's mobs while you farm), and a note when you pass a flight path you haven't learned | `/mqa` |
| Major Buff Alert | Warns before Well Fed, elixirs or your sleeping bag buff run out, and flashes when your gathering tracking is off | `/mbf` |
| Major Professional Alert | Recipe costs and profit, the cheapest way to level, buying it all at the auction house; any amount from a vendor (Alt-click its item); crafting for gold across every profession (gold in 15 minutes, only what sells well) | `/mpa` |
| Major Upgrade Alert | How much of an upgrade every item is for you, and pre-raid best in slot for every spec with a live sim of your own set: what to get, where it drops, where to go first, and an alert when one drops (off-spec too); the best, best-value and cheapest enchant for every piece you wear, simulated for every damage spec | `/mua` |
| Major Investment Alert | What's worth buying at the auction house now to sell later, and why; a portfolio that counts what you buy anywhere at the auction house and what's in your bags and bank; price graphs, also while you sell; a full view with big charts of what moves prices (resets, Faire weeks, raids), what the price history shows, and the market; a Selling tab that posts what's in your bags at the cheapest listing's price (no 1c undercut needed) and asks first when someone's is cheaper than the price it would post at, shows who has undercut or matched your auctions (at the same price the newest sells first), a Keep posted button that reposts what sold, got undercut or was matched after you, a click at a time, without chasing price dumps (all in front: a click checks again), and every cancel on its own button above it, what's far behind first; the auction price on every item tooltip, with what the stack in your bags is worth - and in orange when a vendor pays more; how many sell a day at your auction house on every item's tooltip | `/mia` |
| Major Blacklist Alert | A blacklist shared by everyone with the addon, so you're warned before you group; blacklist anyone you played with, or everyone who left your group, in one click | `/mbl` |
| Major Attune Alert | Which dungeons and raids you're not attuned to, with an arrow to follow | `/maa` |
| Major Mob Alert | In dungeons: who to kill first and why, and one key that marks the pull | `/mma` |
| Major Fish Alert | One key fishes for you (gear, the lure and fishing food the water needs, cast, reel in); a fishing atlas of every water's catches and gold an hour, marked on your map; what you're catching, gold an hour, how fast your skill climbs, where and when every fish bites, and a big alert before and as the Sunday fishing contest starts | `/mfa` |
| Major Farm Alert | Where to farm for gold: the best farms for you at today's prices on your map, quiet ones and ones where another layer pays, and what you really make there | `/mfarm` |
| Major Mail Alert | Mail to your own characters in one click: tick an item, several, everything of a kind or worth under an amount, to one character or each to whoever uses it (herbs to your alchemist, ore to your blacksmith) - one click of Send sends as many mails as it takes; keep some back; gold to your alts; item tooltips show what your alts hold; a warning before mail runs out in an alt's mailbox | `/mmail` |
| Major Portal Alert | Need a portal? One click finds the level 60 mages where you are; in a city, mages selling portals in trade chat show up by themselves, cheapest first; each click opens your whisper to the next with your message already written, and answers come back green with an Invite button | `/mportal` |
| Major Cooking Alert | Gold from cooking, beside the game's cooking window when you open it (click a food for its recipe there): every food by what it makes you in 15 minutes (the time one Iron Oven lasts) after the auction house's cut, with your Master Chef extra results and your own cooking pace; how many of each sell a day at your auction house (downloaded by this updater once you pick your realm type, or measured from your own scans); the foods raiders buy before a raid; type how many cooks and Add puts their materials on your shopping list, priced as you'd really buy that many; and an alert when your Iron Oven is ready again | `/mcook` |

## Install (Windows)

1. Download **[MajorAlertsUpdater.exe](https://github.com/dani-salman/major-alerts-downloads/releases/latest/download/MajorAlertsUpdater.exe)**.
2. Open it. Windows will probably show "Windows protected your PC", because the program is new and isn't signed by a company. Click **More info**, then **Run anyway**.
3. Click **Install**. It finds your WoW Forever folder by itself. If it can't, click **Change...** and pick your World of Warcraft folder.
4. Start WoW Forever. On the character screen, click **AddOns** and check the Major addons are ticked. If they're greyed out, tick "Load out of date AddOns".

Leave **Keep my addons up to date automatically** ticked and that's the last time you do anything. About once an hour it checks for a new version and installs it, with one small notification when an update has gone in. If WoW is open at the time, type `/reload` in game to load it.

The program keeps itself up to date too, from version 1.7.0: when a newer one is on this page, its copy replaces itself with it (only if the download matches the checksum published with it). If you installed before 1.7.0, download and open the program once more so it can take over from there.

## What it touches on your PC

- The `Major...` folders in `World of Warcraft\_forever_\Interface\AddOns`. Nothing else in there, and never your saved settings.
- Major Cooking Alert's saved settings are read, never changed: once you pick your realm type in its window, they name your auction house (for example "EU, Normal realms, Horde") and the foods and their materials. It downloads those items' sales at that auction house from [auctionhouse.tk.gg](https://auctionhouse.tk.gg) (built from Blizzard's hourly auction house data) into `MajorCookingAlert\SalesData.lua`. Nothing about you is sent.
- Major Investment Alert's saved settings are read too, never changed: whether it wants "sells a day", and the item numbers of what you list. It downloads one overview of that auction house from the same site - what sold of everything in the last day - keeps a day's numbers at a time for a week, and writes "sells a day" for every item that's been at that auction house into `MajorInvestmentAlert\SalesDay.lua`, with its prices (the cheapest listed, the middle of what's listed, and the game's own vendor price) for Major Professional Alert's crafting for gold and its From vendors view. For what you list it also downloads each item's own record once a day (only items that have been at that auction house), so their "sells a day" is the average of the last 7 full days from the first run.
- Its own folder, `%LOCALAPPDATA%\MajorAlertsUpdater` (a copy of the program, a small settings file, a log and the last sales numbers).
- One Windows scheduled task called "Major Alerts Updater", and a Start menu shortcut with the same name.

It doesn't need administrator rights, and it only ever downloads from this page and, for Major Cooking Alert and Major Investment Alert, the sales site above.

## Turning it off

Open **Major Alerts Updater** from the Start menu and untick **Keep my addons up to date automatically**. That removes the scheduled task. To remove every trace, also delete the folder above and the Start menu shortcut.

The addons themselves stay until you delete their folders, or untick them in the game's AddOns list.

## Without the program (or on a Mac)

Download **[MajorAlerts.zip](https://github.com/dani-salman/major-alerts-downloads/releases/latest/download/MajorAlerts.zip)** and unzip its `Major...` folders into `World of Warcraft/_forever_/Interface/AddOns`. The zip also has a README with everything each addon does. You'll need to do this again for each update.

## If something goes wrong

- **"WoW Forever wasn't found":** click **Change...** and pick the World of Warcraft folder Battle.net installed the game into (it has a `_forever_` folder inside).
- **"Couldn't check for updates":** check your internet connection and click **Try again**.
- **The addons don't show in game:** close WoW completely and start it again.
- Anything else: send the file `%LOCALAPPDATA%\MajorAlertsUpdater\updater.log` to whoever gave you this link.
