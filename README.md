![Better Server List](docs/img/page/title.png)

<p align="center">
  <a href="https://www.curseforge.com/minecraft/mc-mods/better-server-list"><img src="https://img.shields.io/curseforge/dt/1762891?style=flat-square&logo=curseforge&logoColor=white&label=downloads&color=F16436" alt="CurseForge downloads"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/better-server-list/files"><img src="https://img.shields.io/badge/Minecraft-26.1%20--%2026.4-62B47A?style=flat-square" alt="Minecraft 26.1 to 26.4"></a>
  <img src="https://img.shields.io/badge/loaders-Fabric%2C%20Forge%2C%20NeoForge-1E88E5?style=flat-square" alt="Fabric, Forge, NeoForge">
  <img src="https://img.shields.io/badge/side-client%20only-8E44AD?style=flat-square" alt="Client only">
  <img src="https://img.shields.io/badge/Java-25-E76F00?style=flat-square&logo=openjdk&logoColor=white" alt="Java 25">
  <a href="https://www.curseforge.com/minecraft/mc-mods/mycel"><img src="https://img.shields.io/badge/requires-Mycel-F16436?style=flat-square&logo=curseforge&logoColor=white" alt="Requires Mycel"></a>
  <a href="https://wiki.mycelium-gg.org/betterserverlist/"><img src="https://img.shields.io/badge/docs-wiki-0A7BBB?style=flat-square" alt="Docs on the wiki"></a>
  <a href="https://github.com/MyCelium-GG/Better-Server-List/blob/main/LICENSE"><img src="https://img.shields.io/github/license/MyCelium-GG/Better-Server-List?style=flat-square&color=F2C14E" alt="License"></a>
</p>

<p align="center">
  <a href="https://wiki.mycelium-gg.org/betterserverlist/"><img src="docs/img/page/b-wiki.png" alt="Wiki" height="45"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/mycel"><img src="docs/img/page/b-mycel.png" alt="Get Mycel" height="45"></a>
</p>

![What it does](docs/img/page/h-what-it-does.png)

Minecraft puts all your servers in one long list, and the only tools are two small arrows. With ten servers that's annoying, with fifty it's a mess. Better Server List turns the multiplayer screen into something you can organize.

![Lists and categories](docs/img/page/h-lists-and-categories.png)

Make as many lists as you want, for example Favorites, Modded and Events. Inside a list you sort servers into colored categories that fold open and closed, and pin the ones you play most to the top.

Everything works with drag and drop: up and down, into a category, or onto another list. Hold Ctrl to copy a server instead of moving it. Right-click a server for everything else.

![Find any server](docs/img/page/h-find-any-server.png)

Just start typing. The search looks at names, addresses, messages of the day, your notes and categories. You can sort by name, players, ping or when you last played, and hide servers that are offline.

![Notes and history](docs/img/page/h-notes-and-history.png)

Write a note on any server, like "survival with Sam" or "needs version 26.2". You also see when you last played there and how often.

You can copy a whole list as text to share it with friends, and paste servers from the clipboard.

![Safe to try](docs/img/page/h-safe-to-try.png)

Your servers are brought over on the first start, and Minecraft's own list is kept up to date. If you remove the mod, nothing is lost. The **Vanilla** button opens the normal screen at any time.

![How to install](docs/img/page/h-how-to-install.png)

Put Better Server List and Mycel, the small library all our mods use, into your mods folder. On Fabric you also need Fabric API. It runs only in your own game, so it works on every server.

- **Minecraft**: 26.1 to 26.4
- **Loaders**: Fabric, Forge and NeoForge
- **Java**: 25
- **Languages**: English, German, Spanish, French, Dutch, Brazilian Portuguese, Russian, Polish, Italian, Japanese, Simplified Chinese

![Settings](docs/img/page/h-settings.png)

The settings are in `config/betterserverlist.json`. You can also change them in game: from the mod list, on Fabric with Mod Menu, or with `/mycel set betterserverlist`.

| Key | Default | What it does |
| --- | --- | --- |
| `enabled` | `true` | Master switch. Set it to `false` and Multiplayer opens the vanilla screen until you flip it back. Your lists are kept. |
| `replaceScreen` | `true` | Open Better Server List instead of the vanilla multiplayer screen. With `false` you get the vanilla screen with a Better list button in its corner, so you choose each time. |
| `showLan` | `true` | Look for LAN worlds on your network and list them at the bottom. Takes effect the next time the screen opens. |
| `confirmDelete` | `true` | Ask before deleting a server, a category or a list. Turn it off if you trust your clicks. |
| `debug` | `false` | Write loading, saving, syncing and screen swaps to the game log (lines tagged `[debug]`). Handy when reporting a problem; leave it off otherwise. |

![Anonymous stats](docs/img/page/h-anonymous-stats.png)

Better Server List can send anonymous stats and errors in its own code. In your own game a screen asks you first, and nothing is sent before you agree. On servers it is on unless the owner sets `shareStats` and `shareErrors` to `false` in `config/mycel.json`. Nothing is sent on the very first start. [What is sent](https://wiki.mycelium-gg.org/privacy#stats-betterserverlist)

Every detail is on the wiki.

<p align="center">
  <a href="https://wiki.mycelium-gg.org/betterserverlist/"><img src="docs/img/page/b-wiki.png" alt="Wiki" height="45"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/mycel"><img src="docs/img/page/b-mycel.png" alt="Get Mycel" height="45"></a>
</p>

![More from MyCelium](docs/img/page/h-more-from-mycelium.png)

<p align="center">
  <a href="https://www.curseforge.com/minecraft/mc-mods/item-highlighter-mod"><img src="docs/img/page/b-itemhighlighter.png" alt="ItemHighlighter" height="45"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/dark-mode"><img src="docs/img/page/b-dark-mode.png" alt="Dark Mode" height="45"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/f3-keybinds"><img src="docs/img/page/b-f3-keybinds.png" alt="F3 Keybinds" height="45"></a>
</p>
