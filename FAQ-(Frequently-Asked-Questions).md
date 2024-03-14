# Welcome to our FAQ (Frequently Asked Questions) page!

***Please check out this wiki page before asking for help in the #mod-help channel of our [Discord server](https://discord.com/invite/kW3nG6GKpF)!***

***WHEN IN DOUBT!!! VERIFY PORTAL 2 GAME FILE INTEGRITY IN STEAM FOR BOTH THE HOST AND CLIENTS! MAKE SURE ONLY THE HOST IS RUNNING THE MOD!!!***

<img src="Wiki-Images/FAQ/itworks.png" alt="It Works :D" width="200"/>

**FAQ Categories:**

- [Current Issues With P2:MM](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/FAQ-(Frequently-Asked-Questions)#current-issues)
- [Setting Up P2:MM](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/FAQ-(Frequently-Asked-Questions)#setting-up-p2mm)
- [Interacting With P2:MM](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/FAQ-(Frequently-Asked-Questions)#interacting-with-p2mm)
- [In-Game Issues](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/FAQ-(Frequently-Asked-Questions)#in-game-issues)

## Current Issues With P2:MM:

### Portal 2: Multiplayer Mod Versions `2.1.0` And Older No Longer Work Properly:

Not too long ago (as of writing February 9th, 2024), Valve has made updates to Portal 2 patching exploits and other bugs. Unfortunately, the update done on February 5th, 2024 has thrown off the launchers patching for `2.1.0` and older causing them to no longer work crashing the game immediately as it starts. This hasn't been the case for the newest `2.2.0` release as we used a different patching method that does it with a Source engine plugin at runtime rather than what the launcher does. If you happen to be using version `2.1.0` or older and see a error prompt saying that Portal 2 encountered an Runtime Error, don't close this error prompt. Portal 2 will continue running but if you close the prompt it will close the game. This hasn't happened for everyone though so its best to just get the newest release instead.

### Runtime Error On Game Launcher:

Because of updates done to Portal 2, as mentioned in the above issue, there might occasionally be a Runtime Error pop up when the game starts. This is caused by our patches, but thankfully nothing appears to be broken. If this pop up appears, you can see a image of it below, simply don't close it and the game will not close and will run like nothing has happened.

<img src="Wiki-Images/FAQ/runtimeerror.png" alt="Runtime Error" width="600"/>

### Steam No Login:

For those who are having problems with a No Steam Logon error, this is something that has recently occurred, and Valve has made updates to Portal 2 that have caused these disconnect messages to appear for all multiplayer sessions (cooperative initiative) and not just P2:MM. Valve seemes to have fixed this issue, but if it ever appears just make sure your game is up to date.

### Portal 2 Installed On A Different Drive For Windows Systems:

In older versions of the launcher for Windows systems, checks for Portal 2 installed on a different drive were not done correctly, causing the mod not to be mounted correctly. Sometimes, it can't find the path correctly and needs to be manually defined. The simplest solution would be to specify the path manually, but if that doesn't work, then it's also easy to move your Portal 2 installation to your main `C:` drive. A tacky solution if you don't want to transfer your installation or can't due to lack of disk space is to manually make a `portal2_dlc#` folder (# being the next number after whatever other `portal2_dlc#` folders you have), sticking the inside contents of the ModFiles (`\ModFiles\Portal 2\install_dlc\(these files)`) into the `portal2_dlc` folder. From there, you set the launch options to Portal 2 `-novid -allowspectators -nosixense -conclearlog -usercon +developer 918612 +clear +map mp_coop_lobby_3` (see image below), then manually start the game through Steam. This manual setup should work. If not, we recommend using the beta `finalcleanup` branch as this issue should be resolved for future version `2.2.0`, figuring out how to move your Portal 2 installation, or simply waiting for the full `2.2.0` release.

<img src="Wiki-Images/FAQ/steamlaunchoptions.png" alt="Steam Launch Options" width="600"/>

### (`2.2.0` AND NEWER ONLY) Starting AppImage First Time Using Steam:

A minor issue that would only occur if you're setting up the AppImage version of the launcher to run it in Steam, adding it as a Non-Steam game, but it's also your first time launching it. Suppose you're not a native English speaker or prefer to use a language the launcher supports (Español, Français, Polski, Português (Brasil), 简体中文 (Simplified Chinese), and 繁體中文 (Traditional Chinese)), start the launcher through normal means and not through Steam. Launching this way will allow the launcher to grab your system's locale and set it in the config for the next launch. For some reason, running through Steam blocks this, so we've programmed the launcher to default to English if it can't get the system's locale.

## Setting Up P2:MM:

### **Q: Does everyone need the mod installed?**

A: No, only the host needs the mod installed for others to connect.

### **Q: Can players join hosts with other Portal 2 mods installed or loaded?**

A: It's recommended for players to join using vanilla Portal 2, but other players can have mods like [SAR](https://github.com/p2sr/SourceAutoRecord) (Source Auto Record) installed and be able to join. Other mods on the host machine that aren't SAR might cause P2:MM to be unstable or interfere with its operations, so it is recommended that you disable them before running the mod.

### **Q: WHY IS MY COMPUTER SAYING THIS IS A VIRUS!?!?!?!?!?**

A: We do not have a proper executable certificate because we all are broke, so the `.exe` version of the launcher will be flagged as a virus. You should make an exception if your computer still won't let you run the `.exe`. If you're still skeptical, you can always look at the source code for P2:MM in our [GitHub Repository](https://github.com/Portal-2-Multiplayer-Mod/Portal2-Multiplayer-Mod).

### **Q: Why isn't the executable of the Linux `.sh`/`.AppImage` launcher letting me execute it?**

A: There are two reasons for this. Only if you're using the AppImage, you do not have FUSE installed, or you've not given the executable permission to run.

FUSE needs to be installed to run AppImages. For some reason, some distributions don't have it installed by default. Information for installing FUSE on your distribution can be found here [AppImageKit's Wiki](https://github.com/AppImage/AppImageKit/wiki/FUSE)

As for giving permissions, depending on your Linux distribution, double-clicking the executable should show a prompt asking if you want to execute the file. If this doesn't happen, you must `chmod` the `.sh`/`.AppImage` file. In your Linux distribution's terminal, use `chmod a+x P2MMLauncher.sh`/`chmod a+x p2mm-*-x86_64.AppImage` (`*` being the launcher version) to permit you to execute the file. You should now be able to run the file.

<img src="Wiki-Images/FAQ/appimageexecuteprompt.png" alt="AppImage Execute Prompt" width="400"/>

### **Q: Why are the ModFiles still downloading after a while/failed to download?**

A: The ModFiles are around 13 MB, so this shouldn't be too long of a download. The average internet connection should be able to download this, but there are cases for specific individuals where it is hard to download something of this size. If you are having trouble downloading the ModFiles, we've included a zipped-up version of the ModFiles on the latest [release](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/releases/latest) page. Hopefully, this works as a replacement for the launcher downloading the files for you. Once you've downloaded the zip, take the ModFiles folder and replace the one in your local p2mm folder, which is `C:\Users\(current user)\Documents\p2mm` for Windows, `~/.config/p2mm` for Linux, and `~/Documents/p2mm` for Steam Deck/Steam OS 3.0. Before copying over the newly downloaded ModFiles folder, close the launcher, and if there already are `ModFiles` and `.temp` folders, delete them both. You can start the launcher again after copying over the files.

### **Q: Why does it say the game path is invalid?**

A: This usually occurs when it's the first time launching the launcher or if the Portal 2 directory has changed. The launcher should be able to retrieve the path for Portal 2 automatically. There is currently an issue with Windows having Portal 2 installed onto another drive. Please check out this [issue](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/FAQ-(Frequently-Asked-Questions)#portal-2-installed-on-a-different-drive-for-windows-systems) for more information. If not, go into the launcher's settings, go to `Launcher Config`, then `Portal 2 Path`. You can manually set Portal 2's game path by copying and pasting it into the input prompt or manually typing it.

<img src="Wiki-Images/FAQ/fetchpathprompt.png" alt="Fetch Path Prompt" width="500"/>

### **Q: Do I need to port forward to host the mod?**

A: For clients to connect to the host, the host needs to open their router's port for this to work. You must give your clients your public IP with the server's port. We do not have an exact tutorial on how to do this since all routers have different processes for setting up port forwarding. A simple Google search of your router's model relating to port forwarding should help you with your answer.

Hamachi, Radmin VPN, and playit.gg are virtual networking tools we recommend that can help simplify this process if you do not know how, don't have the will, or are uncomfortable opening your router port for people to connect.

The ports used by Portal 2 are `27015` and `27016`, the protocol that is utilized is UDP.

### **Q: I'm getting a partner disconnect message and a bunch of text on the top-left corner of my screen when I load into Portal 2!**

A: This means the launcher didn't load the mod onto Portal 2 correctly. Quit the game and press `Update`. If it asks you if you want to update, press `Yes`. If not, close the launcher and go to the local directory where the P2:MM launcher holds its files. `C:\Users\(current user)\Documents\p2mm` for Windows, `~/.config/p2mm` for Linux, `~/Documents/p2mm` for Steam Deck/Steam OS 3.0. Remove the p2mm folder, then open the launcher again. You must correct any settings you've changed again, as they will be reset. Try relaunching the mod. If it doesn't work, make a mod-help post on our [Discord server](https://discord.com/invite/kW3nG6GKpF).

### **Q: Nobody can join. They keep getting the error "Connection to game server failed"!**

A: This means you misconfigured the port forwarding, or something else is blocking the connection to your play session. Ensure the port is correctly set in the port forwarding settings of your router. If you use Hamachi, Radmin VPN, playit.gg, or anything else, ensure they are configured correctly. The ports used by Portal 2 are `27015` and `27016`. The protocol is UDP.

## **Interacting With P2:MM:**

### **Q: Does SAR (Source Auto Record) work?**

A: As of version 2.1.0, support for [SAR](https://github.com/p2sr/SourceAutoRecord) has been added to run alongside the Portal 2 Multiplayer Mod. Any launcher that still needs to be updated to this version will result in the game crashing when it tries to launch.

### **Q: One person joined, but everyone else times out or gets a server full error?**

A: This can occur when you start a multiplayer session through the main menu buttons of Portal 2. Creating a play session this way locks the max player count back to the default two players. The launcher should automatically start you in the coop lobby. If you are already in the menu, you can properly begin a session using the console using the command `map +mp_coop_lobby_3`. Doing it through the console will not re-lock the player count.

### **Q: Why can't I start the single-player campaign from the menu?**

A: This is intentional. For the mod to patch into the single-player maps to allow other players to join, you must start in the coop lobby and change maps to the single-player campaign. **See the questions below if you want to play single-player or workshop maps.**

### **Q: How do I play single-player maps?**

A: Single-player maps can be started in two ways in the main coop lobby (`mp_coop_lobby_3`). You can use the chat command `!spchapter (chapter number here)` or the Portal 2 console command `changelevel`. For `changelevel`, you need to know the exact name of the map file. If you use `maps *` in the console, it will display a complete list of available maps. Those with `sp_a` are the official Portal 2 campaign maps. Here is a [link](https://wiki.portal2.sr/List_of_Singleplayer_maps) to the Portal 2 Speedrunning Wiki showing which of the 62 single-player maps are which. We only support those single-player maps. Any other from mods, the workshop, or other sources will either not work or be broken. Any supported single-player maps will be in the #community-maps channel on our [Discord server](https://discord.com/invite/kW3nG6GKpF).

<img src="Wiki-Images/FAQ/singleplayermapbutp2mm.png" alt="Single-player Map But P2:MM" width="500"/>

### **Q: How do I play workshop maps?**

A: Before attempting to have people connect to you, make sure you and your clients have that workshop map subscribed and downloaded. They will be disconnected from the server if they do not have the map. For maps we have added support for, please check the #community-maps channel of our [Discord server](https://discord.com/invite/kW3nG6GKpF). These have been specifically made for the mod or have had special scripting created to work with the mod. Currently, the maps listed in #community-maps have been confirmed to work. Any other single-player or cooperative maps in the workshop may not work or break when played. Please let us know if you want to suggest adding a map with custom support.

<img src="Wiki-Images/FAQ/communitymapschannel.png" alt="Community Maps Channel" width="500"/>

### **Q: Can I play maps from other mods?**

A: At the moment, no, but we might add support for it in the future. Some multiplayer mods might work, but they will most likely break because they have yet to be supported. Also, due to the nature of some mods on Steam or in modDB, they most likely contain custom assets that must be downloaded by the host and clients beforehand. These mods also strip most of Portal 2's other maps and assets to free up space. Feel free to try some out at your own risk.

### **Q: Can I have both split-screen and have the mod run simultaneously?**

A: To start a session with split-screen, you must begin in the P2:MM launcher. You can also do this from the Portal 2 main menu if you've already loaded the mod.

If in the launcher, go to the launcher's settings, "Portal 2 Config", then "Custom Launch Options", and change the default `+map mp_coop_lobby_3` to `+ss_map mp_coop_lobby_3`. The `ss` part stands for split-screen. Start the mod, and you should be playing the mod in split-screen mode.

<img src="Wiki-Images/FAQ/splitscreensetup.png" alt="Splitscreen Setup" width="500"/>

If in the Portal 2 main menu, open the console, type `ss_map mp_coop_lobby_3` and press enter. Start the mod, and you should be playing the mod in split-screen.

It is recommended to start in the main coop lobby (`mp_coop_lobby3`), but you can create a session on another map that begins with `mp_coop`. You can not start split-screen on single-player maps. You need to begin in the lobby and switch from there to use split-screen in a single-player map.

Do note that not everything might work as intended. The split screen user's username playing as P-Body is named "split".

<img src="Wiki-Images/FAQ/splitscreenloaded.png" alt="Splitscreen Loaded" width="500"/>

## **In-Game Issues:**

### **Q: Can I get achievement in P2:MM?**

A: No, you can't get achievements in P2:MM due to how we perform specific actions in P2:MM. We hope to remove this problem in the future and allow players to get achievement progress. Coop campaign progress is another issue we have also have that is influenced by `sv_cheats`. Read below for more info on that.

### **Q: Why has some of my coop save progress reset or glitched out?**

A: P2:MM can cause some weirdness with your cooperative saves. Because saves for coop are an internal system of Portal 2, we can't control how saving works. Because we use sv_cheats (as mentioned above) to perform specific actions, this also contributes to some save weirdness. It's also been determined that in cases where the game fails to connect to Steam servers to check for coop save data and load it, progress will start back at zero until the user reconnects to the Steam servers. We will make future efforts to make save progress more stable and allow you to preserve progress.

### **Q: I'm noticing player models sometimes T-Posing. What's that about?**

A: We don't know precisely what the issue with that is. Changing the level or restarting a level usually fixes it. While this does not impact anything, it is funny to see Atlas or P-Body sliding around while T-Posing.

<img src="Wiki-Images/FAQ/tpose.png" alt="T-POSE" width="500"/>

### **Q: People are disconnecting because they don't have a workshop map?**

A: This is a current limitation with P2:MM, and why, in the #community-maps channel of our [Discord server](https://discord.com/invite/kW3nG6GKpF), we ask for all users to have the map pre-downloaded the workshop map and restart Portal 2 before switching to the workshop map.
