**If you want Robyul in your Discord Server DM `Sekl#7397` on Discord!**

Admin Roles: `Admin`, `Admins`, `ADMIN`, `School Board`, `admin`, `admins`

Mod Roles: `Mod`, `Mods`, `Moderator`, `Moderators`, `Mod Trainee`, `MOD`, `Minimod`, `Guard`, `Janitor`, `mod`, `mods`

(DM `Sekl#7397` if you think a role should be added.)

`<>` is for placeholders, `[]` is for optional placeholders. Do not put these brackets in the actual command!

### Hosting is expensive and developing is time consuming: [Support me on Patreon!](https://www.patreon.com/sekl)

# Donators
- `_donators` View a list of all people who donated for Robyul!

# About
- `_about` information about the bot.

# Stats
- `_stats` statistics of the bot.
- `_userinfo [<@user or user id>]` information about a user.
- `_serverinfo` information about a server.
- `_serverlist` shows a list with all servers robyul is on.
- `_voicestats [<@user or user id>]` shows the voice stats of an user.
- `_voicestats top` shows the top voice users on this server.
- `_emotes` shows a list of all custom emotes on the server.
- `_memberlist [<page #>]` shows a list of all members on your server ordered by the date they joined the server.

# Uptime
- `_uptime` uptime of the bot.

# Mod
- `_cleanup after <after message id> [<until message id>]` cleans up after the first message id until the end, or the second message id if provided.
- `_cleanup messages <n>` cleans up the last `<n>` messages.
- `_mute server <@user or user id>` mutes the user on the whole server.
- `_unmute server <@user or user id>` unmutes the user on the whole server.
- `_kick <@user or user id>` kicks the user from the server.
- `_ban <@user or user id> [<days>]` bans the user from the server, and deletes the messages for the last `<days>` days of messages if provided.
- `_say <channel> <message>` make the bot say `<message>` in the specified `<channel>`. [mod]
- `_edit <channel> <message id> <message>` edit a message sent by robyul. [admin]
- `_get <channel> <message>` get the content of a specified message. [mod]
- `_upload <channel> + ATTACHMENT` upload a file in `<channel>`. [mod]
- `_inspect [<@user or user id>] [text]` shows various information about the given user relevant to mods.
- `_inspect-extended [<@user or user id>] [text]` like `_inspect` with more information.
- `_auto-inspects-channel [<channel # or id>]` prints the information above for users who join and different occasions.
- `_search-user <search text>` searches for users with text in their name.
- `_leave-server <server id>` makes robyul leave a server. [bot owner]

# Translator
- `_translate <language from> <language to> <text>` translates the provided text using google translate. A full list of all language codes can be found here: https://cloud.google.com/translate/docs/languages.

# Ping
- `_ping` checks the current ping from the bot to discord. 

# Urban Dictionary
- `_urban <word>` checks the definition for the provided word on urbandictionary.com.  

# Weather
- `_weather <location>` checks the weather for the given location. 

# VLive
- `_vlive <vlive channel name>` gives information about the channel. 
- `_vlive add <vlive channel name> <discord channel> [<Name or ID of the role to mention>]` adds a vlive channel to a channel to get notified of new updates. 
- `_vlive list` lists all active vlive channels on this server. 
- `_vlive delete <vlive channel id>` deletes a vlive channel from this server. 

# Twitter
- `_twitter <twitter username>` gives information about the twitter account. 
- `_twitter add <twitter username> <discord channel>` adds a twitter account to a channel to get notified of new updates. 
- `_twitter list` lists all active twitter accounts on this server. 
- `_twitter delete <twitter username>` deletes a twitter account from this server. 

# Instagram
- `_instagram <instagram username>` gives information about the instagram account. 
- `_instagram add <instagram username> <discord channel>` adds an instagram account to a channel to get notified of new updates. You will get notified about new posts (picture, video, album), new entries in the story (picture, video) and if the account goes live.
- `_instagram list` lists all active instagram accounts on this server. 
- `_instagram delete <instagram username>` deletes an instagram account from this server. 

# Facebook
- `_facebook <facebook page name>` gives information about the facebook page. 
- `_facebook add <facebook page name> <discord channel>` adds a facebook page to a channel to get notified of new updates. 
- `_facebook list` lists all active facebook pages on this server. 
- `_facebook delete <facebook page name>` deletes facebook page from this server. 

# Twitch
- `_twitch <twitch channel name>` gives information about the channel. 
- `_twitch add <twitch channel name> <discord channel>` adds a twitch channel to a channel to get notified of new updates. 
- `_twitch list` lists all active twitch channels on this server. 
- `_twitch delete <twitch channel id>` deletes a twitch channel from this server.

