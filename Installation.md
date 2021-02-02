_Note: for any launcher you will need a valid Mojang Minecraft account. I will provide no support for cracked launchers._
_Note 2: for [Harmony], you do not need to "install Fabric". Jumploader is a mod bundled with the modpack that will install and run Fabric for you.

### I highly recommend the pasting the following arguments into your launcher, after the default args that come with your launcher, if any (make sure there are spaces between each argument):
> -XX:+UseG1GC -Dsun.rmi.dgc.server.gcInterval=2147483646 -XX:+UnlockExperimentalVMOptions -XX:G1NewSizePercent=20 -XX:G1ReservePercent=20 -XX:MaxGCPauseMillis=50 -XX:G1HeapRegionSize=32M

_Also, **experimentally**, and if you know how, you can change your launcher to use Java 11 instead of 8. This version of Minecraft is fully compatible with Java 11 and you will see great performance improvements. Note that this does not really work with the CurseForge launcher at the moment because they will continue to overwrite your Java settings. You can download AdoptOpenJDK 11 [here](https://adoptopenjdk.net/)._

## Installing with GDLauncher
1. Download and install [GDLauncher here](https://gdevs.io/).
1. Upon starting the launcher, you will be asked to log into your Minecraft account. GDLauncher also ensures that you have the correct version of Java and allocates an appropriate (4 GB) amount of RAM by default.
1. Click the '+' button in the bottom left to add a new instance.
1. Click 'Twitch' at the top of the window and search for Craft to Exile.
1. Download the latest version. GDLauncher will automatically set everything up for you.
1. After that, just click on the pack and you're ready to play!
<p align="center">
<img width=50% height=50% src="https://raw.githubusercontent.com/mahjerion/Craft-to-Exile-Dissonance-Server/master/images/gdinstallinstructionsfixed.png">
</p>

### Optional Steps: Changing from the Pre-Bundled Java 8 to Java 11
1. Download and install AdoptOpenJDK 11 [here](https://adoptopenjdk.net/). Make sure you have JDK 11 and not 15. The default installation is fine.
1. Click on settings (gear icon, top right), and select 'Java'.
1. Click 'Run Java Setup again' and select 'Manual Setup'.
1. Locate and select your **java.exe** (not **javaw.exe**) that you just installed. Make sure it's JDK 11 and not 8 or 15! It will probably be here: _C:\Program Files\AdoptOpenJDK\jdk-11.X.XX.X-hotspot\bin_
1. That's it! Also be sure to apply the custom arguments in the same Java settings page on your launcher. The arguments can be found at the top of this installation page, and the Java Custom Arguments box can be found at the bottom of the launcher Java settings page.

## Installing with CurseForge
The CurseForge desktop app is relatively new program on the Overwolf platform. This will be replacing the old Twitch App.
1. Download and install [CurseForge here](https://curseforge.overwolf.com/).
1. Upon starting CurseForge, you will see a number of games. Click 'Minecraft'.
1. Choose where you want to save your instances and press 'continue'.
1. 'Browse Modpacks' and search "Craft to Exile". You will see the Craft to Exile modpacks. Press 'install' for whichever version you prefer.
1. You can now go back to 'My Modpacks' to view the packs you have installed. This is also where you will be launching the game from.
1. Press 'Play' to launch the game!
1. The first time you launch the modpack, CurseForge will install all the necessary components for you, then will ask you to log into your Minecraft account.
<p align="center"><img width=50% height=50% src="https://raw.githubusercontent.com/mahjerion/Craft-to-Exile-Dissonance-Server/master/images/cfinstallation.png"></p>
<p align="center"><img width=50% height=50% src="https://raw.githubusercontent.com/mahjerion/Craft-to-Exile-Dissonance-Server/master/images/cfinstrallation2.png"></p>

## Installing with MultiMC

1. Download and install [MultiMC here](https://multimc.org/).
1. Head to the files tab of Craft to Exile [Harmony] on CurseForge [here](https://www.curseforge.com/minecraft/modpacks/crafttoexileharmony/files).
1. Click on the main file and **download** (don't install) it. You should end up with a zip file.
1. Open MultiMC, and if you haven't already, select the language and Java (ensure you're using 64-bit) location. Also set your RAM usage here (recommended max of about 4 GB).
1. Click 'Add Instance' in the top left, and then Import from zip on the left. Select your zip file you downloaded from CurseForge.
1. Launch the pack from the right side bar and it should prompt you to add your Minecraft account (log in).
1. Launch the game!
<p align="center"><img width=50% height=50% src="https://i.imgur.com/IzG0tO6.png"></p>