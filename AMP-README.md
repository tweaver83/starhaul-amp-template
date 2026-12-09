# Starhaul on AMP 3

This folder is a CubeCoders AMP template for the Starhaul dedicated server, for AMP's Generic module. It's written for **AMP 3**, which is what you run, and works on AMP 2 as well. It comes in both formats: `starhaul.ampspec` is AMP 3's own (one JSON file, like CubeCoders' AMP 3 templates), and `starhaul.kvp` with its JSON files is AMP 2's. Both are made from the same files and are the same application to AMP. It runs on Windows and Linux, natively or in a container. On Linux, AMP 3 normally puts new servers in a Podman container, and Starhaul is fine there. AMP gets the server from Starhaul's server releases on GitHub, writes the server's settings file from AMP's settings page, starts and stops the server, and passes its console. You never need to log in to the server itself.

From Tim you need:

- **The template:** on AMP 3, nothing: it's in the public template repository (section 1). On AMP 2, this folder, or `Starhaul-AMP-template.zip` (attached to every server release, and in every build's artifacts).
- **A download token,** if Starhaul's release repository is private. It is a GitHub token that can only read the server releases, nothing else.
- **The release repository's name,** if it isn't `tweaver83/starhaul-server`.

## 1. Add the template to AMP

### AMP 3

AMP 3 adds templates from **template sources**, which are git repositories. It reads templates from a repository's top level, and lists an application for each `.ampspec` there. Every demo release puts `starhaul.ampspec` (with its picture and this guide) at the top of two repositories, so either works as the source. They hold only the AMP 3 template: with the AMP 2 `starhaul.kvp` of the same application beside it, AMP 3 counted the template but didn't offer it.

- **The public template repository** (use this one): `https://github.com/tweaver83/starhaul-amp-template.git`, with no token. It holds only the template, so you can browse it, and it needs nothing to read.
- **The release repository** (private): `https://TOKEN@github.com/tweaver83/starhaul-server.git`, with your download token in place of `TOKEN`. AMP 3 can't ask for a password while it fetches, so a private source needs the token in its address (AMP 3 masks it).

1. In AMP 3's settings, add one of them as a template source. Don't add both: they hold the same application. If you added the release repository before, remove it.
   - AMP 3 may ask to install git, if it isn't installed.
2. Fetch the latest templates, and **Starhaul** appears among the applications.
3. Template changes then come from the same source. AMP 3 re-reads the template when it updates a server.

The server itself always comes from the release repository's releases, with the download token in the server's settings (section 2), whichever template source you use.

### AMP 2

The template comes as files, so it goes in as a local template repository:

