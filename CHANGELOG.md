# Changelog

Versions: `0.0.x` alpha, `0.x.y` and `1.x.y` beta, `2.0.0` and later release. Newest first.

## 1.0.3 (public beta)

**Fuller matches, a stronger Ninja and many fixes from your reports.** **It updates 1.0.2, 1.0.1, 1.0.0 and 0.0.14** (the one of
15 December 2026 or later) and keeps your account, your settings and your imported data: the launcher tells you when it is out.
**The host and the players must all be on 1.0.3.**

### New

- **Late players join the match that is waiting.** While a battle royale is still in its waiting room, whoever queues for the
  same mode goes into that match instead of opening another room. Two players who queue a minute apart now play together. In
  trios with «Fill» on, the newcomer takes a free seat in a team.
- **The Ninja's Blade Shift always takes you somewhere.** If the dagger hits nothing, you are moved to where it reached its
  maximum range, and from the air you fall from there. A miss no longer wastes the whole cooldown.
- **More chocobo eggs:** a match now gives one about one time in five (before, one in twelve).
- **Hosts choose who creates custom matches.** In the admin panel, «Who creates custom rooms» can be «The list only», and on the
  Players page each player gets «May create custom rooms». Everyone can still see the button, join a room with its key or an
  invitation, and play.
- **The home screen's server panel lists the matches in progress**, with the people left in each and the minutes played.

### Fixed

- **The search says when every room is full**, instead of counting the time as if a match were about to start.
- **Killed in the waiting room:** you come back in the same room, not floating above Midgar.
- **Downed in the waiting room:** you start the match on your feet, not downed and falling out of the helicopter.
- **Shots at a Machinist on the hoverboard count**: the board is drawn where it really is.
- **Poisoned Shinra boxes** no longer show «0» again and again.
- **Fewer freezes after the drop**: what a battle royale uses for the first time is now loaded with the map.
- **After turning into Cloud (Mimic)**, the damage numbers, the melee lock-on, the footsteps and the vending machines work again.
- **Watching another player** no longer stutters.
- **PC: the other players' kills** come in under the zone's timer, not over the minimap.
- **Two music items without a name** that did not play are no longer given by «everything unlocked»: the original game never
  released them.
- **Android:** the game no longer closes at the first kill flash, and the bug report's picture is no longer upside down.
- **Updating from the launcher** no longer fails with «Access is denied» when Windows holds a file for a moment.
- **Linux with older Intel graphics:** the launcher tries another way to start the game by itself, and logs more when a start fails.
- **Hosts:** the Host page no longer calls an address public when it is not (a provider's shared address or a VPN's).

### Known issues

- Android: in Exploration, a monster far from you can stand still until you get closer.
- Android: the Standard battle royale is locked.
- Android, 1v1 Blitz: one player could not move after dying twice before the round started. We could not reproduce it on PC yet:
  if it happens to you, send the bug report from the game.
- Windows may warn about the installer, because it is not signed: «More info» and «Run anyway». Download it only from our page.

## 1.0.2 (public beta)

**Android arrives**, with a Windows installer, outfit presets and one account for all your devices. **It updates 1.0.1, 1.0.0 and 0.0.14**
(the one of 15 December 2026 or later) and keeps your account, your settings and your imported data: the launcher tells you when it is
out. **The host and the players must all be on 1.0.2.**

### New

- **Android, first public version.** Blitz, Training and Exploration on your phone, with touch controls, in the same rooms as the PC players. You
  need a 64-bit phone with Android 9 or newer, about 5 GB free, and your own copy (the same `.npbk` as on the PC). A phone joins rooms and cannot open one, and the Standard battle royale stays on the PC. It is new and has
  been tried on few phones: `README-Android.txt` has the steps.
- **Your copy goes from your PC to your phone over Wi-Fi.** In the launcher, Settings › Game data › «Send to my phone»: point the phone's camera
  at the QR, or type the code in the app. Only about 4 GB of the 8 travel, and only inside your own network. You can also move the
  `.npbk` to the phone yourself, with about 12 GB free.
- **A Windows installer.** No unzipping: it creates the shortcuts and an entry in Windows' apps. **Did you play the portable version?** It brings your
  data, accounts and settings without importing again, and at the end it offers to delete the old folder. Your own copy of the game is
  never deleted. The zip is still there for whoever prefers it.
