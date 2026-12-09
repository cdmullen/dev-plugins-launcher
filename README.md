# Dev Plugins Launcher

RuneLite plugins still in development, before they reach the Plugin Hub.

**[Download DevPluginsLauncher.exe](https://github.com/cdmullen/dev-plugins-launcher/releases/latest/download/DevPluginsLauncher.exe)**
and double-click it. It updates itself and the plugins every time it opens.

On Linux or a Steam Deck, download
**[DevPluginsLauncher-linux-x64](https://github.com/cdmullen/dev-plugins-launcher/releases/latest/download/DevPluginsLauncher-linux-x64)** instead (see [Steam Deck and Linux](#steam-deck-and-linux)).

## First time

1. If Windows says it protected your PC, choose **More info**, then **Run anyway**. It only asks once.
2. Tick the plugins you want and press **Play**.
3. To log in, click the Jagex account button in the client's sidebar and sign in on Jagex's page.

No RuneLite installed? The launcher offers to download Java first. Installing RuneLite from runelite.net avoids that.

## Steam Deck and Linux

1. On a Steam Deck, switch to **Desktop Mode** (Steam button, Power, Switch to Desktop).
2. Download **DevPluginsLauncher-linux-x64** with the link above.
3. Make it runnable once: in the file manager, right-click it, **Properties**, **Permissions**, tick
   **Is executable**, then **OK**. (In a terminal: `chmod +x DevPluginsLauncher-linux-x64`.)
4. Double-click it. The first time Play is pressed, it offers to download Java (about 45 MB) into its own folder.
5. The Jagex account sign-in window needs WebKitGTK, which SteamOS doesn't have. The first time Play is pressed, the
   launcher offers to install Flathub's GNOME runtime (about 415 MB, once), which has it; only the sign-in window runs
   in it. Choose **Install**, then click the Jagex account button in the client's sidebar and **Add Jagex Account**.
   Other Linux systems with `webkit2gtk-4.1` installed skip this.

After it has opened once, it's in the app menu under **Games** with its logo, so there's no need to find the file
again. If you move the file, open it once from its new place and the menu follows it.

To start it from Game Mode, add it to Steam in Desktop Mode: Steam, **Games**, **Add a Non-Steam Game to My Library**,
tick **Dev Plugins Launcher**, and **Add Selected Programs**. If it isn't in the list, choose **Browse** and pick the
file. Desktop Mode is the simpler place to use it; in Game Mode, Steam + X brings up the keyboard for typing.

It works for 64-bit Intel and AMD Linux (every Steam Deck); it uses the RuneLite settings of Bolt or of RuneLite from Flathub, whichever was played last.

## Good to know

- These builds haven't been through the Plugin Hub's review. Use them at your own risk.
- It shares your normal RuneLite settings, so avoid changing settings while both are open.
- Logs and downloads are in `%LOCALAPPDATA%\DevPluginsLauncher` on Windows and `~/.local/share/DevPluginsLauncher` on
  Linux (**Open folder** in the launcher). Delete that folder and the launcher file to remove it.