1. Make a folder called `LOCAL-Starhaul-main` in AMP's deployment templates folder:
   - Linux: `/home/amp/.ampdata/instances/ADS01/Plugins/ADSModule/DeploymentTemplates/`
   - Windows: `C:\AMPDatastore\Instances\ADS01\Plugins\ADSModule\DeploymentTemplates\`
   - AMP's own file manager, from the ADS instance: `Plugins/ADSModule/DeploymentTemplates/`

   Your ADS instance may have another name than ADS01.
2. Put the template files in it, flat (no subfolder). They are `manifest.json`, `starhaul.kvp`, and the `starhaul*.json` files. The two `fetch-server` scripts and this README can go in too.
3. In ADS, go to **Configuration → Instance Deployment → Configuration Repositories** and add `LOCAL/Starhaul:main`. Press **Fetch Latest**, then refresh the page.

If Tim publishes the template in a public GitHub repository laid out for AMP 2 (with `manifest.json`), add that repository (`owner/name`) to the same list. AMP then fetches template updates by itself. The public template repository, `tweaver83/starhaul-amp-template`, is laid out for AMP 3.

On AMP 3, the same files can be added only as a template source (above). AMP 2's `LOCAL/…` repositories and the `Plugins/ADSModule` folder belong to AMP 2's ADS.

## 2. Create the instance

1. Create a new instance (on AMP 3, a shard) and pick **Starhaul** as the application. On AMP 3 it shows with its picture, "Windows, Linux" and a Community badge. Then create it.
2. Open the instance's settings, **Starhaul → Updates**:
   - **Download From:** Private (the default) or Public. Tim will say which.
   - **Release Repository:** leave `tweaver83/starhaul-server` unless Tim says otherwise.
   - **Download Token:** paste the token Tim gave you (private only). Nothing here is marked Required: AMP 3 won't start a server until every Required setting is filled in, and the token isn't needed in Public mode.
   - **Release Tag:** leave it empty for the latest release. Put a tag here (for example `demo-20261206-abc1234`) to stay on, or go back to, one release.
3. In **Starhaul → Server**, set the server's name, message of the day and max players.
4. Press **Update**. AMP downloads the server and writes its settings file. Then press **Start**.
5. The console should show `Server ready on port 47800.` (or the port AMP gave this instance). AMP marks the server as running when that line appears.
6. Type `status` into the console: it shows the server's version, which should match the latest release's name.

## 3. Ports and firewall

- **One port number, UDP and TCP.** Starhaul uses one port number for both: 47800 unless AMP assigned another. The instance's **Network/Ports** page shows it. Games try UDP first and fall back to TCP within 3 seconds, so a server with only TCP open still works, the way it did before.
- **Firewall.** Allow that port through the box's firewall for both UDP and TCP. AMP can do this for you if its firewall management is on.
- **One address.** The template is multi-IP aware: the server listens on the address chosen in AMP (all of them by default), and AMP 3 opens the firewall and shows the connection address for that one. On AMP 3, binding a containerised server to one particular address needs 3.0.4 or later.
- **Local network access.** AMP 3's setting for a container to reach the local network isn't needed. Players come in through the published port.
- **Router.** If the box is behind a router, forward the same port number to it for **both UDP and TCP** (many routers list them separately, or offer "Both"). Without the UDP forward, players fall back to TCP.
- **A Hyper-V or other virtual machine.** The router's forward has to reach the VM itself, so the VM needs its own address on your network (in Hyper-V, an External virtual switch). Behind Hyper-V's Default Switch, the VM sits behind the host's own NAT, and a router forward to the host doesn't reach it.
- **Address for players.** Players need your public address and the port, for example `203.0.113.7:47800` or `starhaul.example.net:47800`. AMP shows it as the instance's connection address. Send that to Tim; it goes into the game as the demo server's address.
- **Checking it from outside.** With the server running, check the port from outside your network, not from the server's own LAN (a router often won't loop back to itself):
  - an online TCP port checker, given your public address and the port; or
  - from a PC on another network, in PowerShell: `Test-NetConnection YOUR.PUBLIC.ADDRESS -Port 47800`. `TcpTestSucceeded : True` means players can reach it.

## 4. Updates

Tim publishes a new server as a "demo release", at most one a night (his evening, US time). Players' games update themselves through itch.io, and a game must match the server's version. Many releases change how the game and server talk to each other, so after each one the server needs updating before players on the new game can join. **After each nightly release, Update, then Start:**

1. **Stop** the instance.
2. **Update.** It always downloads the newest release, or the tag in Release Tag.
3. **Start.**

Players on the new game who join an old server are told: "This server runs an older Starhaul than yours… Its admin needs to update the server." Players on an old game are told to update their game.

**Automatic updates (recommended).** Use AMP's **Schedule** page so you don't have to watch for releases. Add a daily trigger in your early morning, after Tim's evening, that stops the instance, updates it and starts it again. The world is saved on every stop, so nothing is lost. Each update downloads about 30 MB, even when nothing has changed.

## 5. The console

Type these into the instance's console. `help` lists them.

| Command | What it does |
|---|---|
| `status` | Version, uptime, players online, tick time, memory, last save and next backup |
| `players` | Who's online: name, empire id, address and account, how their link kept up, and their orders (how many were refused, and messages dropped) |
| `netlog NAME` or `netlog NAME 50` | A player's last lines in the network log (20, or the number given, up to 200) |
| `say MESSAGE` | A line in every online player's log |
| `save` | Save the world now |
| `backup` | Save, then make a timestamped copy now |
| `profiles` | Every player's profile: name, account, characters, training, and the empire it's in (and any profile file that didn't load) |
| `kick NAME` or `kick ID` | Disconnect a player (they can come back) |
| `ban NAME` or `ban ID` | Ban an empire, its player's key and (if online) their address; kicks them |
| `unban NAME` or `unban ID` | Lift a ban (`bans` lists them) |
| `newgalaxy`, then `newgalaxy CODE` | Replace the galaxy with a new one, keeping every player's characters and skills ([below](#replacing-the-galaxy)). Only on Tim's word |
| `reclaim OLDEMPIRE to NAME` | Give a player who lost their key their old empire back. They join as NAME (a new empire), you check it's them, and their old empire becomes theirs again |
| `stop` | Say goodbye to players, save, shut down. AMP's Stop button sends this |

On AMP 2, the user list also offers Kick and Ban for players who are online. AMP 3 has a users list beside the console too, but whether it shows those two is on the checklist; the `kick` and `ban` commands work either way.

## 6. Saves and backups

- **Where it all lives.** The world is `server/world.json` in the instance, with the ban list (`bans.json`) beside it and the players' characters and skills in `server/profiles/` (one file each). The world names each player's profile, so the two always go together.
- **When it's saved.** The world is saved every two minutes and whenever the server stops, and the previous save is kept as `world.json.bak`.
- **Daily copies.** Once a day a timestamped copy goes to `server/backups/`, with a zip of the profiles (`profiles-*.zip`) beside it, and the newest 7 of each are kept (Starhaul → World on the settings page).
- **AMP's backups.** AMP's own backups of the instance cover all of these as well.
- **The network log.** `server/logs/net-YYYY-MM-DD.log` (one a day, in UTC) has a line for each player's every order and what became of it, anything the server dropped from their link and why, and once a second while they fly, how their input arrived. It never has addresses. When players say something "does nothing", download that day's file from AMP's file manager and send it to Tim. A full file (16 MB) rolls over to `.1`, `.2` and so on; days older than a week are deleted.
- **Restoring.** Stop the server, copy the backup over `world.json`, then start. Players keep the characters and skills they have now; to put those back too (a lost or damaged `profiles` folder), unzip the same day's `profiles-*.zip` over `server/profiles/` while the server is stopped. A server whose world names profiles that aren't there refuses to start and says so: nobody is ever given blank characters.
- **The server id is in `profiles/store.json`, so back that folder up** (it is, in every `profiles-*.zip`).
  - Players' games log in with a key made for this server's id. The console prints it at every start (`Server id …`). It's kept in `profiles/store.json` (`serverId`), apart from the galaxy, and the world keeps a copy for checking, so a new galaxy (`newgalaxy`) takes the same id and no player's login is lost.
  - It isn't a secret, and there's no separate key file to look after.
  - If the id is ever lost from both the profiles and the world, with players logged in for it, the server won't start and the console says so. Set **ServerId** in `server.json` to the id from an old console log or a backup, and start again. Players then get their empires back as before. The same setting says which one is right if the profiles' id and the world's differ.
  - Never give a server a different id: every player would have to be given their empire back by hand (`reclaim`).

### Replacing the galaxy

**Only when Tim says to, and never as a way to fix something else** (CLAUDE.md, "Legacy players never reset"). The first players' characters and skills are never wiped; the galaxy can be, and `newgalaxy` is how, so nobody loses theirs.

1. Type `newgalaxy`. It changes nothing except to save, and says what it would do. If any player with an account doesn't have their characters and skills safely in their profile file, it says **NOT safe** and names them. Fix that first (see "Restoring a profile" below). Otherwise it prints a six-character code that works for five minutes.
2. Type `newgalaxy CODE`. It saves, checks again, zips every profile to `server/backups/profiles-pre-wipe-TIME.zip`, keeps the old world as `server/world.retired-TIME.json` (nothing deletes either), sends every player away with "The galaxy is being replaced. Your characters and skills are kept: join again in a minute.", and starts again on a new galaxy. The instance stays Running: the log says "New galaxy. N profiles kept: …" and "Server ready" again.
3. Each player who joins gets a new home and their own characters and skills back, with the training done meanwhile ("A new galaxy. Your characters are back: …").

Bans on a player's account or address carry over. A ban on an empire alone (no account, no address) can't hold in a new galaxy, because empire numbers start again: the log says so, and `bans` still lists it.

To undo it, stop the server and put `world.retired-TIME.json` back as `world.json` (and remove the new `world.json`); the profiles are kept as they are, and players keep what they trained since.

### Restoring a profile

If `profiles` shows a file that didn't load, or a player is told their characters couldn't be read: stop the server, unzip that one `PROFILE_ID.json` from the newest `server/backups/profiles-*.zip` (or `profiles-pre-wipe-*.zip`) into `server/profiles/`, and start again. Training since that zip is lost for that player and nothing else. A profile's `.bak` beside it is the write before the last one: copy it over the profile if the zip is older.

## 7. Players and keys

- **The key.** Each player's game makes a secret player key the first time it joins a server. The key itself never leaves their game: it logs in to your server with a key made for your server alone. The server ties the player's empire to that, so nobody can take over somebody else's empire by typing their name, and no other server can log in as them.
- **A lost key.** A player who loses the key (a new PC, a wiped AppData folder) starts a new empire. Copying `%APPDATA%\Godot\app_userdata\Starhaul\player.key` to the new PC keeps their empire. If it's gone for good, `reclaim` hands their old empire back (section 5).
- **Older games.** "Require Player Keys" (on by default) turns away games too old to send a key.
- **Steam accounts (optional).**
  - Put a Steam Web API key in **Starhaul → Steam → Steam Web API Key**. Make it on your own Steam account at steamcommunity.com/dev/apikey; it asks for a domain name, and any you own will do.
  - With the key, the server asks Steam who each Steam player is and ties their empire to their Steam account, so it follows them to any PC.
  - The join line then ends with `[steam:…]`. If the console says `ERROR: couldn't check a Steam ticket`, the key is wrong or Steam is down, and players still get in with their keys.
  - The key never shows in the console.
