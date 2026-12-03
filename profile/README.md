<div align="center">

<img src="https://raw.githubusercontent.com/One-Life-Hardcore/.github/main/profile/logo.png" width="110" alt="One Life Hardcore">

# One Life Hardcore

### A real hardcore Minecraft SMP, where death actually matters.

You only get one life. Build your base, explore the world, make allies, take risks and survive for as long as you can.
**Once you're dead, your journey is over.**

[![Players online](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.mcsrvstat.us%2F3%2Fplay.onelifehardcore.net&query=%24.players.online&suffix=%20online&label=players&color=22c55e&style=for-the-badge)](https://onelifehardcore.net)
[![Website](https://img.shields.io/website?url=https%3A%2F%2Fonelifehardcore.net&up_message=online&down_message=down&label=onelifehardcore.net&style=for-the-badge)](https://onelifehardcore.net)
[![Discord](https://img.shields.io/badge/Join%20the%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/xR55H8zGD4)

```
play.onelifehardcore.net
```
<sub>Java & Bedrock 26.3 · Bedrock port 19132 · other Java versions via ViaVersion</sub>

</div>

---

## 🎮 The servers

<table>
<tr>
<td width="50%" valign="top">

### ☠️ One Life Hardcore
The original. **Die once and you're out for good.** No respawns, no second chances, and strong anti-cheat so every
fight is fair.

[About the server →](https://onelifehardcore.net/onelifehardcore)

</td>
<td width="50%" valign="top">

### ⏳ Semi Hardcore
Hardcore with a second chance. **Die and you're banned for 2 weeks**, or go **Ironman** and keep it to one life.
It adds a custom world, 81 custom enchantments, levelled mobs, Blood Moons, zombie hordes, relics and 1,000+ advancements.

[About Semi Hardcore →](https://onelifehardcore.net/semihardcore)

</td>
</tr>
</table>

## 📊 By the numbers

<div align="center">

| 👥 Players | 💀 Deaths | ⛏️ Blocks mined | 🧭 Distance travelled | 🔌 Custom plugins |
| :---: | :---: | :---: | :---: | :---: |
| **1,600+** | **870+** | **3.8 M+** | **42,000+ km** | **38** |

</div>

## 🎬 One Life Jellyfin

Movie night for the community. **[jellyfin.onelifehardcore.net](https://jellyfin.onelifehardcore.net)** is our own streaming site:
a standard [Jellyfin](https://jellyfin.org) server, rebuilt on top to look and feel like Netflix. **No account needed**: open the
link and you're in.

<div align="center">
<img src="https://raw.githubusercontent.com/One-Life-Hardcore/.github/main/profile/jellyfin/home.jpg" width="820" alt="One Life Jellyfin home page">
</div>

### What we built on top of Jellyfin

<table>
<tr>
<td width="50%" valign="top">

**🏠 A new home page**<br>
A big banner that changes title every 15 seconds with a slow zoom and fade, then Continue Watching, Next Up,
*New in your library*, *Recommended*, *New movies*, *New series* and *Top rated*.

**🧭 Discover**<br>
Around 900 popular movies and shows, sorted into rows by genre. Each row slides through up to 5 pages, with page dots
and a *Show more* view for the full list.

**⬇️ Download in one click**<br>
Pick a movie, or just the seasons or episodes you want, and it's added to the library. Episodes become watchable
one by one while the rest of the season is still coming in. A live *Downloads* page shows progress, with pause,
resume and cancel.

</td>
<td width="50%" valign="top">

<img src="https://raw.githubusercontent.com/One-Life-Hardcore/.github/main/profile/jellyfin/discover.jpg" alt="Discover rows">

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="https://raw.githubusercontent.com/One-Life-Hardcore/.github/main/profile/jellyfin/popup.jpg" alt="Title popup">

</td>
<td width="50%" valign="top">

**🪟 Title popups**<br>
Every poster opens a popup over the page instead of a new page: Play or Resume, favorite, the episode list,
a season picker and *More like this*. Back takes you exactly where you were.

**📚 Library and search**<br>
Movies, Shows and Favorites as sliding rows, with downloads in progress at the front. A full-screen search
(press <kbd>/</kbd>) covers both the library and Discover.

**⚡ Fast and clean**<br>
Artwork is pre-sized on the server so posters appear instantly. The address bar stays clean, a refresh brings
you back to the same page, and Jellyfin's clutter (toolbars, folder counts, extra menus) is gone.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**▶️ A Netflix-style player**<br>
Big back button and title, ±5 seconds and play/pause in the middle of the screen, a scene preview when you hover
the timeline, one *Audio & Subtitles* menu, a vertical volume slider, previous/next episode next to the title,
and a picture that always fills the screen.

</td>
<td width="50%" valign="top">

<img src="https://raw.githubusercontent.com/One-Life-Hardcore/.github/main/profile/jellyfin/player.jpg" alt="Video player">

</td>
</tr>
</table>

<sub>How it works: nothing in Jellyfin itself is modified. Our nginx adds one script and one stylesheet to Jellyfin's web
app, and a small Python service handles the download buttons. Plain JavaScript and CSS, no build step.</sub>

[Open the site →](https://jellyfin.onelifehardcore.net)

## ✨ Built in-house

Almost everything you see in game and on the website is made by us: the death bans, the anti-combat-log, the
Lobby queue, teams, wills, ghosts, stat cards, item history, Blood Moons, the Discord bridge, the
[community wiki](https://onelifehardcore.net/wiki) and the staff dashboard.

<div align="center">

![Java](https://img.shields.io/badge/Java-f89820?style=flat-square&logo=openjdk&logoColor=white)
![Paper](https://img.shields.io/badge/Paper-ffffff?style=flat-square)
![Velocity](https://img.shields.io/badge/Velocity-1fa3ff?style=flat-square)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Jellyfin](https://img.shields.io/badge/Jellyfin-00A4DC?style=flat-square&logo=jellyfin&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

**[Website](https://onelifehardcore.net)** · **[Wiki](https://onelifehardcore.net/wiki)** · **[Network](https://onelifehardcore.net/server-info)** · **[Store](https://onelifehardcore.net/store)** · **[Jellyfin](https://jellyfin.onelifehardcore.net)** · **[Discord](https://discord.gg/xR55H8zGD4)**

</div>