- **Outfit presets**, as you voted (option A): a new tab in the Locker with six slots. Save what you wear, give it a name and put it
  on again with one button. They stay on your device, and each server has its own.
- **The same account on several devices.** On the title, «Link a device»: one shows a code and the other types it. Once for each server.
- **A key to put the gun away: Tab.** You run at full speed again without waiting, also when you carry only one gun. Press it again to
  take the gun out. You can change the key in Settings › Controls.

### Fixed

- **The Specialty Shop slides sideways** when its cards do not fit on the screen.
- **The health bar repairs itself** if it stays on the previous life after a respawn: it could show almost no health, and potions refused to
  work because you were already healed.
- **Linux and Steam Deck: the launcher measures the free space of the folder you choose**, not of another disk.
- The import no longer shows a black window while it prepares the textures. Closing it stopped them.
- **Hosts: the launcher's firewall check is right now.** On many PCs it said that everything was allowed when Windows was still blocking your room.
- Admin panel, a player's page: the buttons no longer touch each other.

### Known issues

- Android: in Exploration, a monster far from you can stand still until you get closer.
- Android: the Standard battle royale is locked.
- Android: the copy over Wi-Fi is new and has not been tried on many networks. Guest networks and VPNs can block it.
- Windows may warn about the installer, because it is new and not signed: «More info» and «Run anyway». Download it only from our page.

## 1.0.1 (public beta)

A small update with a few fixes. **It updates 1.0.0 and 0.0.14** (the one of 15 December 2026 or later) and keeps your account, your
settings and your imported data: the launcher tells you when it is out, or use Settings › Version and updates › «Update from a
zip…». **The host and the players must all be on 1.0.1.**

### New

- **The counter at the top left shows players and bots apart**, as you voted (option C): how many players are left and, in
  blue, how many bots. In teams it goes beside the teams left. In a match without bots it looks as before, and you can turn it
  off in Settings › Graphics («Show players and bots apart»).

### Fixed

