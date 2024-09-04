# Steam Deck Installation Guide

**Only the host must install the Portal 2: Multiplayer Mod! While Steam Deck/Steam OS 3.0 is based off of Arch Linux, and there is a Linux installation guide, please follow this guide though for the specific things in setting up P2:MM on Steam Deck.**

<img src="Wiki-Images/Steam-Deck-Installation-Guide/p2mmsteamdeck.png" alt="P2:MM Steam Deck" width="600"/>

Installing for Steam Deck is as follows:

1. [Download The Launcher Executable and xclip/wl-clipboard Through Pacman](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/Steam-Deck-Installation-Guide#download-the-launcher-executable)
2. [Setup Network Or Software to Allow Clients To Connect](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/Steam-Deck-Installation-Guide#setup-network-or-software-to-allow-clients-to-connect)
3. [Running the Launcher and Configuring The Portal 2: Multiplayer Mod](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/Steam-Deck-Installation-Guide#running-the-launcher-and-configuring-the-portal-2-multiplayer-mod)
4. [Setting Up Controls, Starting The Portal 2: Multiplayer Mod, and Inviting Players](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/Steam-Deck-Installation-Guide#setting-up-controls-starting-the-portal-2-multiplayer-mod-and-inviting-players)

After Installation Information:

* [What To Do Next](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/Steam-Deck-Installation-Guide#what-to-do-next)
* [Need Help?/Other Information](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/Steam-Deck-Installation-Guide#need-helpother-information)

This guide will break down each step into more detail for you to understand how to set up and use the mod. This guide differs from the Windows and Linux ones because it has parts specific toward Steam Deck. The Portal 2: Multiplayer Mod will be referred also as P2:MM in this guide.

## IMPORANT:
We do not have a compiled `.so` of the mods plugin so you will need to run Portal 2 with Proton or equivalent for the mod to load. If you know how to get signatures and byte patches for the Linux version of Portal 2, we need help adding them so we can have a Linux version of the plugin. Feel free to let us know if you want to help in our Discord server or make a fork of the plugins repository. https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod-Plugin

## Download The Launcher Executable and xclip/wl-clipboard Through Pacman

First things first, you need to go into Desktop Mode on your Steam Deck. Open up the Steam menu by pressing the Steam button on your Steam Deck, select "Power", then select "Switch to Desktop". You will now be transported to the KDE X11 desktop environment.

You will need to have `xclip` both `wl-clipboard` installed if you want to paste into input prompts and get the workshop `changelevel` command copied to your clipboard. Why both is because the Steam Deck's Desktop mode is a KDE X11 environment but Gaming Mode is built off of gamescope which is Valve's own made compatibility tool ported from steamcompmgr, its essentially XWayland. While gamescope is designed to handle both X11 and Wayland calls, they are both installed as a just in case measure.

Open SteamOS's terminal Konsole and make sure you have a password set with `passwd`, set the password if necessary. Before you can install `xclip` and `wl-clipboard`, you need to disable SteamOS's read-only flag with `sudo steamos-readonly disable`, give the password you set with `passwd` when prompted. Install xclip and wl-clipboard using `sudo pacman -S xclip wl-clipboard`, say yes to installation when prompted.

Now it's time to get the launcher, download the launcher [here](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/releases/latest) for your Steam Deck system. You need to get the `.AppImage` thats for `x86_64`.

If you want to compile or run directly from the source code instead, please follow the start of our [Contributions](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/Contribution-Guide) wiki guide.

<img src="Wiki-Images/General-Installation-Guide-Photos/latestdownloadpage.png" alt="Latest Download Page" width="600"/>

## Setup Network Or Software to Allow Clients To Connect

Before starting the launcher, you should set up your network to allow clients to access your P2:MM play session. Setting up your network can be done in two ways: port forwarding through your router’s configuration interface or using a networking tool like Hamachi or something similar. You do not need to do both.

### Networking Tool

playit.gg and Hamachi are some networking tools for Linux we recommend that can help simplify this process if you do not know how, don't have the will, or are uncomfortable opening your router port for people to connect. We won't involve instructions on how to each set these up as those programs are either straightforward or have their own guides on how to set them up. All you need to know is that the ports Portal 2 uses are 27015 and 27016, and the protocol used is UDP.

**Pros and Cons With Each Recommended Networking Tool:**

* [playit.gg](https://playit.gg/): **We recommend this networking tool for P2MM for easy setup and its in-general reliability.**
  * Pros: Easy setup and has connections go through their secure servers before connecting to you. _Only the host needs the application._
  * Cons: You can only configure settings on their website. Because a connection goes through their servers before getting to you, there might be lag or more latency than a more direct connection.
* [Hamachi](https://vpn.net/):
  * Pros: Works seamlessly with P2:MM and lets you create private network lobbies connected through a password. Lobbies are also direct connections, meaning less lag then if you were to use PlayIt.
  * Cons: Not updated too often. Everyone needs the application installed to connect to your server.

### Port Forwarding

$\color{hsl(0,100%,50%)}{\textsf{If you use this method, your server will be accessible by server browsers!}}$

### Currently broken as of 8/10/24 due to the [No Steam Logon](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/FAQ-%28Frequently-Asked-Questions%29/_edit#steam-no-logon) issue.

Port forwarding can be challenging for those who are not experienced with network configuration. Every router has a different GUI and configuration menu, so we do not have an exact guide on how to port forward. Looking up your router's model with "port forwarding" should help you figure out what to do with your router. Typically, the port forwarding menu is in the advanced setting sections of the router's configuration menu.

Once you’ve found the menu, you must get your local IPv4 address. There are multiple ways you can find your IPv4 on Steam Deck, the way we recommend is using Konsole. Open Konsole then type in `ip -4 -c -o address` and press enter. This will output only IPv4 addresses coloring them and also outputting them along side which IPv4 is associated with which network adapters your Steam Deck has. Find the network adapter you’re using for your internet connection and get the IPv4 from that device. An example of this is in the image below.

<img src="Wiki-Images/Linux-Installation-Guide/linuxipexample.png" alt="Linux IP Example" width="700"/>

Take your local IP address and stick it in where you give your local IP address that needs to be port forwarded. The ports Portal 2 uses are 27015 and 27016, and the protocol used is UDP. Below is an example of a port forwarding configuration for P2:MM.

<img src="Wiki-Images/General-Installation-Guide-Photos/portforwardconfig.png" alt="Port Forwarding Config" width="500"/>

## Running the Launcher and Configuring The Portal 2: Multiplayer Mod

Once you’ve set up your networking, you will need to add the P2:MM AppImage to Steam, that way you can play the mod in Gaming Mode. Simply open up Steam and add the executable as a Non-Steam Game. Once that's done you should double click the `.AppImage` to start up the launcher, it will ask to give permissions to execute. If double clicking doesn't work you need to `chmod` the launcher executable with `chmod a+x` in Konsole. You might have to also execute the launcher using Konsole using  `./p2mm-#-x86_64.AppImage` (# being the version number). So why not execute it through Steam if you've just added it there? [Here's the answer to that in the FAQ.](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/FAQ-(Frequently-Asked-Questions)#220-and-newer-only-starting-appimage-first-time-using-steam)

If the executable runs, you will be presented with an update dialogue if you’ve never run the mod. Click yes, and the launcher will download the latest ModFiles from the `main` branch of the P2:MM repository. If this ever fails, please refer to this [question](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/FAQ-(Frequently-Asked-Questions)#q-why-are-the-modfiles-still-downloading-after-awhilefailed-to-download) in our FAQ. After it has finished you should now be presented with the Portal 2: Multiplayer Mod launcher main menu.

<img src="Wiki-Images/Steam-Deck-Installation-Guide/p2mmmainmenusteamdeck.png" alt="P2:MM Main Menu Steam Deck" width="500"/>

### P2:MM Menu Breakdown

Here is a breakdown of the P2:MM launcher main menu and a more in-depth explanation of some settings.

* Start Game: This button starts up P2:MM; it proceeds to mount the mod onto your Portal 2 installation and then automatically launches Portal 2. We recommend checking out the other options before starting the mod, though.

* Settings: Where the settings for both the launcher and the mod itself are. Here are some of the settings in more detail. These aren’t all the settings you can customize. More on that in [Deeper Configuration of Portal 2: Multiplayer Mod](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/Windows-Installation-Guide/#deeper-configuration-of-portal-2-multiplayer-mod).
  * Custom Launch Options: Used to customize the launch options ran with Portal 2. This option can change the initial starting map and add other launch options. Currently, the Source launch options programmed to run with Portal 2 are `-novid -allowspectators -nosixense +clear -conclearlog -usercon (Custom-Launch-Options)`. Not all Source launch options work for Portal 2, so use the VDC’s [Command line options](https://developer.valvesoftware.com/wiki/Command_line_options) page for reference.
  * Portal 2 Path: Where your path to Portal 2 is defined for the launcher to use. The launcher should be able to automatically grab the path of your Portal 2 installation (check this [info](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/FAQ-(Frequently-Asked-Questions)#q-why-does-it-say-the-game-path-is-invalid) if not). You can alter this if needed, but if it fails to find your manually set path, it will automatically try to locate the right path again.
  * The Admins Menu: This menu allows you to add yourself and other players as admins in your P2:MM play session. As the host, you will be given the highest permission level by default, but a prompt saying this will occur on every map load. You can add yourself if you want to turn off that message. You must input your username and Steam account Steam3 ID, only the last number part. You can get your ID using [SteamDB’s Account Calculator](https://steamdb.info/calculator).

* Update: Use this to check for any ModFiles or launcher client updates.

* Manual Mounting: This is your go-to if you need to test mounting the mod but not running it.

* Workshop: Here, you can get the `changelevel` console command for a workshop map. That way, you don’t need to find the workshop map that is locally downloaded on your system. You need to have the workshop map downloaded for this to work.

* Resources: Menu to access links for our GitHub repository, Discord server, and wiki home page.

* Exit: No clue what this button does. Why don’t you try it out? :)

### Deeper Configuration of Portal 2: Multiplayer Mod

As the Settings menu breakdown mentions, those aren’t the only options you can customize. There is one additional file in the ModFiles directory, which are located in `~/home/deck/Documents/p2mm`. The ModFiles folder will only be there if you said "Yes" to the update prompt when starting the launcher to download the ModFiles. If not, press the "Update" main menu button to download the ModFiles.

If you go deeper into the ModFiles directory, you can find all the files which the launcher mounts onto Portal 2. The additional file you can customize is `ModFiles/Portal 2/install_dlc/scripts/vscripts/multiplayermod/config.nut`.

<img src="Wiki-Images/General-Installation-Guide-Photos/confignutpreview.png" alt="config.nut Preview" width="700"/>

The config file contains many options that allow you to turn many mod features on or off, enable debugging options, and customize the music that plays in the cooperative lobby (`mp_coop_lobby_3` only). You can also manually set the Admins if you don’t do it in the launcher. Each config option has comments that go into detail about what it does.

## Setting Up Controls, Starting The Portal 2: Multiplayer Mod, and Inviting Players

Congrats if you made it this far! Next, you must decide whether to play the mod in Gaming Mode or Desktop Mode. Unfortunately, neither works equally due to how Valve set up the Steam Decks control scheme for Desktop Mode. A keyboard and mouse in Desktop Mode works fine, but the Steam Decks buttons won't work correctly for input prompts and basic menu navigation. In Gaming Mode, we have made specific GUI and setup controls to accommodate the Steam Deck, although you still can use a keyboard and mouse in Gaming Mode.

If you plan to use P2:MM in just Desktop Mode or Gaming Mode with keyboard and mouse, you can skip this. But if you also want to use it in Gaming Mode, you must set up the control scheme for the launcher to work correctly. Below is the control scheme and which button is assigned to what for the launcher to work. The "Paste" button on the on-screen keyboard for the Steam Deck while in input prompts doesn't work correctly with the launcher's GUI system, so the right arrow button on the on-screen keyboard is used to paste into input prompts.

<img src="Wiki-Images/Steam-Deck-Installation-Guide/sdcontrolsetup.png" alt="Steam Deck Control Setup" width="700"/><p></p>

Once the controls are working, it's time to start the mod! Go ahead and click the "Start Game" button on the main menu, and the mod will automatically mount its files onto Portal 2 and start up the game. You should soon see our custom loading screen as you load into the main coop lobby unless you have changed which map it starts on in the "Custom Launch Options" setting.

Once you’re in the hub, you can now invite your clients. If you followed the [Port Forwarding](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/Steam-Deck-Installation-Guide/#port-forwarding) section, you only need to give your public IP to your clients. You can get your public IP from your router’s configuration menu or go to [What Is My IP](https://www.whatismyip.com/) to see your public IP. The clients must connect to your server through the Portal 2 console with `connect (your public IP)`. If you followed the [Networking Tool](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/Steam-Deck-Installation-Guide/networking-tool) section instead, give your clients the IP assigned to you with the networking tool you are using. The clients must connect to your server through the Portal 2 console with `connect (your assigned IP)`. If everything goes correctly, you should see players joining your P2:MM server!

<img src="Wiki-Images/General-Installation-Guide-Photos/playersjoinnedin.png" alt="Players Joined In" width="600"/>

## What To Do Next

Now that you’re in with your clients, what’s there to do in the Portal 2: Multiplayer Mod?

**Chat Commands:**

P2:MM gives the host and clients access to a range of chat commands that can be executed by typing into chat starting with `!`. To see what commands you can access, type `!help` into the chat (press "T" to access it) and press enter. There will be a list of commands as well as what they do. Type `!help (command name)` if you want info on a specific command. These commands give you control over certain things, from changing your player model color to slapping players across the map to kicking any pesky players giving you trouble. Some of these commands also use targeting parameters, just like Minecraft. "@a" targets all players, "@b" targets all Atlas/Blue team players, "@o" targets all P-Body/Orange/Red team players, and "@s" targets all single-player team players.

<img src="Wiki-Images/General-Installation-Guide-Photos/chatcommands!help.png" alt="Chat Commands !help" width="500"/>

**Starting The Multiplayer Gameplay:**

Assuming you started in the main lobby (`mp_coop_lobby_3`), you can do the regular cooperative campaign courses from there. But if you want to do the single-player campaign, you can use the chat command `!spchapter` to select a chapter in the single-player campaign to begin in. You can also use `changelevel` in the Portal 2 console instead to change to a specific map in the single-player campaign or any map in general. Using `changelevel` is also how you play workshop maps and that obscure extra map Valve made as a teaser for the movie *Super 8* (`e1912`). Please look at these FAQ questions for [single-player](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/FAQ-(Frequently-Asked-Questions)#q-how-do-i-play-single-player-maps) and [workshop](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/FAQ-(Frequently-Asked-Questions)#q-how-do-i-play-workshop-maps) content for more information.

<img src="Wiki-Images/General-Installation-Guide-Photos/workshopmapitmvcoop.png" alt="Workshop Map ITMVCoop" width="600"/>

## Optional Steam Art

If you ever decide to add the launcher as a Non-Steam game on Steam in order to execute it from there, you'll most likely notice the blandness of it without any Steam art. Don't worry though we got you covered with our own Steam artwork which you can download and set in Steam. Below are links and previews of each piece of Steam artwork, there are six backgrounds but only one is shown. You can view all our artwork assets in our [P2:MM Art repository](https://github.com/Portal-2-Multiplayer-Mod/P2MM-ART) on GitHub.

[Grid Vertical](https://raw.githubusercontent.com/Portal-2-Multiplayer-Mod/P2MM-ART/main/Steam%20Artwork%20Assets/steam_P2MM_grid_vertical.png) Thank you Simmyono on Discord for this!

<img src="https://github.com/Portal-2-Multiplayer-Mod/P2MM-ART/blob/main/Steam%20Artwork%20Assets/steam_P2MM_grid_vertical.png?raw=true" alt="Grid Vertical" width="200"/>

[Grid Horizontal](https://raw.githubusercontent.com/Portal-2-Multiplayer-Mod/P2MM-ART/main/Steam%20Artwork%20Assets/steam_P2MM_grid_horizontal.png)

<img src="https://github.com/Portal-2-Multiplayer-Mod/P2MM-ART/blob/main/Steam%20Artwork%20Assets/steam_P2MM_grid_horizontal.png?raw=true" alt="Grid Horizontal" width="400"/>

[Background 1](https://raw.githubusercontent.com/Portal-2-Multiplayer-Mod/P2MM-ART/main/Steam%20Artwork%20Assets/steam_P2MM_background_1.png) More backgrounds in the [P2:MM art repository](https://github.com/Portal-2-Multiplayer-Mod/P2MM-ART).

<img src="https://github.com/Portal-2-Multiplayer-Mod/P2MM-ART/blob/main/Steam%20Artwork%20Assets/steam_P2MM_background_1.png?raw=true" alt="Background 1" width="600"/>

[Logo/Icon](https://raw.githubusercontent.com/Portal-2-Multiplayer-Mod/P2MM-ART/main/Steam%20Artwork%20Assets/steam_P2MM_logo_icon.png) Logo located at bottom left of the background and icon shown in game list. Changing the icon in Steam doesn't effect the icon of the launcher.

<img src="https://github.com/Portal-2-Multiplayer-Mod/P2MM-ART/blob/main/Steam%20Artwork%20Assets/steam_P2MM_logo_icon.png?raw=true" alt="Logo/Icon" width="200"/>

## Need Help?/Other Information

Please go check out the [FAQ](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/FAQ-(Frequently-Asked-Questions)) if you are having trouble before heading over to the #mod-help forum channel of our [Discord server](https://discord.com/invite/kW3nG6GKpF). You can also hang out to talk and see what other stuff we have cooking up. If you find any bugs or issues with the mod, please post an issue post in this GitHub Repository’s [Issue](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/issues) section.

We also plan to have a new instructional setup video for the Portal 2: Multiplayer mod, which will primarily focus on only the latest version of P2:MM and also go over the specific Steam Deck setup steps.

Wish to contribute to the Portal 2: Multiplayer Mod? Please go check out our [Contributions](https://github.com/Portal-2-Multiplayer-Mod/Portal-2-Multiplayer-Mod/wiki/Contribution-Guide) wiki page!

# We Hope You Enjoy Playing The Portal 2: Multiplayer Mod! :D
