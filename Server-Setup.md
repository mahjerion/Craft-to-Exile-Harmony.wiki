For those of you who would like to play with your friends, I recommend hosting a dedicated server on your PC or purchasing a server from a server hosting company if your PC can't handle it. I do NOT recommend playing through Hamachi or on LAN in general. There are known issues with LAN.

<p align="center">
<a href="https://www.akliz.net/crafttoexile"><img width=35% src="https://raw.githubusercontent.com/mahjerion/Craft-to-Exile-Dissonance-Server/master/images/akliz/akliz%20button.png">
</p>

If you're looking to purchase a high-quality server, I recommend [Akliz](https://www.akliz.net/crafttoexile). Using my [affiliate link](https://www.akliz.net/crafttoexile), you can save 20% on your first month, and support me at the same time!

_Note: I recommend at least 3 GBs for your server if you're playing with a small group of friends._

### There is a temporary issue with the server files on CurseForge. When downloading the latest server files, you will need to get them from [Discord](https://discord.com/invite/cJS6ZHs)!

## Hosting A Server On Your PC
Hosting a server on your PC is easy! I've set it up to be mostly plug and play.
1. Download the [server files](https://www.curseforge.com/minecraft/modpacks/crafttoexileharmony/files).
1. Extract the contents of the server files into a folder.
1. If you're on Windows, run the 'start server.bat'. If you're on Linux or Mac, you can either create an .sh or .command file to run similar commands as the .bat (recommended), or you can run the 'fabric-server-launch.jar' (not recommended). For more instructions on how to create an .sh or .command file, see [here](https://docs.spongepowered.org/5.1.0/en/server/getting-started/launch-script.html). I recommend using the arguments included in the .bat file.
1. If you're having any trouble after following these instructions, check the [FAQ](https://github.com/mahjerion/Craft-to-Exile-Harmony/wiki/FAQ-Tech-Support). If you're still having trouble, come to [Discord](https://discord.com/invite/cJS6ZHs)!

## Hosting A Server Through [Akliz](https://www.akliz.net/crafttoexile)/Other Server Hosting Company
Hosting a server with Akliz is dead simple. It should be pretty easy with other companies too!
1. If you're hosting with Akliz, there's actually a short [video](https://www.youtube.com/watch?v=JAEH3_-QoJk&feature=emb_title) that shows you how to get started. It should be quite similar on other hosting sites that have automatic modpack setup features.
1. If you're looking to setup manually, or would like to configure some of your settings on the server, you will need [FileZilla](https://filezilla-project.org/).
1. Once you have FileZilla, find the FTP login information. You will be using this to actually access the server through FileZilla.
1. Connect to your server through FileZilla and you will see the contents of your server. Congratulations, you're in! Extract the contents of the [server files](https://www.curseforge.com/minecraft/modpacks/crafttoexileharmony/files) if you're manually installing it. You can now also edit config files and retrieve logs/crash reports!
1. If you're having any trouble after following these instructions, check the [FAQ](https://github.com/mahjerion/Craft-to-Exile-Harmony/wiki/FAQ-Tech-Support). If you're still having trouble, come to [Discord](https://discord.com/invite/cJS6ZHs)!

## Updating Your Server
1. If you're updating through Akliz, you can usually just update through their automated process without worries.
1. Before you update your server, it's recommended that you backup your world, server.properties, and any custom configurations first.
1. Delete the config, defaultconfig, global_data_pack, ma-chat, mods, and scripts folders in your server. In the case that Forge is also updated, you will also need to delete the libraries folder, and the forge .jar. Do NOT delete your world save and server.properties!
1. Copy the same folders and file you deleted from the step above from the new [server files](https://www.curseforge.com/minecraft/modpacks/crafttoexileharmony/files) into your server. We delete and copy because sometimes I remove files, and simply copying the new files over will not remove files that were meant to be deleted.
1. Alternatively, if you're hosting on your own PC, you can just [follow the steps](https://github.com/mahjerion/Craft-to-Exile-Harmony/wiki/Server-Setup#hosting-a-server-on-your-pc) to set up a new server, then move over your world save and server.properties.