# Reminders
- `_remind <text> <time (eg. "in 2 hours")>` reminds you of `<text>` on `<time>`.

# WolframAlpha
- `_w <question>` ask WolframAlpha a question.

# LastFM
- `_lf [<lastfm username or @user>]` get information about you or an user.
- `_lf np [<lastfm username or @user>]` find what you or an user is currently listening to.
- `_lf topartists [<lastfm username or @user>]` get your or an users top artists.
- `_lf toptracks [<lastfm username or @user>]` get your or an users top tracks.
- `_lf topalbums [<lastfm username or @user>]` get your or an users top albums.
- `_lf server-top [<overall/week/month/3month/6month/year>]` shows the top tracks of all last.fm users on this server combined for the given timespan, by default overall.

# Bias
- `_bias stats` view statitics about the assigned bias roles on this server.
- `_bias help` shows information about the bias settings. [admin]
- `_bias refresh` updates the cached bias config. [bot owner]
- `_bias set-config <channel # or id> + ATTACHMENT` sets the bias config for a channel. Please attach a Bias Config JSON to the command. [admin]
- `_bias get-config <channel # or id>` get the bias config for a channel. [admin]

Example Bias Config JSON in use on the I.O.I Discord: https://gist.github.com/Seklfreak/e7275e41671081724e5580b312a3e82e . If you have trouble creating your own Bias Config JSON just DM `Sekl#7397` on Discord.

# Guild Announcements
- `_guildannouncements set guild_join <channel> <text>` enables the welcome message with `<text>` in `<channel>`.
- `_guildannouncements set guild_leave <channel> <text>` enables the goodbye message with `<text>` in `<channel>`.
- `_guildannouncements set guild_join` disables the welcome message.
- `_guildannouncements set guild_leave` disables the goodbye message.

Available placeholders for `<text>`: `{USER_USERNAME}`, `{USER_ID}`, `{USER_DISCRIMINATOR}`, `{USER_NUMBER}`, `{USER_MENTION}`, `{GUILD_NAME}` and `{GUILD_ID}`. `{USER_MENTION}` and `{USER_NUMBER}` is not usefulfor guild_leave.

# Charts
- `_ichart realtime` view the latest ichart realtime stats.
- `_ichart week` view the ichart weekly stats.
- `_melon realtime` view the latest melon realtime stats.
- `_melon daily` view the melon daily stats of today.
- `_melon song <search>` search for a song on melon (try hangul).
- `_melon artist <search>` search for an artist on melon (try hangul).
- `_melon album <search>` search for an album on melon (try hangul).
- `_gaon week` view the gaon charts for the current week.
- `_gaon month` view the gaon charts for the current month.
- `_gaon year` view the gaon charts for the current year.

# Notifications
- `_noti add <keyword(s)>` you will get notified if someone uses the keyword. 
- `_noti list` lists all active keywords on this server. 
- `_noti delete <keyword(s)>` deletes a keyword from this server. 
- `_noti ignore-channel <channel>` lets the notification module ignore the given channel **for all users on this server**. Run it again to turn it on again. 
- `_noti ignore-channel list` lists all ignored channels on this server. 

# osu!
- `_osu <username>` shows osu-classic stats for the username.
- `_osu!mania <username>` shows osu-mania stats for the username.
- `_osu!ctb <username>` shows osu catch-the-beat stats for the username.
- `_osu!taiko <username>` shows osu-taiko stats for the username.

