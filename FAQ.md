# Welcome to our FAQ (Frequently Asked Questions) page!
Please check out this wiki page before asking your question in the #mod-help channel of our Discord!

**FAQ Categories:**
- Current Issues With P2MM (WIP)
- Setting Up P2MM
- Interacting With P2MM
- In-Game Issues
- Contributing To P2MM
- Resources

-------------------------------------------------
## **Setting Up P2MM:**

**Q: Does everyone need the mod installed?**
A: No, only the host needs the mod installed for others to connect.

**Q: WHY IS MY COMPUTER SAYING THIS IS A VIRUS!?!?!?!?!?**
A: We do not have a proper executable certificate because we all are broke, so the `.exe` version of the launcher will be flagged as a virus. You should make an exception if your computer still won't let you run the `.exe`. If you're still skeptical, you can always look at the source code for P2MM in our GitHub Repository: https://github.com/Portal-2-Multiplayer-Mod/Portal2-Multiplayer-Mod

**Q: Can players join hosts with other Portal 2 mods installed or loaded?**
A: It's recommended for players to join using vanilla Portal 2, but other players can have mods like SAR (Source Auto Record) installed and be able to join. Mods like Portal Stories: Mel should not be used because the multiplayer maps have been removed along with other assets.

**Q: Why isn't the Linux `.sh` Launcher letting me execute it?**
A: To execute `.sh` files on your Linux system, you need to give them permission to write and execute. In your Linux terminal, use `chmod a+x P2MMLauncher.sh` on the file before using `./P2MMLauncher.sh` to execute the file.

**Q: Why does it say the game path is invalid?**
A: This usually occurs when it's the first time launching the launcher or if the Portal 2 directory has changed. To fix this, go to the launcher's settings and the Launcher Config category. Under "Portal2-Path", you can type in or copy and paste your Portal 2 directory path into the field.

**Q: Do I need to port forward to host the mod?**
A: For clients to connect to the host, the host needs to open their local router's port for this to work. You must also give your clients your public IP with the server's port. We do not have a tutorial on how to do this since all routers have different processes for port forwarding. A simple Google search of your router's model relating to port forwarding should help you with your answer. Note it is recommended that both UDP/TCP are selected for the type of connections to be allowed through the port.
Hamachi and Radmin VPN, two virtual networking tools, can help simplify this process if you do not know how, don't have the will, or are uncomfortable opening your router port for people to connect.
The default ports used by Portal 2 are `27015` and `27016`.

**Q: I'm getting a partner disconnect message and a bunch of text on the top-left corner of my screen when I load into Portal 2!**
A: Usually, this occurs when you haven't let the P2MM Launcher download the ModFiles needed for P2MM to work in Portal 2. Ensure your path for Portal 2 is specified correctly in the launcher settings and that the launcher is up to date. As of the latest version (2.1.0), the FALLBACK files are currently broken and will be removed in future versions. The ModFiles will be required to run P2MM in Portal 2.

**Q: Nobody can join. They keep getting the error "Connection to game server failed"!**
A: This means that you misconfigured the port, or something else is blocking the connection to your play session. Make sure the port is correct in the port forwarding settings of your router. If you are using Hamachi, Radmin VPN, or anything else, ensure they are configured correctly. The default ports are `27015` and `27016`.

-------------------------------------------------
## **Interacting With P2MM:**

**Q: Does SAR (Source Auto Record) work?**
A: Yes, as of version 2.1.0, support for SAR has been added to run alongside the Portal 2 Multiplayer Mod. Any launcher that still needs to be updated to this version will result in the game crashing when it tries to launch.

**Q: Why can't I start the single-player campaign from the menu?**
A: This is intentional. For the mod to patch into the single-player maps to allow other players to join, you need to start in the coop lobby and change maps to the single-player campaign.

**Q: One person joined, but everyone else times out or gets a server full error?**
A: This can occur when you start a multiplayer session through the main menu of Portal 2. Starting a play session this way locks the max player count to the default two players, something we currently can't fix. The launcher should automatically start you in the coop lobby. From there, you need to have your clients join. **See the questions below if you want to play single-player or workshop maps.**

