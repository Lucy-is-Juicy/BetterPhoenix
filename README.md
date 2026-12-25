<div align="center">

<img src="assets/icon.png" width="128" alt="BetterPhoenix icon">

# BetterPhoenix

**Discord Phoenix, the way you would have built it.**

More than 50 built-in features, over 60 optional plugins and a theme browser,<br>
all inside Discord's own settings.

### [Download for Windows](https://dl.ai-slave.pro/latest/BetterPhoenix-windows-x86_64.zip)

[Install](#install) · [The essentials](#the-essentials) · [Built-in features](#built-in-features) · [Plugins](#plugins) · [Write your own](#write-your-own) · [Good to know](#good-to-know) · [All releases](https://github.com/Lucy-is-Juicy/BetterPhoenix/releases)

</div>

---

Phoenix is Discord's new native desktop client: quick, light, and missing a lot of what people used to add with Vencord or BetterDiscord. BetterPhoenix brings that back. Read the message someone just deleted. Move your servers to the top of the window. Make your voice an octave deeper before you say hello. Or just hide the Gift button and never think about it again.

Every feature starts switched off and no plugin is installed until you pick it, so Discord stays as you know it until you decide otherwise. BetterPhoenix never changes Discord's files either. It loads alongside Discord, a Discord update does not undo it, and opening Discord the normal way still gives you plain Discord.

## Install

1. Quit Discord.
2. [Download the zip](https://dl.ai-slave.pro/latest/BetterPhoenix-windows-x86_64.zip), unzip it and open **BetterPhoenix Setup.exe**.
3. Choose your Discord, how BetterPhoenix starts, and any plugins you already know you want. No Discord Phoenix yet? Setup downloads it from Discord's servers.
4. From now on, start Discord with the **BetterPhoenix** shortcut. The first start on a new Discord version can take a few minutes.
5. In Discord, open **Settings**, then **BetterPhoenix**, and start switching things on.

BetterPhoenix keeps itself up to date after that. If Windows SmartScreen stops the setup, choose **More info**, then **Run anyway**.

<details>
<summary>Check your download</summary>

<br>

Compare the zip with the checksum published beside it (the same link with `.sha256` added):

```powershell
Get-FileHash BetterPhoenix-windows-x86_64.zip -Algorithm SHA256
```

</details>

<details>
<summary>Uninstall</summary>

<br>

Open **BetterPhoenix Setup.exe** again and choose **Uninstall**, or run `%LOCALAPPDATA%\BetterPhoenix\betterphoenix.exe --uninstall`. That removes BetterPhoenix, its settings and its shortcuts. Discord itself is left alone.

</details>

## The essentials

The parts of BetterPhoenix that shape the whole app. Right-click the settings button next to your name to jump straight to any of its pages.

| Feature | What it does for you |
|---|---|
| **Movable server list** | Lay your servers out in a row along the top or bottom of the window. Set the height, icon size and spacing down to the pixel, then choose the alignment and direction. |
| **User panel layout** | Keep Mute, Deafen and Settings beside your name, or give them a row of their own above or below it. |
| **Declutter** | One switch each for Nitro, Shop, Quests, Library, the promoted quest card, the Gift button, the arrows next to Mute and Deafen, the billing pages, and the badges and Orbs in your account menu. |
| **Themes** | Bring your own `.theme.css` from a file or a link, or pick one from the Theme Browser, which lists [Ultracord's](https://ultracord.dev/) community themes with previews, search, and dark and light filters. |
| **Plugin Browser** | Every plugin below, sorted into categories and one click away. You can add other people's plugin repositories too. |
| **Backup and restore** | Save your Discord settings, BetterPhoenix settings, plugins and themes to one file, and put them back on this computer or the next one. Keep it in a cloud folder and it can update itself once a day. API keys and saved messages stay out of it. |
| **Updates** | Looks for new versions of BetterPhoenix and your plugins every hour and tells you once about each. A What's New window shows what changed. |
| **Startup** | Open Discord with BetterPhoenix when you sign in to Windows, tucked away in the tray if you like. |
| **Safe mode** | Something acting up? Restart Discord with every plugin off for one start. Your choices are kept. |
| **Patch health** | If a Discord update breaks one part of BetterPhoenix, that part switches itself off and settings tell you which. The rest carries on. |
| **DevTools** | `Ctrl+Shift+X` opens a console with live plugin logs, a place to run JavaScript, and a view of Discord's own network requests. |
| **Staff unlock** | Opens Discord's staff-only settings, experiments and developer menus. For the curious. |

## Built-in features

These come with BetterPhoenix, so there is nothing to install. Flip their switches under **Settings, BetterPhoenix, Features**.

### Reading and finding

| Feature | What it does for you |
|---|---|
| **Message Logger** | Deleted does not have to mean gone. Keeps deleted messages, earlier versions of edited ones and their files, all in a log you can filter and browse by day. It marks ghost pings and can notify you about them. You choose which servers and chats it covers. |
| **AI Companion** | A second pair of eyes for busy chats. Drafts replies, polishes what you typed, and summarizes, explains or translates a conversation. It can also search and act in Discord for you, but only in the ways you allow, and it asks before every action. Bring your own key for Anthropic, OpenAI, Gemini, Groq or DeepSeek, or run a model on your own computer. |
| **Better Search** | The filters Discord's search box leaves out: who a message replies to, which role it mentions, what its link preview says and more. Build a search in a window instead of memorizing syntax. |
| **Message Link Previews** | A link to a message shows that message right below it, with its author, text and first picture. Only for chats you can open. |
| **Clean Chat** | Hides the noise between messages: joins, boosts, pins, new threads and follows. |
| **Hide Media** | Folds away the pictures, files, stickers and link previews of a single message. Only you see the change. |
| **Reveal Spoilers** | Uncovers every spoiler in a message at once, pictures included. Only you see it. |
| **Copy File Contents** | Copies the text inside a file someone sent, without downloading it first. |
| **Jump to Top** | Takes you to the very first message of a channel or chat, from its menu. No more scrolling back three years. |
| **Voice Messages to Text** | Read a voice message instead of playing it. Uses Groq's Whisper with your own Groq key. |
| **Voice Download** | Saves a voice message as a file. |
| **Search Engine** | Makes "Search with Google" open DuckDuckGo, Bing, Brave, Ecosia, Kagi, Startpage or any other site you prefer. |

### Writing and sending

| Feature | What it does for you |
|---|---|
| **Message Presets** | Your own slash commands for the things you send all the time: text, GIFs or photos. They can pick at random, fill in the date or a name, and ask you for the rest. |
| **Message Preview** | See how your message will look while you are still typing it. |
| **Quick Reply** | `Ctrl` and the up or down arrow walk through the chat and reply as you go. Add `Shift` to edit your own messages. No mouse needed. |
| **No Reply Mention** | Replies start with the ping off. Turn it on for one reply, or choose people, roles and servers to always or never ping. |
| **Add Attachments** | Forgot the file? Add it to the message you already sent. Pick files or paste what you copied, up to 500 MB each if your Nitro allows it. |
| **Silent Edit** | Fixes a message without leaving the "(edited)" mark, by posting the new text and deleting the old message. |
| **Silent Delete** | Deletes your message so that other people's message loggers keep a blank one. It can also clear your latest messages in a chat, slowly and only after asking, since mass deleting can get an account flagged. |
| **Unindent** | Code pasted from the middle of a file starts at the left again. |
| **Spotify Share** | Type `/track`, `/album` or `/artist` to share what you are listening to. |

### Pictures, video and fun

| Feature | What it does for you |
|---|---|
| **Image Zoom** | Hold the mouse button on an open picture for a magnifying glass. Scroll to zoom, or hold `Shift` and scroll to resize the lens. |
| **Picture in Picture** | A video keeps playing in a small window while you scroll on or switch channels. |
| **Better YouTube Embeds** | Plays YouTube videos in chat without ads, and gives videos that refuse to play in Discord a second try. |
| **Clone Emoji** | See a custom emoji you like? Add it to a server where you are allowed to add emojis. |
| **Petpet** | `/petpet` sends a GIF of a hand lovingly patting someone's avatar, or any picture of yours. Essential. |

### Voice

| Feature | What it does for you |
|---|---|
| **Voice Changer** | Sound higher, deeper, like a robot or like you are calling from a canyon. A button next to Mute turns it on and off. |
| **Soundboard to Voice** | Plays soundboard sounds through your microphone, and gives you a soundboard for your own audio files with a shortcut for each. |
| **Voice Narrator** | Says out loud who joins, leaves or moves, in one of Windows' voices. Only you hear it. |

### People and your profile

| Feature | What it does for you |
|---|---|
| **Custom Game Activity** | Shows a game you pick as what you are playing, with an Xbox, PlayStation or phone badge if you want one. Discord's rules may not allow showing a game you are not playing. |
| **Custom Activity** | Writes an activity of your own on your profile. Connect an application of yours to add pictures and a button. |
| **Hide Activities** | Keeps the games and apps you pick off your profile while the others still show. Spotify has its own switch in Discord's settings. |
| **Bio Profile Colors** | Profile colors without Nitro. Turns two colors into invisible text to paste into your About Me, and shows the ones others hid in theirs. People need this feature, or Vencord's version of it, to see yours. |
| **Better Image Editor** | A shelf for your past avatars and banners that remembers how you cropped each one, so an old favorite is always ready to come back. Paste new ones straight in, and crop GIFs without stopping them. |
| **Hide Profile Extras** | Calms profiles down. Hides avatar decorations, nameplates, profile frames, effects, colors, name styles and server tags, whichever you choose. It is on the Appearance page, under Declutter. |
| **Show Hidden Things** | Adds Moderator View to people in a server: their timeout, when they joined, unusual DM activity and other details Discord shows only to moderators. |
| **Staff Tags** | Puts a tag after the names of a server's owner, admins, managers and moderators, so you know who you are talking to. The wording is yours to change. |
| **Relationship Notifier** | Tells you when a friend removes you, a request is taken back, or you are removed from a server or group chat, even if Discord was closed at the time. |
| **Mutual Groups** | Lists the group chats you share with someone, from the menu on them, and opens the one you pick. |
| **Birthdays** | Remembers the birthdays you enter and tells you on the day. `/birthdays` lists who is next. |
| **Friend Invites** | Creates, lists and revokes friend invite links with `/friend-invites`. |
| **GitHub Repositories** | Adds a tab to profiles with the repositories of the person's linked GitHub account. |

### Peace, quiet and polish

| Feature | What it does for you |
|---|---|
| **Quiet Hours** | Sets Do Not Disturb between two times of the day, or while you play, and puts your status back afterwards. |
| **One Ping per DM** | Five messages in a row, one notification. The next one comes after you have read the chat, unless a message mentions you. |
| **Stay Online** | Keeps you Online when you step away from the computer, instead of Idle after ten minutes. If you picked Idle yourself, it stays. |
| **Bypass Status** | The people who matter still get through. Pick the friends, channels and servers that may notify you on Do Not Disturb. |
| **Custom Folder Icons** | Gives a server folder a picture of your own, from a file or a link, at the size you like. |
| **Silent Leave** | Leaves a group DM without telling the others. |
| **Pause Invites** | Pauses the invites to a server you manage until you say otherwise. Discord's own pause ends after a day. |
| **Instant Settings** | Opens and closes settings without the fade. |
| **No Animations** | Keeps the typing dots still and stops messages from fading in and out. |
| **Crash Recovery** | Discord crashed? It is already starting again. |

## Plugins

Everything here is optional. Open **Settings, BetterPhoenix, Plugin Browser**, find what you like and press Install. Each plugin gets only the access it asks for, and its page shows what that is.

### Chat and messages

| Plugin | What it does for you |
|---|---|
| **Translate** | Translates a message, whole channels, or what you are about to send, with Google, Microsoft, DeepL, Groq or Kagi. |
| **Block Keywords** | Hides messages that contain the words or patterns you never want to read. |
| **No Blocked Messages** | Makes blocked people disappear completely, and ignored people too if you want. |
| **DeArrow** | Swaps clickbait YouTube titles and thumbnails for honest ones from DeArrow. |
| **Quick Delete** | Deletes your message without asking whether you are sure. You are sure. |
| **Message Latency** | Marks messages that took suspiciously long to send with a clock. |
| **Unsuppress Embeds** | Hides the embeds on a message or brings them back, from the message menu. |
| **Valid User** | Turns `@unknown-user` mentions back into names. |
| **View Raw** | Shows a message's raw text and JSON. |

### Writing and sending

| Plugin | What it does for you |
|---|---|
| **Text Replace** | Find and replace for everything you send, using your own rules. |
| **Fix Embeds** | Rewrites X, Instagram, TikTok and other links so that their embeds work. |
| **Send Timestamps** | Type `13:37` or `1:37pm` in backticks and everyone sees it in their own time zone. |
| **Silent Message Toggle** | Sends messages without a notification, always or when they start with a prefix. |
| **Spoiler Mode** | Marks everything you send as a spoiler while it is on. |
| **TapTap** | Double-click a message to reply, or your own to edit it. |
| **Quick Mention** | Adds a mention shortcut to the message menu. |
| **Ctrl Enter Send** | `Enter` starts a new line and `Ctrl+Enter` sends. No more half-finished messages. |
| **Send and Forget** | Forward a message and stay in the channel you are in. |
| **Hide Composer Buttons** | Clears buttons you never press out of the message bar, such as Gift and Voice Message. |

### GIFs, emoji and images

| Plugin | What it does for you |
|---|---|
| **GIF Names** | Name a GIF once, then send it by typing `:name:`. |
| **GIF Paste** | Puts the GIF you pick into the message box, so you can add words before it goes out. |
| **GIF Shuffle** | Sends a random favorite GIF and lets fate do the talking. |
| **Favorite Anything** | Adds the GIF favorite star to images, image links and videos. |
| **Emoji Spam** | Reacts with a whole series of emojis, or spells a word in letters. |
| **More Quick Reactions** | Fits more of your reactions into the bar that appears over a message. |
| **Always Super** | Makes every reaction you add a super reaction. |
| **Blur NSFW** | Blurs images, videos and GIFs in NSFW channels until you click them. |
| **Reverse Image Search** | Looks up where an image came from. |
| **View Icons** | Copy or save an avatar you have opened. |

### Voice and calls

| Plugin | What it does for you |
|---|---|
| **Call Timer** | Shows how long you have been in a call. |
| **Voice Indicator** | Puts a speaker icon next to anyone who is in a voice channel you can see. |
| **Ignore Calls** | Silences calls from the people you pick, or from everyone. |
| **No Accidental Calls** | Hides the call buttons at the top of a DM, so a stray click never rings anyone. |
| **Double Click Voice Channel** | Joins a voice channel on a double click instead of a single one. |
| **Disable Call Idle** | Stops Discord from ending a DM call after three minutes alone, or moving you for being idle. |
| **Bigger Stream Preview** | Opens the preview of someone's stream at full size. |
| **Stream Codec Selector** | Chooses the video and audio codecs your streams prefer. |

### Servers and channels

| Plugin | What it does for you |
|---|---|
| **Better Folders** | Opens server folders in a column of their own beside the server list. |
| **Plain Folder Icons** | Shows a simple folder in place of a grid of tiny server icons. |
| **Pin DMs** | Sorts your DMs into colored categories you can collapse. |
| **Read All** | One button, every server read. |
| **Collapse Channels** | Folds the channel list away when you want the room, and back when you don't. |
| **Typing Indicator** | Shows which channels someone is typing in, right in the channel list. |
| **Server Details** | Adds Server Info to a server's menu, including which friends, blocked and ignored people are in it. |
| **Member Count** | Shows how many members a server has, and how many are online, when you hover over it. |
| **Server List Indicators** | Counts your online friends and your servers under Home. |
| **New Guild Settings** | Applies your favorite mute and notification settings to every server you join. |

### People and activity

| Plugin | What it does for you |
|---|---|
| **Platform Indicators** | Shows whether someone is on desktop, mobile, web or a console. |
| **Show Me Your Name** | Shows usernames next to nicknames, for servers where everyone is called "bean". |
| **Show Timeout Duration** | Counts down the time left on someone's timeout beside their name. |
| **Global Badges** | Shows badges from other Discord client mods on profiles. |
| **Always Expand Roles** | Opens the full role list on every profile. |
| **Copy User URLs** | Copies a link to someone's profile. |
| **Spotify Tweaks** | Keeps Spotify playing while you talk and visible while you are idle, and can offer Listen Along without Premium. |
| **Game Activity Toggle** | Adds a button next to Mute that shows or hides your game. `Shift`+click does the same for Spotify. |

### Privacy and notifications

| Plugin | What it does for you |
|---|---|
| **No Telemetry** | Blocks Discord's analytics events and client metrics. |
| **Silent Typing** | Write, rewrite and reconsider without anyone seeing that you are typing. |
| **Clear URLs** | Strips tracking parameters from the links you send and receive. |
| **Anonymise File Names** | Gives your uploads new names, so nobody has to see `final_FINAL_v7.png`. |
| **Session Notifier** | Tells you when your account signs in on a new device. |
| **Notification Volume** | Turns down pings, ringing and Discord's other app sounds. |
| **No Pending Count** | Hides the badge counts of friend requests and message requests. |
| **Questify** | Tells you about new and finished quests, and hides the ones you don't want. |

### Look and feel

| Plugin | What it does for you |
|---|---|
| **Font Changer** | Changes the font Discord uses. |
| **Desktop Themes** | Adds three ready-made looks: Midnight, Catppuccin Mocha and Catppuccin Latte. |
| **No F1** | Stops `F1` from opening Discord's help page when you were aiming for `Esc`. |

## Write your own

A plugin can be a single JavaScript file. Install it from a file or a link on the Plugins page, open **Edit Code** to change it, and it reloads when you save. `Ctrl+Shift+X` shows what it logs. Your plugins get only the permissions they declare, the same as everyone else's.

## Good to know

- **Phoenix is in early access and changes often.** When an update gets ahead of BetterPhoenix, the parts that no longer fit switch off until a new version ships. If Discord won't start properly, use the **BetterPhoenix (access gate only)** shortcut in the Start menu, which starts it without any plugins.
- **Client mods are against Discord's Terms of Service.** Use BetterPhoenix at your own risk.
- **Plugins run inside Discord, with your account signed in.** Only install ones you trust, above all from repositories you add yourself.
- This repository holds the releases only.

## Credits

BetterPhoenix is a fork of [Sunbird](https://github.com/sunbird-tools/sunbird) by sunbird-tools, licensed under [EUPL-1.2](https://interoperable-europe.ec.europa.eu/collection/eupl/eupl-text-eupl-12). Plugins are by their authors, named on each plugin's page in BetterPhoenix, and several are based on plugins from Vencord, Equicord and Valenced. The themes in the Theme Browser come from Ultracord.

<div align="center">
<br>
<sub>Not affiliated with Discord.</sub>
</div>