- **Joining through Steam.** Players on your server show it in Steam, and a friend whose game is running can pick Join game on them in the Steam friends list.

## Troubleshooting

- **Starhaul isn't among the applications.** Fetch the templates again (Settings → Templates → Fetch latest templates). The source should be `https://github.com/tweaver83/starhaul-amp-template.git` alone, without the release repository as a second source.
- **Update says "couldn't read the Starhaul release".** Check Release Repository. For a private repository, check Download Token: tokens expire, so ask Tim for a new one.
- **Players are told to update their game, or that the server is older.** The game and server come from different releases. Update the server (section 4); players update through itch.io.
- **"Is another server already using that port?"** Another program (or another instance) has the port. Change the port on the instance's Network/Ports page.
- **Players can't connect.** Check the firewall and router forward for the port (UDP and TCP), and that players use the public address and that port.
- **Players' answers lag when many play at once.** Over UDP each player may take up to `MaxSendKbpsPerPlayer` (1,000 kbps by default) of the server's upload. If your upload is less than that times the number of players, set `MaxSendKbpsPerPlayer` in `server.json` to about your upload divided by the players, for example 400 for 1 Mbps and two players. Their world updates less often, but answers to their orders come at once.
- **Players are on TCP, not UDP.** `players` shows each player's transport. TCP means the UDP forward or firewall rule for the port is missing.
- **Players' orders do nothing (skills, cruise, autopilot).** Type `netlog NAME` for one of them. No `order #…` lines at all means the orders never reached the server. Lines ending `dropped: …` or `refused: …` say why. Send Tim the day's `server/logs/net-*.log`, and from the player, their game's log: `%APPDATA%\Godot\app_userdata\Starhaul\logs\godot.log`. It has every order the game sent, and the server's answer or "no answer from the server".
- **The settings page doesn't change the server.** The settings go into `server/server.json`, which the server reads at start, so restart after changing them. If that file was deleted, the next Update writes a fresh one.