**Q: How do I play single-player maps?**
A: Single-player maps can be started in two ways in the main coop lobby. You can use the chat command `!spchapter (chapter number here)` or the Portal 2 console command `changelevel`. For `changelevel`, you need to know the exact name of the map file. If you use `maps *` in the console, it will display a complete list of available maps. Those with `sp_a` are the official Portal 2 campaign maps. Here is a link to a page showing which of the 62 single-player maps are: https://wiki.portal2.sr/List_of_Singleplayer_maps. Currently, we only support those single-player maps; any other from mods, the workshop, or other sources will either not work or be broken. Any single-player maps that are supported will be in #community-maps.

**Q: How do I play workshop maps?**
A: Before attempting to have people connect to you, make sure they have that workshop map subscribed and downloaded. They will be disconnected from the server if they do not have the map. For maps we have added support for, please check #community-maps. These have been specifically made for the mod or have had special scripting created to work with the mod. Currently, the maps listed in #community-maps have been confirmed to work. Single-player or cooperative maps that are part of the workshop may not work or break when played. If you want to suggest a map to be added with custom support, feel free to let us know.

**Q: Can I play maps from other mods?**
A: Most likely, no. Some multiplayer mods might work, but they will most likely break or crash games because they have yet to be supported. Also, due to the nature of some mods on Steam or in modDB, they most likely contain custom assets that must be downloaded by the host and clients beforehand. These mods also strip most of Portal 2's other maps to free up space, mainly the needed cooperative maps. Feel free to try some out at your own risk.

**Q: Can I have both split-screen and have the mod run at the same time?**
A: To start a session with split-screen, you must open up the Portal 2 console in the main menu. You need to type then `ss_map (map name here)`. You need to start on a map with `mp_coop` at the front, or it will disconnect you by saying that your partner has disconnected. It is recommended to start in the main coop lobby (`mp_coop_lobby3`), but you can create a session on another map that starts with `mp_coop`. You can not start split-screen on single-player maps. You need to begin in the lobby and switch from there to use split-screen in a single-player map.

-------------------------------------------------
## **In-Game Issues:**

**Q: Can I get achievement in P2MM?**
A: No, you can't get achievement in P2MM. Due to how we perform specific actions in P2MM, from creating entities to exploding players with rockets, we need to enable `sv_cheats` in the beginning for stuff to work. We hope to remove this problem in the future and allow players to get achievement progress. Coop campaign progress is another issue we have also have that is influenced by `sv_cheats`. Read below for more info on that.

**Q: Why has some of my coop save progress reset or glitched out?**
P2MM can cause some weirdness with your cooperative saves, but it can be fixed by going through levels in the standard Portal 2 cooperative campaign. Since saves for coop are an internal system of Portal 2, we can't control how saving works. Because of how we use sv_cheats (as mentioned above) to perform specific actions, this also contributes to some save weirdness. We will make future efforts to make save progress more stable and allow you to save progress.

**Q: I'm noticing player models sometimes T-Posing. What's that about?**
A: We aren't quite sure precisely what the issue with that is. Changing the level or restarting a level usually fixes it. While this seems to occur with P2MM mounted, it's something we can't control. While this has no impact on anything, it is funny to see Atlas or P-Body sliding around on the ground while T-Posing.

**Q: People are disconnecting because they don't have a workshop map?**
A: This is a current limitation with P2MM, and why in #community-maps, we ask for all users to have the map pre-downloaded the workshop map and restart Portal 2 before switching to the workshop map. In the next update, we will have a counter to this via FastDL, where players will download any custom maps directly from the host, allowing them to join workshop maps without downloading them beforehand.

-------------------------------------------------
## **Resources:**

__GitHub Repository:__

https://github.com/Portal-2-Multiplayer-Mod/Portal2-Multiplayer-Mod

__Latest release download page:__

https://github.com/Portal-2-Multiplayer-Mod/Portal2-Multiplayer-Mod/releases/latest