- **Defeating a player who is transformed (Cloud's summon and the like) defeats them.** They came back to their own body alive, with 290
  HP at most instead of 200.
- **Getting off the Air Gadget while you hold W no longer leaves you stuck.** You stood still until you let the key go and
  pressed it again. The same when you get on: the key you hold goes on working.
- **A rare crash in a gunfight is fixed:** the game could close while it drew the sparks of the bullets.
- **The Armory and the Garage no longer stay on «Loading» for ever.** It happened with a weapon or a vehicle whose skin was chosen while
  the server had everything unlocked, after the host went back to normal progress. The default look shows now; your choice is kept and
  comes back if you get that skin or the host unlocks everything again.
- **The launcher opens on a Windows 10 that misses its updates.** With some newer processors (AMD Ryzen 5000, Intel 11th generation, or
  later) it closed at once, without a window or a message. Installing every Windows update is still a good idea.
- **The first import takes a dragged file:** drop your `.npbk` on «Choose your copy…», or click it as before.
- The same accounts can change their look in the Locker again: it answered with a communication error.
- The wide picture of «Standard Match (local, bots only)» is no longer blocky.
- **Admin panel, Gifts:** the testers' title and banner «Alpha Phoenix» are found by their name. On 1.0.0, search for their numbers:
  171109001 and 92309001.

## 1.0.0 (public beta)

The first public version. **It updates 0.0.14** (the one of 15 December 2026 or later) and keeps your account, your settings and
your imported data: the launcher tells you when it is out, or use Settings › Version and updates › «Update from a zip…». From
0.0.13, older versions or the first 0.0.14 builds, install it in a new folder. The host and the players must all be on 1.0.0.

### Read this if you host

A server that comes from 0.0.14 changes in these points. All of them have a switch in the admin panel.

- **Custom rooms are off** until you turn them on (panel › Home, or Modes and rooms). With them off, the game hides the button.
- **The Standard battle royale, Exploration and Training are played on each player's own PC**, so they never take a battle room of
  yours. The panel brings each of them back to the server.
- **The season is the mega season**, and the shop and the events change by themselves.
- **New accounts start with the maximum of both currencies** and nothing else unlocked. The existing ones do not change by themselves:
  panel › Gifts has a ready-made gift for that.

### Added

- **The mega season**: one free pass of 200 levels with the rewards of the five original passes, without an end. The weekly challenges go
  round. The stars you had on 0.0.14 count, and what they already reach is delivered the first time you enter.
- **A shop that moves**: it follows the original's five seasons on their dates, year after year, with each one's packs and featured
  products, and the events come back on the days they had.
- **The Standard battle royale against bots**, alone and on your own PC: 15, 30, 50 or 74 bots, Normal or Hard. The first time on each
  map it prepares the bots' paths (10 to 15 minutes, once). It gives no rewards and does not count for the ranking.
- **Who is in the queue**: the lobby's panel says how many people wait, for which mode and size.
- **«Report on GitHub»**, in the game after F8 and in the launcher: a copy of the report without addresses, names or keys, and the form
  already filled in. Nothing is sent by itself.
- **H hides and shows the players' names** while you watch.
- **A title and a banner for the alpha testers**, «Alpha Phoenix», given by the host.
- **For hosts, a new admin panel**: a menu by task, a home page that says how the server is, a search that finds any setting, drawings of
  the items, and new Shop, Events, Season and Gifts pages. Also «Unlock all» for chosen players and how many battle royale and
  Blitz rooms can be open at once.

### Changed

- In a party, the modes for one player show locked, with the reason.
- The launcher does not open a second game by mistake: the second one took the keyboard and the mouse.
- The connection test from outside checks up to 16 battle ports (4 before).
- On a Mac with Riftway or CrossOver, the renderer «Auto» is Direct3D 11.
- Traditional Chinese: the package carries only translations of our own texts. Those of the original game that it never translated show
  in English again. A few new texts of this version are still in English in Chinese and Japanese.
- The web launcher runs on .NET 10. There is nothing to install.

### Fixed

Shooting:

- **Single fire reaches its full rate.** Clicks faster than the gun lost every other shot; now a click made just before the gun is ready counts.
- **Bursts are even**, and **full auto shoots after a roll** or a weapon switch if you kept the button down.

Freezes and hitches:

- **The hitch every ~7 seconds that grew during the match is gone.**
- **No more freezes of several seconds the first time something appears** (a gun on the ground, a scope, a sound): what is needed at
  that moment now loads first.
- **Summons and monsters load before they are needed**: Bahamut froze the game for more than 3 seconds.

In the match:

- **A vehicle hurts once per run-over**, not several times.
- **The Cloud Shadow's guard works**: 90 % less damage from the front.
- **Crash boxes take the original's melee damage**, so they break much sooner with a blade.

Watching:

- **Next and previous go through every team** in Duo and Trio, not only one.
- **The view no longer ends up inside the player's body** when you come back from the bird's-eye view.
- Who stays to watch shows as «in a match», not offline.

The rest:

- **Linux / Proton: keys that pressed themselves.** The launcher keeps the system's input method away from the game. Tell us if it still
  happens.
- A new account can press START (the button said «Penalty {0}»).
- The season pass has no white icons.
- A host with several maps to prepare no longer gets stuck on one of them.

### Known issues

- On one PC the game shows no mouse cursor (B117). If it happens to you, try Direct3D 11 in Settings › Advanced › Renderer and tell us.
- After jumping to a player on the other side of the map while watching, the scenery takes a few seconds to load.
- The Mac package is experimental and has not been tried in this form on a real Mac. You cannot host from a Mac yet.

## 0.0.14 (alpha)

A bug-fix release with a new launcher, a Direct3D 11 renderer, two new languages and a first, experimental package for
Mac. **It is a fresh install** in a new folder: it does not update 0.0.13, older versions or the first 0.0.14 builds,
and it does not use their accounts or imported data (they stay where they are). From here on, versions update with
the launcher's «Update from a zip…» and «Roll back» returns to the previous one. Host and friends must all be on
0.0.14.

### Updated on 2026-12-16

The packages built again with fixes from the first night. **No reinstall**: with the 0.0.14 of 15 December, use the launcher's
Settings › Version and updates › «Update from a zip…» with the new zip; your account and data stay. Both builds can play together,
but the Tonberry, the bots and the maps' preparation are fixed on the host's side.

- **Matches start while a map is being prepared** (B108): on a host with two battle ports, the second map to prepare held the
  other port, so nothing started, not even Blitz, and nobody was told. Now only the map being prepared uses a port, and
  everyone who waits for it sees the percentage.
- **A map's preparation that gets stuck no longer blocks the host for an hour** (B110): after 5 minutes without progress it is
  stopped and tried once more.
- **The camera no longer stays at the back of the head** (B111) after jumping next to a wall or a box and taking a gun.
- **A gun can always be reloaded again** (B115): after a moment of bad connection, a gun could refuse to reload for the rest of
  the match.
- **The Tonberry's special attack does damage** (B113): it only pushed you. As in the original, it leaves you with 1 health, and
  kills you when you have 10 % or less.
- **A bot killed in the waiting room plays the match** (B112): it stayed out and the match had one player less.
- **«Recover access…» is back** (B109): Settings › Game data. It is where a player types the host's one-time code when the server
  no longer knows their account.

### Rebuilt on 2026-12-15

The final 0.0.14 packages, built again with these fixes from the testers' first reports. The version is still 0.0.14,
but the first builds are not updated and cannot play with this one: install the new Windows zip in a new folder.

- **The Locker saves again** (B96): accounts made on 0.0.14 with a base look other than the first could not save any
  cosmetic («Error de comunicación», 800401). Every hair the character editor offers is now yours.
- **The waiting room waits for slow loaders** (B98): a player whose first load of the map takes a minute or more no
  longer lands straight in the countdown; the room is held (up to 60 s more) until everyone has loaded.
- **No more stuck inventory before the match** (B101): the same late load left the inventory open, skipped the style
  choice and broke the controls for the whole match. Tip: do not start the game twice; the second window steals the
  input.
- **Spectating follows the player's view** (B99): the camera now turns with the player you watch, not only their
  position.
- **Bots open doors** (B100) instead of getting stuck on them.
- **Style mastery's last level gives the style's Master outfit** (B102), as in the original, instead of 70 gil.
- **Riftway, CrossOver and Proton** (B103): the Windows zip brings its own shader compiler and uses it there; some
  shaders failed to convert with the one in the bottle.
- **Hosts, the admin panel**: item names with a search picker, players found by number or nickname, gifts to many
  players at once, the bot fill, and a check of every battle port (from here and from outside) that says how many
  matches can run at once. The launcher's connection test now tries every battle port the host announces.

### Added

- **A new launcher** on Windows (the web launcher): Play, Host, Settings and the first-run wizard in one window, the
  same options as before (firewall fix, connection wizard, maps, update from a zip, profile copies). It also runs on the
  Steam Deck under Proton. It starts clean: settings, recent rooms and profiles of older versions are not taken over.
- **The launcher tells you when a new version is out**, in Play and in Settings › «Version and updates»: what it brings,
  its size, «Update», «Later» and «Skip this version». «Update» downloads it from GitHub (cancel and resume included),
  checks it against the project's signed list and installs it with the same «Roll back» as always; never by itself, and
  never while you play or host. **It starts with the first public version (1.0.0): until then 0.0.14 stays quiet.** When
  it opens and every 12 hours the launcher asks GitHub for that public list; it sends nothing about you (GitHub sees your
  IP address), and a switch turns it off. The Mac launcher only tells you and opens the releases page.
- **Name your recent rooms** (FR5): Play › «Recent rooms» › the pencil gives a room any name you like, so a stream or a
  screenshot no longer shows its address. The name stays on your PC.
- **Direct3D 11 renderer** (Windows): the installer converts the game's shaders once (a new short phase, «shaders»),
  and Settings › Advanced › «Renderer» offers Automatic, OpenGL or Direct3D 11. Automatic picks Direct3D 11 on AMD and
  Intel integrated GPUs and keeps OpenGL elsewhere. If a Direct3D 11 session goes wrong, the launcher goes back to
  OpenGL by itself and tells you once.
- **Traditional Chinese** by our translator (the game, our in-game texts, the launcher and the server's messages),
  and **Japanese**. The Japanese texts were machine-made and **not reviewed by a native speaker**: tell us what reads
  wrong. The launcher picks your system's language; Settings changes it. A few new texts still show in English.
- **Mac (experimental)**: `OperationPhoenixDown-0.0.14-Mac.zip`, a native Mac launcher (Apple Silicon) that
  plays the Windows game through Wine with Direct3D 11 on Metal (DXMT). It needs **Riftway** or **CrossOver 25+**
  installed. Read `README-MAC.txt` in the package. Hosting a room from a Mac
  is not there yet: join a room opened on Windows.
  The **Windows package also runs on a Mac with Riftway** (https://github.com/arleckk/riftway), tested and working: the steps
  are in `README-MAC.txt` and in the Windows `README.txt`.
- **Hosts: the server admin panel** (Host › «Manage the server»): status, logs, options, restarts and drain, database
  backups with restore, map navigation, players (block with an expiry, mute, kick, access codes), notices, shops,
  events, Blitz presets and a season calendar.
- **The lobby shows who is there**: a small panel under the region says how many players are online, how many matches
  are being played (Blitz, battle royale) and how many the server can run at once.

### Changed

- **The project's names are now only «Operation Phoenix Down»**: files, saved data and the way the game and the host
  talk carry the new names and nothing of the old ones. That is why 0.0.14 is a fresh install and its players start
  new accounts.
- A recent room asks you to update only when it runs a newer version than yours.

### Fixed

- **Friends in a match show as «in a match»** (B104) instead of offline, and «hide my status» also hides there.
- **A new install always imports your copy** (B107): the launcher remembered the import of the previous folder, skipped it and the
  game stopped at «Failed to open descriptor file ../../../Game/Game.uproject». Now it looks at the folder's own data.
- **The host's server panel opens again** (B105): «Manage the server» showed a black window and «The server's live-ops»
  closed the launcher.
- **«Open my room» only opens the room** (B106); the game starts with «Enter my room» or «Play in my room».
- **DualSense over Bluetooth**: every input no longer lands on L2 / R2, and the pad no longer steals control from mouse
  and keyboard (B95).
- **Direct3D 11 with the texture cache**: no more crash entering Training; textures that Direct3D 11 cannot take
  compressed are left to the normal load (B94).
- **Weapons**: Chimeric Vengeance's charged laser works in ranked matches (B91); the Ifrit belt's kill reload works on
  shotguns and SMGs (B92); the Infernal Cannon (Umbral Inferno and the Megaflare beam) and the Flare Thrower work
  (B75); the Gil Toss cannot aim, as in the original (B76); dropped weapons show their own model (B77); the upgrade
  machine no longer refuses an upgrade (B78); the Bomb Launcher absorbs a weakened Bomb to reload (B65).
- **Controller**: Del on Settings › Controls › Controller › Buttons removes a binding (B93); a handheld no longer flips
  between pad and keyboard every frame, and the game takes the focus at launch (B71).
- **Mouse**: the hidden cursor no longer escapes to another monitor in the battle camera (B62), and a missing cursor
  comes back by itself (B73).
- **Matches**: in Duo / Trio battle royale the teammates no longer freeze in the air after the drop (B67); Blitz round 1
  has its characters again (B68); a chocobo passenger is no longer stuck when the driver jumps off (B69); no more
  falling through the map after climbing a fence (B70); an air gadget's rider no longer vanishes at 100 m (B86).
- **Hosts**: matching no longer hangs on «Preparing the map for the chocobo» after an update (B63).
- **AMD GPUs** without one OpenGL extension start the game (B66; AMD players: please confirm).
- **Monsters**: the Cutter Machine's disks and the Bomb's breath hurt (B64); a hurt Bomb self-destructs (B83); the
  Cutter's frozen blade is gone (B84); the Slug-Ray's sound stops when it dies (B87).
- **Items**: Mog bells, medals, candies and tickets can be picked up (B81); the large green boxes put their items
  where you can take them (B80); trading the Foresight ring away ends its view (B79).
- Character creation: the hair styles match their thumbnails (B74).
- «Missing game files» after a crash: the launcher repairs the install before starting the game, and a reinstall
  keeps your account (B90).

### Known issues

- The Mac package has not been tried on a real Mac in this form yet. If it does not open, send us a screenshot of
  macOS's message; Help › «Collect logs for support…» makes a zip for us.
- Japanese is machine-made and unreviewed; some Chinese and Japanese texts show in English.
- Intel UHD 620 may stay on the loading screen for a long time (B88): try Direct3D 11 and tell us.
- A crash on a Midgar rooftop while charging materia (B89): send us the F8 zip if it happens.
- Linux / Proton: ghost key presses may come from the input method; try the launch option
  `XMODIFIERS=@im=none %command%` and tell us (B72).
- As in the original: Tornado ends Blind only near the cloud's centre (B82); the Scorpion's weak spot takes no melee
  crits (B85).