# levels & profile
- `_profile` displays your profile.
- `_profile title <title text>` set your title.
- `_profile bio <bio text>` set your bio.
- `_profile background <background name>` set your background image. You can view a list of all backgrounds [here](https://github.com/Seklfreak/Robyul2/wiki/Profile-Backgrounds).
- `_profile badge` choose badges for your profile, only shows badges available on the server you run the command on (and global badges).
- `_profile badge move <category name> <badge name> <new spot #>` reorder badges on your profile.
- `_rep <@user or user id>` give a user a reputation point.
- `_level <username>` shows the stats of a user.
- `_level top` shows the top chatters on a server.
- `_level global-top` shows the global top chatters.
- `_level process-history` reads the chat history and gives 5 exp for every message. Resets all levels beforehand.
- `_levels ignore user <@user or user id>` toggles EXP calculation for the user. [admin]
- `_levels ignore channel <channel # or id>` toggles EXP calculation for the channel. [admin]
- `_levels ignore list` shows currently ignored users and channels. [mod]
- `_levels reset user <@user or user id>` resets the EXP and Levels for the user. [admin]
- `_profile background add <name> <url>` adds a background to robyul. [bot owner]
- `_profile badge create <category name> <badge name> <image url, 28x28px, DIRECT LINK> <border color, hex code> <min level to be able to get the badge, -1=available for nobody (you have to allow it for users), 0=available for everyone on your server> [<global, make the badge global, only for bot owners>]` create a badge for your server. [admin]
- `_profile badge delete <category name> <badge name>` deletes a badge from your server. [admin]
- `_profile badge allow <@user or user id> <category name> <badge name>` make a badge available for an user regardless of level requirement. Run it again to remove user from the list again. [mod]
- `_profile badge deny <@user or user id> <category name> <badge name>` make a badge unavailable for an user regardless of level requirement. Run it again to remove user from the list again. [mod]
- `_profile badge list` lists all badge categories.
- `_profile badge list <category>` lists all badges in a category.

# gfycat
- `_gfy [<link>] [<start in seconds> <duration in seconds>]` creates a gfycat of the passed link or the file attached to the command message.

# streamable
- `_streamable [<link>]` creates a streamable of the passed link or the file attached to the command message.

# Gallery
- `_gallery add <source channel> <target channel> <webhook id> <webhook token>` Adds a gallery to `<target channel>` from the `<source channel>`. Links get reposted in the gallery channel. [Admin]
- `_gallery list` lists all active galleries. 
- `_gallery delete <galleryid>` deletes the gallery with the given id. [Admin]
- `_gallery refresh` refreshes the config. [Bot Owner]

# Mirror
- `_mirror create` creates a new empty mirror entry.
- `_mirror add-channel <mirror id> <channel> <webhook id> <webhook token>` adds a new channel to a mirror entry.
- `_mirror list` lists all mirror entries.
- `_mirror delete <mirror id>` deletes the mirror.
- `_mirror refresh` refreshes the mirror config.

# RandomPictures
- `_pic [<name>]` get a picture of the source with the `<name>` label. Checks your roles if you don't pass a `<name>`.
- `_randompictures new-config` creates a new empty config.
- `_randompictures list` lists all sources.
- `_randompictures refresh <source id>` refreshes the specified source.

# Choice
- `_choose <option a> <option b> [...]` chooses an option at random. Encapsulate options with spaces with double quotes. 
- `_roll [<max n, default: 100>]` chooses an random number between 1 and `<max n>`. 

# Commands
- `_commands add <command name> <command content>` Adds a new custom command.
- `_commands delete <command name>` Deletes a custom command.
- `_commands edit  <command name> <new content>` Replaces a custom command.
- `_commands list` Lists all custom commands on this server.
- `_commands info <command name>` Shows information about a specific custom command.
- `_commands search <text>` search commands with `<text>` in the command name.
- `_commands refresh` Refreshes the custom command cache.
- `_commands import-json (attach a json file)` Import custom commands from a json file. Format:
```
{
    "command_a" : "content a",
    "command_b" : "content b"
}
```

# Spoilers
- `_spoiler <your text>` creates a spoiler with your text. Text doesn't get hidden on mobile.

# Cat
- `_cat` Shows a random cat image!

# Rock-Paper-Scissors
- `_rps <rock|paper|scissors>` Play rock-paper-scissors with Robyul.

# Reaction polls
- `_reactionpolls create "<Poll Text>" <max number of votes> <allowed emotes ...>` Creates a poll where users can vote using reactions.
- `_reactionpolls refresh` refreshes the reaction polls database.

# Nuke
- `_nuke participate [<log channel>]` participate in the nuke feature. Call it with the channel parameter to enable the feature and without to disable the feature. It will show a message explaining the feature before you can choose to enable the feature. [admins]
- `_nuke log` shows past nukes. [mods]
- `_nuke user <user id/mention> "<reason>"` nukes a user. [nuke mods]

# Troublemaker
- `_troublemaker participate [<log channel>]` Call it with the channel parameter to enable the troublemaker log in the given channel. Call it again without the parameter to disable the log. [admins]
- `_troublemaker <user id/mention> <reason>` reports an user. A report will posted on all discord which enabled the troublemaker log with the command above. 

# Dig
- `_dig <name (eg. slmn.de)> <type (eg. AAAA)> [@<DNS server>]` do dns queries.

# Module-less
- `_help` get a link to this site.
- `@Robyul <message>` chat with robyul.