# BetterPhoenix

BetterPhoenix is a client mod for Discord Phoenix, Discord's new native desktop client. It adds plugins, themes and settings that stock Discord does not have, all managed from a BetterPhoenix section inside Discord's own settings. If you have used Vencord or BetterDiscord, it is the same idea for Phoenix.

BetterPhoenix never changes Discord's files. It starts Discord with the mod loaded, so a Discord update does not undo it, and starting Discord the normal way gives you stock Discord.

**[Download for Windows (x86-64)](https://dl.ai-slave.pro/latest/BetterPhoenix-windows-x86_64.zip)** · [All releases](https://github.com/Lucy-is-Juicy/BetterPhoenix/releases) · [Discord server](https://discord.gg/sZPpPbTgkK)

## Install

1. Close Discord.
2. Download the zip above and unzip it anywhere.
3. Double-click `BetterPhoenix.cmd`. The first run installs BetterPhoenix into `%LOCALAPPDATA%\BetterPhoenix`, adds Start Menu and Desktop shortcuts, and downloads the loader. If Discord Phoenix is not installed, it offers to install it for you.
4. From then on, start Discord with the **BetterPhoenix** shortcut. You can delete the unzipped folder.
5. In Discord, open Settings, then **BetterPhoenix**, and install the plugins you want from the **Plugin Browser**. None are installed until you pick them. The zip also carries every plugin in its `plugins` folder, for **Install from File**.

If Windows SmartScreen warns about the launcher, choose **More info**, then **Run anyway**. BetterPhoenix updates itself after that, and plugin updates are applied from its settings.

To check a download, compare it with the checksum published beside it (the same link with `.sha256` added):

```powershell
Get-FileHash BetterPhoenix-windows-x86_64.zip -Algorithm SHA256
```

To remove BetterPhoenix, run `%LOCALAPPDATA%\BetterPhoenix\betterphoenix.exe --uninstall`. That removes the shortcuts and BetterPhoenix's own folder, and leaves Discord and your login alone.

## What BetterPhoenix adds to Discord

### Inside Discord

- **A BetterPhoenix section in Settings**, at the top of the settings sidebar, split into Appearance, System, Developer and Help pages.
- **Plugins page**: turn each plugin on or off, change its settings, see what it is allowed to reach, update it, or remove it.
- **Plugin Browser**: install any of the plugins below with one click.
- **Install from File and Install from URL**: add a plugin of your own from a `.js` or `.wasm` file or an HTTPS link.
- **Themes**: import `.theme.css` themes, or pick one in the theme browser, which lists the community themes of [Ultracord](https://ultracord.dev/) with search, a dark and light filter and a preview of each one. Animated shader backgrounds are supported too.
- **Server list at the top or bottom**: move the server list from the left into a row along the top or bottom of the window, with its own height, icon size, spacing, alignment and direction. Every size can also be set to an exact number of pixels.
- **User panel layout**: put Mute, Deafen, Settings and the plugins' buttons beside your name, or on a row of their own above or below it.
- **Updater**: checks for new versions of BetterPhoenix and its plugins and applies them, and offers the Discord build BetterPhoenix was tested with.
- **Startup options**: start BetterPhoenix when you sign in to Windows, optionally minimized to the tray. Discord's own "Open on startup" switch keeps working.
- **Safe mode**: restart Discord without plugins from settings when a plugin misbehaves. The **BetterPhoenix (access gate only)** shortcut also starts Discord with no plugins at all.
- **Patch health**: when a Discord update breaks part of BetterPhoenix, that part turns itself off and settings name what is off, while the rest keeps working.
- **Staff unlock** (optional): shows Discord's staff-only settings, experiments and developer menus.
- **DevTools**: `Ctrl+Shift+X` opens a console that shows plugin logs and runs JavaScript, and a network view of Discord's API requests (tokens masked).

### Plugins

Install them from the Plugin Browser in Settings, BetterPhoenix. Each one asks only for the access it needs, and its page shows what that is.

**Messages**

| Plugin | What it does |
|---|---|
| Anonymise File Names | Gives your uploaded files random names, keeping their extensions |
| Block Keywords | Hides messages containing words or patterns you choose |
| Clean Chat | Hides system messages such as joins, boosts, pins, threads and follows |
| Clear URLs | Removes tracking parameters from links you send and receive |
| Ctrl Enter Send | Enter starts a new line and Ctrl+Enter sends |
| DeArrow | Replaces YouTube titles and thumbnails in embeds using DeArrow |
| Emoji Spam | Reacts to a message with a series of emojis, or spells a word in letter emojis |
| Fix Embeds | Rewrites X/Twitter, Instagram, TikTok and other links so their embeds work |
| Ghost Ping Logger | Tells you when a message that pinged you is deleted, or edited so it no longer pings you |
| Message Latency | Marks messages that took long to send with a clock in their header |
| Message Logger | Keeps deleted messages and edit history, saves them with their files to a folder, and lists them on a Saved Messages page with search |
| Message Tags | Saves text as tags that `/name` sends or a shortcut types, with `{{name}}` and `{{name=default}}` fill-ins |
| No Blocked Messages | Hides messages from blocked (and optionally ignored) users completely |
| No Reply Mention | Stops your replies from pinging the person you reply to |
| Quick Delete | Deletes your message without asking to confirm |
| Quick Mention | Adds Quick Mention to the message menu |
| Reverse Image Search | Searches the web for an image in a message, from the message menu |
| Send And Forget | Stays in the current channel after you forward a message |
| Send Timestamps | Turns a time in backticks, like `13:37` or `1:37pm`, into a Discord timestamp |
| Silent Edit | Edits your message without the "(edited)" mark, by posting the new text and deleting the old message |
| Silent Message Toggle | Sends messages without notifying anyone, always or when they start with a prefix |
| Silent Typing | Stops Discord from telling others you are typing |
| Spoiler Mode | Adds a toggle that marks everything you send as a spoiler |
| Text Replace | Rewrites your outgoing messages with find and replace rules |
| Translate | Translates messages from the message menu, every message in channels you pick, or what you send, using Google, Microsoft, DeepL, Groq or Kagi |
| Unsuppress Embeds | Hides or brings back embeds on messages from the message menu |
| View Raw | Opens a message's raw text and JSON in a viewer |
| Voice Messages To Text | Turns a voice message into text with Groq's Whisper (your own Groq key), from the message menu |

**Media, GIFs and reactions**

| Plugin | What it does |
|---|---|
| Always Super | Sends every reaction you add as a super reaction |
| Bigger Stream Preview | Opens the preview of someone's stream full size from the menu on them |
| Blur NSFW | Blurs images, videos and GIFs in NSFW channels until clicked |
| Favorite Anything | Adds the GIF favorite star to images, image links and videos |
| GIF Names | Names your GIFs so `:name:` in a message sends them, with a library of every name |
| GIF Paste | Puts a GIF chosen in the picker into the message box instead of sending it |
| GIF Shuffle | Adds a button to the GIF picker that sends a random favorite GIF |
| Image Zoom | Hold the mouse button on an opened picture to magnify it. Scroll to zoom, or with Shift to resize the lens |
| More Quick Reactions | Shows more quick reactions in the message hover bar |
| View Icons | Lets you copy and save avatars opened in the media viewer |

**People and servers**

| Plugin | What it does |
|---|---|
| Always Expand Roles | Always expands the role list in profile popouts |
| Birthdays | Remembers birthdays you set from someone's menu and tells you on the day |
| Copy User URLs | Adds Copy User URL to user and message menus |
| Friend Invites | Makes, lists and revokes friend invite links with `/friend-invites` |
| GitHub Repos | Adds a GitHub tab to profiles that lists the repositories of the linked GitHub account |
| Global Badges | Shows badges from other Discord client mods on profiles |
| Member Count | Shows how many members a server has, and how many are online, in its tooltip in the server list |
| New Guild Settings | Applies your mute and notification settings to servers you join |
| Platform Indicators | Shows which devices people are online from: desktop, mobile, web or console |
| Questify | Notifies you of new and finished quests, and hides the ones you don't want |
| Read All | Adds a button under Home in the server list that marks every server as read |
| Server Details | Adds Server Info to a server's menu, with its details and which friends, blocked and ignored users are in it |
| Server List Indicators | Shows online friend and server counts under Home in the server list |
| Session Notifier | Notifies you when your account signs in on a new device |
| Show Me Your Name | Shows people's usernames next to their nicknames and display names |
| Show Timeout Duration | Shows how long someone's timeout has left beside their name |
| Valid User | Fixes mentions of people Discord hasn't loaded showing up as @unknown-user |

**Voice, calls and activity**

| Plugin | What it does |
|---|---|
| Call Timer | Shows how long you have been in a voice call |
| Custom RPC | Shows an activity of your own on your profile |
| Disable Call Idle | Stops Discord from leaving a DM call after 3 minutes alone, and from moving or disconnecting you for being idle |
| Double Click Voice Channel | Joins a voice channel on a double click instead of a single click |
| Game Activity Toggle | Adds a game activity button next to Mute. Shift+click it to toggle your Spotify activity |
| Ignore Calls | Silences incoming calls from people or DMs you pick, or every call |
| No Accidental Calls | Hides the call buttons at the top of a DM, so a stray click can't ring someone |
| Notification Volume | Plays notification, call and other app sounds quieter |
| Spotify Tweaks | Keeps Spotify playing while you talk in voice, keeps its activity while you are idle, and can offer Listen Along without Premium |
| Stream Codec Selector | Picks your preferred video and audio codecs for streams, and a fallback video codec |
| Voice Indicator | Shows a speaker icon next to anyone in a voice channel you can see |

**Interface and privacy**

| Plugin | What it does |
|---|---|
| Better Folders | Shows open server folders in a column beside the server list, and opens or closes folders as you move between servers |
| Better Settings | Opens and closes settings without the fade |
| Collapse Channels | Collapses the channel list and brings it back, from a header button or a shortcut |
| Crash Handler | Starts Discord again after it crashes |
| Custom Folder Icons | Shows a picture from a link in place of a server folder's grid of icons |
| Desktop Themes | Applies `.theme.css` themes live |
| Font Changer | Changes Discord's fonts |
| Hide Composer Buttons | Hides extra buttons in the message bar (Gift, Voice Message and others) |
| No Ads | Hides Nitro, Shop and Quests in the DM list, the promoted quest card and the Gift button |
| No Animations | Turns off various Discord animations |
| No F1 | Stops F1 from opening Discord's help page |
| No Pending Count | Hides the badge counts of incoming friend requests and message requests |
| No Profile Themes | Removes profile themes, effects, avatar decorations and name styles |
| No Telemetry | Blocks Discord's analytics events and client metrics |
| Pin DMs | Pins DMs and group DMs into collapsible colored categories |
| Plain Folder Icons | Shows a plain folder icon on collapsed server folders instead of their servers' icons |
| Silent Leave | Leaves a group DM without telling the others |
| TapTap | Double-click a message to reply, or your own to edit it |
| Typing Indicator | Shows a typing icon on a channel in the channel list while someone types in it |

### Your own plugins

You can write a plugin as a single JavaScript file and install it with **Install from File** or **Install from URL** on the Plugins page. The plugin's page has **Edit Code**, which opens its source and reloads it when you save, and `Ctrl+Shift+X` shows its log lines. A plugin gets only the permissions it declares, and its page lists them.

## Good to know

- Discord Phoenix is in early access and changes often. When a Discord update gets ahead of BetterPhoenix, the parts that no longer fit turn off by themselves and the rest keeps working. If Discord misbehaves, turn plugins off, or use the **BetterPhoenix (access gate only)** shortcut until an update ships.
- Client mods are against Discord's Terms of Service. Use BetterPhoenix at your own risk.
- BetterPhoenix runs inside Discord with your logged-in session. Only install plugins you trust.
- This repository holds the releases only.

## Credits

BetterPhoenix is a fork of [Sunbird](https://github.com/sunbird-tools/sunbird) by sunbird-tools, licensed under [EUPL-1.2](https://interoperable-europe.ec.europa.eu/collection/eupl/eupl-text-eupl-12). Plugins are by their authors, named on each plugin's page in BetterPhoenix, and several are based on plugins from Vencord, Equicord and Valenced.

Not affiliated with Discord.
