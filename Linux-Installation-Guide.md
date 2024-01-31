# Linux Installation Guide

**Only the host must install the Portal 2: Multiplayer Mod. The Portal 2: Multiplayer Mod for Linux has varied support among distributions if using the `.sh`. This support should be improved with version `2.2.0` releases `.AppImage` executables which have replaced our `.sh` Linux launcher executables. For more information, check out the [Certain Linux Distributions Won't Run](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/FAQ-(Frequently-Asked-Questions)#certain-linux-distributions-wont-run) issue of the Current Issues With P2:MM section in the FAQ.**

<img src="Wiki-Images/Linux-Installation-Guide/p2mmlinux.png" alt="P2:MM Linux" width="600"/>

Installing for Linux is as follows:

1. [Download The Launcher Executable](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/Linux-Installation-Guide#download-the-launcher-executable)
2. [Setup Network Or Software to Allow Clients To Connect](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/Linux-Installation-Guide#setup-network-or-software-to-allow-clients-to-connect)
3. [Running the Launcher and Configuring The Portal 2: Multiplayer Mod](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/Linux-Installation-Guide#running-the-launcher-and-configuring-the-portal-2-multiplayer-mod)
4. [Starting The Portal 2: Multiplayer Mod and Inviting Players](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/Linux-Installation-Guide#starting-the-portal-2-multiplayer-mod-and-inviting-players)

After Installation Information:

* [What To Do Next](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/Linux-Installation-Guide#what-to-do-next)
* [Need Help?/Other Information](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/Linux-Installation-Guide#need-helpother-information)

This guide will break down each step into more detail for you to understand how to set up and use the mod. You should get the latest version of Portal 2: Multiplayer Mod, as it is the most optimized version. This guide will still be tailored to the 2.0 series, but getting the most recent release is still recommended. The Portal 2: Multiplayer Mod will also be called P2:MM in this guide.

## Download The Launcher Executable and xclip/wl-clipboard Through Pacman:

(OPTIONAL For `2.2.0` and newer, ignore if `2.1` and older) It is recommended to have installed `xclip` if you're using X11 or `wl-clipboard` if you're using Wayland if you want to paste into input prompts and get the workshop `changelevel` command copied to your clipboard. Open your distribution terminal and install `xclip` if X11 or `wl-clipboard` if Wayland, using your systems package manager. The copy-paste system we used before was with `pyperclip`, but this wasn't fully compatible with some distributions. It turns out that all `pyperclip` does for Linux systems is try running the copy-paste operations with `xclip/wl-clipboard` using OS command calls. It looks for other Linux or Python packages to handle the copy-paste operations if `xclip/wl-clipboard` isn't installed. Because of the mixed compatibility and how we didn't want to import/pack a Python module we wouldn't use directly, we decided it was best to have the user install `xclip/wl-clipboard` and the launcher would make the appropriate OS command calls.

Download the launcher [here](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/releases/latest) for your Linux system. Release `2.2.0` and newer will use the `.AppImage` executable type, which we recommend compared to older `.sh` executables. `.sh` executables work but have had issues with support among distributions, so we recommend using the `.AppImage` executables instead.

If you want to compile or run directly from the source code instead, please follow the start of our [Contributions](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/Contribution-Guide) wiki guide.

<img src="Wiki-Images/General-Installation-Guide-Photos/latestdownloadpage.png" alt="Latest Download Page" width="600"/>

## Setup Network Or Software to Allow Clients To Connect:

Before starting the launcher, you should set up your network to allow clients to access your P2:MM play session. Setting up your network can be done in two ways: port forwarding through your router's configuration interface or using a networking tool like Hamachi or something similar. You do not need to do both.

### Port Forwarding:

Port forwarding is the easiest method but challenging for those who are not experienced with network configuration. Every router has a different GUI and configuration menu, so we do not have an exact guide on how to port forward. Looking up your router's model with "port forwarding" should help you figure out what to do with your router. Typically, the port forwarding menu is in the advanced setting sections of the router's configuration menu.

Once you've found the menu, you must get your local IPv4 address. There are multiple ways you can locate your IPv4 in Linux. The way we recommend is using your distribution's terminal. Open your distribution terminal, type in `ip -4 -c -o address` and press enter. This command will output only IPv4 addresses, coloring them and outputting them alongside which IPv4 is associated with your system's network adapters. Find the network adapter you use for your internet connection and get the IPv4 from that device. An example of this is in the image below.

<img src="Wiki-Images/Linux-Installation-Guide/linuxipexample.png" alt="Linux IP Example" width="700"/>

Take your local IP address and stick it in where you give your local IP address that needs to be port forwarded. The ports Portal 2 uses are 27015 and 27016, and the protocol used is UDP. Below is an example of a port forwarding configuration for P2:MM.

<img src="Wiki-Images/General-Installation-Guide-Photos/portforwardconfig.png" alt="Port Forwarding Config" width="500"/>

### Networking Tool:

playit.gg and Hamachi are some networking tools for Linux we recommend that can help simplify this process if you do not know how, don't have the will, or are uncomfortable opening your router port for people to connect. We won't involve instructions on how to each set these up as those programs are either straightforward or have their own guides on how to set them up. All you need to know is that the ports Portal 2 uses are 27015 and 27016, and the protocol used is UDP.

**Pros and Cons With Each Recommended Networking Tool:**

* [playit.gg](https://playit.gg/): **We recommend this networking tool for P2MM for easy setup and its in-general reliability.**
  * Pros: Easy setup and has connections go through their secure servers before connecting to you.
  * Cons: You must download a separate application and can only configure settings on their website. Because a connection goes through their servers before getting to you, there might be lag or more latency than a more direct connection.
* [Hamachi](https://vpn.net/):
  * Pros: Been around for a while, well known, and works when set up correctly.
  * Cons: Not updated too often, can be complicated to set up if you're not too experienced with setting these things up.

## Running the Launcher and Configuring The Portal 2: Multiplayer Mod:

Once you've set up your networking, it's finally time to start the P2:MM launcher. Double-click the `.sh` or `.AppImage` to initiate the launcher. It may ask to give permission to execute. If double-clicking doesn't work, you must `chmod` the launcher executable with `chmod a+x` in your distribution's terminal. You might also have to execute the launcher using your distribution's terminal using `./P2MMLauncher.sh` or `./p2mm-#-*.AppImage` (# being the version number and * being the system architecture).

If the executable runs, you will be presented with an update dialogue if you've never run the mod. Click yes, and the launcher will download the latest ModFiles from the `main` branch of the P2:MM repository. If this ever fails, please refer to this [question](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/FAQ-(Frequently-Asked-Questions)#q-why-are-the-modfiles-still-downloading-after-awhilefailed-to-download) in our [FAQ](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/FAQ-(Frequently-Asked-Questions)). After it has finished you should now be presented with the Portal 2: Multiplayer Mod launcher main menu.

<img src="Wiki-Images/General-Installation-Guide-Photos/p2mmmainmenu.png" alt="P2:MM Main Menu" width="500"/>

### **P2:MM Menu Breakdown:**

Here is a breakdown of the P2:MM launcher main menu and a more in-depth explanation of some settings.

* Start Game: This button starts up P2:MM; it proceeds to mount the mod onto your Portal 2 installation and then automatically launches Portal 2. We recommend checking out the other options before starting the mod, though.

* Settings: Where the settings for both the launcher and the mod itself are. From versions `2.2.0` and newer, every setting is consolidated into "General Settings". Here are some of the settings in more detail. These aren't all the settings you can customize. More on that in [Deeper Configuration of Portal 2: Multiplayer Mod](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/Linux-Installation-Guide/#deeper-configuration-of-portal-2-multiplayer-mod).
  * Portal 2 Path: Where your path to Portal 2 is defined for the launcher to use. The launcher should be able to automatically grab the path of your Portal 2 installation (check this [info](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/FAQ-(Frequently-Asked-Questions)#q-why-does-it-say-the-game-path-is-invalid) if not). You can alter this if needed, but if it fails to find your manually set path, it will automatically try to locate the right path again.
  * Custom Launch Options (ONLY EXISTS IN `2.2.0`): Used to customize the launch options ran with Portal 2. This option can change the initial starting map and add other launch options. Currently, the Source launch options programmed to run with Portal 2 are `-novid -allowspectators -nosixense +developer 918612 +clear -conclearlog -usercon (Custom-Launch-Options)`. Not all Source launch options work for Portal 2, so use the VDC's "[Command line options](https://developer.valvesoftware.com/wiki/Command_line_options)" page for reference.
  * Encrypt CVars and SafeGuard: Enable these if you use P2:MM for a public server. These encrypt specific console commands that aren't usually protected by `sv_cheats` or similar. Typically, they are hidden from the autocomplete and used in some instances in menus and Portal 2 maps, but they can be executed by everyone, which can lead to trolling. NOTE: This can break some things as the process done before `2.2.0` isn't perfect or in a more controlled manner.
  * The Players Menu (called "Admins" in `2.2.0` and newer): This menu allows you to add yourself and other players as admins in your P2:MM play session. As the host, you will be given the highest permission level by default, but a prompt saying this will occur on every map load. You can add yourself if you want to turn off that message. You must input your username and Steam account Steam3 ID, only the last number part. You can get your ID using [SteamDB's Account Calculator](https://steamdb.info/calculator).

* Update: Use this to check for any ModFiles or launcher client updates. This button will also work to update from the 2.0 series to the 3.0 series whenever it is released.

* Manual Mounting: This is your go-to if you need to test mounting the mod but not running it.

* Workshop: Here, you can get the `changelevel` console command for a workshop map. That way, you don't need to find the workshop map that is locally downloaded on your system. You are required to have the workshop map downloaded for this to work.

* Resources: Menu to access links for our GitHub repository, Discord server, and wiki home page.

* Exit: No clue what this button does. Why don't you try it out? :)

### **Deeper Configuration of Portal 2: Multiplayer Mod**

As the Settings menu breakdown mentions, those aren't the only options you can customize. Two additional files are in the ModFiles directory, located in `~/.config/p2mm`. Their location assumes you said "Yes" to the update prompt when starting the launcher. If not, press the "Update" main menu button to download the ModFiles.

If you go deeper into the ModFiles directory, you can find all the files used by Portal 2, which the launcher mounts onto Portal 2. These files are mounted like a `portal2_dlc` folder, which Valve has hardcoded to overwrite any files in a numbered DLC folder below it and the `portal2` folder. The two additional files you can customize are `ModFiles\Portal 2\install_dlc\scripts\vscripts\multiplayermod\config.nut` and `ModFiles\Portal 2\install_dlc\cfg\listenserver.cfg`.

<img src="Wiki-Images/General-Installation-Guide-Photos/listenservercfgpreview.png" alt="listenserver.cfg Preview" width="700"/>

The first one contains many options that allow you to turn many mod features on or off, enable debugging options, and customize the music that plays in the coop lobby (`mp_coop_lobby_3`). You can also manually set the Admins if you don't do it in the launcher. Each config option has comments that go into detail about what it does. The second file is a file that is run every map change and map load. Here, you can type in console commands that you want to run every map change.

<img src="Wiki-Images/General-Installation-Guide-Photos/confignutpreview.png" alt="config.nut Preview" width="700"/>

## Starting The Portal 2: Multiplayer Mod and Inviting Players:

Congrats if you made it this far! Now it's time for the moment you've been waiting for! It's time to start the Portal 2: Multiplayer Mod! Go ahead and click the "Start Game" button on the main menu, and the mod will automatically mount its files onto Portal 2 and start up the game. You should soon see our custom loading screen as you load into the main coop lobby unless you have changed which map it starts on in the "Custom Launch Options" setting.

Once you're in the hub, you can now invite your clients. If you followed the [Port Forwarding](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/Linux-Installation-Guide/_edit#port-forwarding) section, you only need to give your public IP to your clients. You can get your public IP from your router's configuration menu or go to [What Is My IP](https://www.whatismyip.com/) to see your public IP. The clients must connect to your server through the Portal 2 console with `connect (your public IP)`. If you followed the [Networking Tool](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/Linux-Installation-Guide/_edit#networking-tool) section instead, give your clients the IP assigned to you with the networking tool you are using. The clients must connect to your server through the Portal 2 console with `connect (your assigned IP)`. If everything goes correctly, you should see players joining your P2:MM server!

<img src="Wiki-Images/General-Installation-Guide-Photos/playersjoinnedin.png" alt="Players Joined In" width="600"/>

## What To Do Next:

Now that you're in with your clients, what's there to do in the Portal 2: Multiplayer Mod?

**Chat Commands:**

P2:MM gives the host and clients access to a range of chat commands that can be executed by typing into chat starting with `!`. To see what commands you can access, type `!help` into the chat (press "T" to access it) and press enter. There will be a list of commands as well as what they do. Type `!help (command name)` if you want info on a specific command. These commands give you control over certain things, from changing your player model color to slapping players across the map to kicking any pesky players giving you trouble. Some of these commands also use targeting parameters, just like Minecraft. "@b" targets all Atlas/Blue team players, "@o" targets all P-Body/Orange/Red team players, and "@s" targets all single-player team players.

<img src="Wiki-Images/General-Installation-Guide-Photos/chatcommands!help.png" alt="Chat Commands !help" width="500"/>

**Starting The Multiplayer Gameplay:**

Assuming you started in the main lobby (`mp_coop_lobby_3`), you can do the regular cooperative campaign courses from there. But if you want to do the single-player campaign, you can use the chat command `!spchapter` to select a chapter in the single-player campaign to begin in. You can also use `changelevel` in the Portal 2 console instead to change to a specific map in the single-player campaign or any map in general. Using `changelevel` is also how you play workshop maps and that obscure extra map Valve made as a teaser for the movie *Super 8* (`e1912`). Please look at these FAQ questions for [single-player](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/FAQ-(Frequently-Asked-Questions)#q-how-do-i-play-single-player-maps) and [workshop](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/FAQ-(Frequently-Asked-Questions)#q-how-do-i-play-workshop-maps) content for more information.

<img src="Wiki-Images/General-Installation-Guide-Photos/workshopmapitmvcoop.png" alt="Workshop Map ITMVCoop" width="600"/>

## Optional Steam Art:

If you ever decide to add the launcher as a Non-Steam game on Steam to execute it from there, you'll likely notice the blandness of it without any Steam art. Don't worry though we got you covered with our own Steam artwork which you can download and set in Steam. Below are links and previews of each piece of Steam artwork. There are six backgrounds, but only one is shown.

[Grid Vertical](https://raw.githubusercontent.com/Portal-2-Multiplayer-Mod/P2MM-ART/main/Steam%20Artwork%20Assets/steam_P2MM_grid_vertical.png) Thank you Simmyono on Discord for this!

<img src="https://github.com/Portal-2-Multiplayer-Mod/P2MM-ART/blob/main/Steam%20Artwork%20Assets/steam_P2MM_grid_vertical.png?raw=true" alt="Grid Vertical" width="200"/>

[Grid Horizontal](https://raw.githubusercontent.com/Portal-2-Multiplayer-Mod/P2MM-ART/main/Steam%20Artwork%20Assets/steam_P2MM_grid_horizontal.png)

<img src="https://github.com/Portal-2-Multiplayer-Mod/P2MM-ART/blob/main/Steam%20Artwork%20Assets/steam_P2MM_grid_horizontal.png?raw=true" alt="Grid Horizontal" width="400"/>

[Background 1](https://raw.githubusercontent.com/Portal-2-Multiplayer-Mod/P2MM-ART/main/Steam%20Artwork%20Assets/steam_P2MM_background_1.png)

<img src="https://github.com/Portal-2-Multiplayer-Mod/P2MM-ART/blob/main/Steam%20Artwork%20Assets/steam_P2MM_background_1.png?raw=true" alt="Background 1" width="600"/>

[Logo/Icon](https://raw.githubusercontent.com/Portal-2-Multiplayer-Mod/P2MM-ART/main/Steam%20Artwork%20Assets/steam_P2MM_logo_icon.png) Logo Located At Bottom Left Of The Background And Icon Shown In Game List, Changing The Icon In Steam Doesn't Effect The Icon Of The Launcher

<img src="https://github.com/Portal-2-Multiplayer-Mod/P2MM-ART/blob/main/Steam%20Artwork%20Assets/steam_P2MM_logo_icon.png?raw=true" alt="Logo/Icon" width="200"/>

You can view all our artwork assets on GitHub in our [P2:MM Art repository](https://github.com/Portal-2-Multiplayer-Mod/P2MM-ART).

## Need Help?/Other Information

Please go check out the [FAQ](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/FAQ-(Frequently-Asked-Questions)) if you are having trouble before heading over to the #mod-help forum channel of our [Discord server](https://discord.com/invite/kW3nG6GKpF). You can also hang out to talk and see what other stuff we have cooking up. If you find any bugs or issues with the mod, please post an issue post in this GitHub Repository's [Issue](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/issues) section.

We also plan to have a new instructional setup video for the Portal 2: Multiplayer mod, which will primarily focus on only the latest version of P2:MM, `2.2.0`, and also go over the specific Steam Deck setup steps.

Wish to contribute to the Portal 2: Multiplayer Mod? Please go check out our [Contributions](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/Contribution-Guide) wiki page!

# I hope you enjoy playing The Portal 2: Multiplayer Mod! :D