## Checklist for AMP 3

These can only be confirmed in a real AMP 3 panel. Please tell Tim how each went, especially anything that didn't.

1. **Template source. Confirmed** on AMP 3.0.4 (Windows Server 2022, no container runtime): from `https://github.com/tweaver83/starhaul-amp-template.git` with no token, Starhaul is among the applications, with its picture, "Windows, Linux" and a Community badge. The source holds only `starhaul.ampspec`: with the AMP 2 `starhaul.kvp` beside it, AMP 3 loaded the template but didn't offer it.
2. **First Update.** On Windows: the PowerShell download from the private release repository (with the Download Token) and the unzip. On Linux: the download, the unzip and the executable flag (a `chmod` step). Then Start: the console shows `Server ready on port N.` and AMP marks the server as running.
3. **Both download modes.** Private (with the token) and, if Tim ever uses it, Public: does each fetch the release? Does Public with an empty Release Tag get the latest?
4. **Settings.** The settings page writes `server/server.json`, and a restart picks up a change (for example, the message of the day).
5. **Players.** The users list shows a player joining and leaving, and whether it offers Kick and Ban.
6. **Stop.** Stop says goodbye, saves and exits well within its 120 seconds; the console shows `Server stopped.`
7. **Container or native.** Which one AMP 3 picked, and that the server runs there. On a Windows host with no container runtime it can only be native. If it fails natively on Linux with a missing library, try a container.
8. **Players can reach it.** The port is published and the firewall opened, the connection address AMP shows is the one players reach, and a game from the same demo release can join.
