Spectra Commands (v4.0.2)

# User Commands
<a name="about">**about**</a><br>
Usage: `%%about`<br>
Aliases: botabout hello stats statistics<br>
*This command displays basic information about the current state of the bot, statistics, and how to get in touch with the author.*

<a name="afk">**afk**</a><br>
Usage: `%%afk [message]`<br>
*This command marks you as Away From Keyboard. While away, whenever you are directly mentioned (and Spectra can see the mention), it will relay the info to you via a Direct Message. If you include a message when using the command, Spectra will also autoreply to the mention with your message. The next time you start typing or send a message, your AFK status will be automatically revoked.*

<a name="archive">**archive**</a><br>
Usage: `%%archive <numposts> [channel]`<br>
*This command is used to save all of the currently-visible text from the current chat, format it, and upload it for easy viewing and/or saving. This command requires a number of posts to archive (up to 1000), and optionally a channel to archive in. If you do not include a channel name, the archive will be of the current channel. You may only create archives where you can see the channel contents.*

<a name="avatar">**avatar**</a><br>
Usage: `%%avatar [username]`<br>
Aliases: avy avi<br>
*This command displays the given user's avatar (image), or your own if no user is provided.*

> **avatar url**<br>
> Usage: `%%avatar url [username]`<br>
Aliases: link uri<br>
> *This command displays the given user's avatar (image) URL, or your own if no user is provided.*

<a name="bot">**bot**</a><br>
Usage: `%%bot`<br>
*This command is used to interact with bots in various ways.*

> **bot info**<br>
> Usage: `%%bot info <bot>`<br>
> *This command shows information about a bot. Information is provided by <http://bots.discord.pw>. The bot must be listed on the site to be listed in this command.*

> **bot list**<br>
> Usage: `%%bot list [pagenum]`<br>
> *This command shows a list of popular bots. This list and statistics can also be found on <https://www.carbonitex.net/discord/bots>.*

<a name="channel">**channel**</a><br>
Usage: `%%channel [channel]`<br>
*This command displays information about the given channel, or the current channel if none is provided. This can be used to show information about "hidden" channels as well. This is public information (Spectra doesn't need any permissions to view it), so please keep important or sensitive information out of channel topics. Use pins instead.*

<a name="colorme">**colorme**</a><br>
Usage: `%%colorme <color>`<br>
Aliases: colourme<br>
*This command sets the color of your role. It can only be used if your color-determinant role (the role that controls your username color) has been added to the colorme list. The colormust be a #hex or integer code.*

> **colorme list**<br>
> Usage: `%%colorme list`<br>
> *This command lists the roles that can be recolored from the colorme command.*

<a name="contest">**contest**</a><br>
Usage: `%%contest <subcommand>`<br>
*This command is the hub for the contest commands. Spectra Contests are automated competitions. They are created with set time boundaries and rules, and only accept entries between the given times.*

> **contest list**<br>
> Usage: `%%contest list <current|ended|upcoming>`<br>
> *This command lists the current contests on the server. A time period must be specified (current contests, contests that have ended, or contests that have not started yet).*

> **contest rules**<br>
> Usage: `%%contest rules <contestname>`<br>
> *This command displays the rules that were set for a contest at creation, or upon last edit.*

> **contest submit**<br>
> Usage: `%%contest submit <contestname> <submission>`<br>
> *This command is used to submit an entry to a contest. Entries are in the form of text (or links). If a contest has image submission, it is recommened to use some image-hosting site, rather than Discord-hosting. Each user may only submit one entry; any entry after the first will overwrite the previous.*

> **contest time**<br>
> Usage: `%%contest time <contestname>`<br>
> *This command shows the time for a contest. For contests that have ended, it will show how long ago they ended. For current contests, it will show how much time remains. For upcoming contests, it will show how long until it starts.*

<a name="donate">**donate**</a><br>
Usage: `%%donate`<br>
*This command provides information on how to donate to the author of Spectra, jagrosh. It includes links for how to help him out, even if you don't want to donate money! Also, it shows the top donators.*

<a name="draw">**draw**</a><br>
Usage: `%%draw [hexcolor]`<br>
*This command draws an electric wave using the same algorithm that Spectra uses to generate avatars. If no color is provided, it will generate it in a random color. To provide a color use hex (like #8FC73E) or an integer value (like 9422654).*

<a name="emote">**emote**</a><br>
Usage: `%%emote <emote>`<br>
Aliases: emotes emoji charinfo<br>
*This command shows detailed information about an emote, emoji, or character.*

> **emote list**<br>
> Usage: `%%emote list`<br>
> *This command shows the emotes that are currently available on the server*

<a name="google">**google**</a><br>
Usage: `%%google <query>`<br>
Aliases: g websearch<br>
*This command finds the top result on Google for the given query.*

<a name="imgur">**imgur**</a><br>
Usage: `%%imgur <url|attachment>`<br>
*This command uploads the given image URL or attachment to imgur, and returns the link of the new image.*

<a name="info">**info**</a><br>
Usage: `%%info [username]`<br>
Aliases: i userinfo<br>
*This command provides basic information about the given user, or the caller of the command if no user is provided. If used within a guild, and the given user is in the guild, additional information about the user in the guild will also be provided.*

<a name="names">**names**</a><br>
Usage: `%%names [username]`<br>
Aliases: pastnames namehistory<br>
*This command displays a user's (or your, if no user is provided) previous usernames. These are only tracked during the time Spectra can see the user, and nicknames are not tracked.*

<a name="nick">**nick**</a><br>
Usage: `%%nick [nickname]`<br>
*this command is used to set a user's nickname if the user has the Change Nickname permission and Spectra has the Manage Nicknames permissions (for mobile users)*

<a name="ping">**ping**</a><br>
Usage: `%%ping`<br>
Aliases: pang peng pong pung<br>
*This command checks the difference in time between when discord recieves the command and when discord receives Spectra's response. The response is then edited to reflect the difference.*

<a name="profile">**profile**</a><br>
Usage: `%%profile [username]`<br>
Aliases: p<br>
*This command is used to keep track of user profiles, with information for various games and services. Profiles are maintained across all servers.*

> **profile clear**<br>
> Usage: `%%profile clear <field>`<br>
> *Thic command clears the specified field in the profile.*

> **profile 3ds**<br>
> Usage: `%%profile 3ds <info>`<br>
> *This command sets the 3DS Friend Code field in the profile.*

> **profile about**<br>
> Usage: `%%profile about <info>`<br>
> *This command sets the AboutMe field in the profile.*

> **profile battle**<br>
> Usage: `%%profile battle <info>`<br>
> *This command sets the Battle.net account field in the profile.*

> **profile email**<br>
> Usage: `%%profile email <info>`<br>
> *This command sets the E-mail address field in the profile.*

> **profile league**<br>
> Usage: `%%profile league <info>`<br>
> *This command sets the League of Legends username field in the profile.*

> **profile maplestory**<br>
> Usage: `%%profile maplestory <info>`<br>
> *This command sets the Maplestory username field in the profile.*

> **profile minecraft**<br>
> Usage: `%%profile minecraft <info>`<br>
> *This command sets the Minecraft username field in the profile.*

> **profile monhun**<br>
> Usage: `%%profile monhun <info>`<br>
> *This command sets the MonsterHunter info field in the profile.*

> **profile nnid**<br>
> Usage: `%%profile nnid <info>`<br>
> *This command sets the NNID (Nintendo Network ID) field in the profile.*

> **profile psn**<br>
> Usage: `%%profile psn <info>`<br>
> *This command sets the PlayStation Network info field in the profile.*

> **profile reddit**<br>
> Usage: `%%profile reddit <info>`<br>
> *This command sets the Reddit username field in the profile.*

> **profile smash**<br>
> Usage: `%%profile smash <info>`<br>
> *This command sets the Smash Bros info field in the profile.*

> **profile smite**<br>
> Usage: `%%profile smite <info>`<br>
> *This command sets the Smite username field in the profile.*

> **profile splatoon**<br>
> Usage: `%%profile splatoon <info>`<br>
> *This command sets the Splatoon info field in the profile.*

> **profile steam**<br>
> Usage: `%%profile steam <info>`<br>
> *This command sets the Steam account field in the profile.*

> **profile timezone**<br>
> Usage: `%%profile timezone <info>`<br>
> *This command sets the Timezone field in the profile.*

> **profile twitch**<br>
> Usage: `%%profile twitch <info>`<br>
> *This command sets the Twitch channel field in the profile.*

> **profile twitter**<br>
> Usage: `%%profile twitter <info>`<br>
> *This command sets the Twitter handle field in the profile.*

> **profile warframe**<br>
> Usage: `%%profile warframe <info>`<br>
> *This command sets the Warframe info field in the profile.*

> **profile xbox**<br>
> Usage: `%%profile xbox <info>`<br>
> *This command sets the XBox Live info field in the profile.*

> **profile youtube**<br>
> Usage: `%%profile youtube <info>`<br>
> *This command sets the YouTube channel field in the profile.*

<a name="profile2">**profile2**</a><br>
Usage: `%%profile2 [user]`<br>
Aliases: pr2<br>
*This command is for managing your user profile. Each server can customize which fields are displayed.*

> **profile2 clear**<br>
> Usage: `%%profile2 clear <field>`<br>
> *This command is used to clear specific fields in your profile. You can only clear profile fields that the server you are setting them on supports.*

> > **profile2 clear about**<br>
> > Usage: `%%profile2 clear about`<br>
Aliases: aboutme<br>
> > *This command clears your about section from your profile.*

> > **profile2 clear color**<br>
> > Usage: `%%profile2 clear color`<br>
Aliases: colour<br>
> > *This command clears your color from your profile.*

> > **profile2 clear email**<br>
> > Usage: `%%profile2 clear email`<br>
Aliases: e-mail<br>
> > *This command clears your email address from your profile.*

> > **profile2 clear locale**<br>
> > Usage: `%%profile2 clear locale`<br>
Aliases: flag<br>
> > *This command clears your locale from your profile.*

> > **profile2 clear tagline**<br>
> > Usage: `%%profile2 clear tagline`<br>
> > *This command clears your tagline from your profile.*

> > **profile2 clear timezone**<br>
> > Usage: `%%profile2 clear timezone`<br>
Aliases: time<br>
> > *This command clears your timezone from your profile.*

> > **profile2 clear website**<br>
> > Usage: `%%profile2 clear website`<br>
Aliases: url<br>
> > *This command clears your website from your profile.*

> **profile2 fields**<br>
> Usage: `%%profile2 fields`<br>
> *This command shows what custom fields are available for the server, as well as which of the default fields are disabled.*

> **profile2 set**<br>
> Usage: `%%profile2 set <field> <value>`<br>
> *This command is used to set specific fields in your profile. Some fields, such as timezone, locale, and color are 'checked' to validate data. You can only set profile fields that the server you are setting them on supports.*

> > **profile2 set about**<br>
> > Usage: `%%profile2 set about <about>`<br>
Aliases: aboutme<br>
> > *This command sets your about section of your profile.*

> > **profile2 set color**<br>
> > Usage: `%%profile2 set color <color>`<br>
Aliases: colour<br>
> > *This command sets your color for your profile. It will appear as a bar on the side of your profile when viewed.*

> > **profile2 set email**<br>
> > Usage: `%%profile2 set email <email>`<br>
Aliases: e-mail<br>
> > *This command sets your email address on your profile.*

> > **profile2 set locale**<br>
> > Usage: `%%profile2 set locale <locale>`<br>
Aliases: flag<br>
> > *This command sets your locale for your profile. It must be in the form of a country flag.*

> > **profile2 set tagline**<br>
> > Usage: `%%profile2 set tagline <tagline>`<br>
> > *This command sets your tagline on your profile.*

> > **profile2 set timezone**<br>
> > Usage: `%%profile2 set timezone <timezone>`<br>
Aliases: time<br>
> > *This command sets your timezone for your profile. It is also used to allow other users to see what time it is for you.*

> > **profile2 set website**<br>
> > Usage: `%%profile2 set website <website>`<br>
Aliases: url<br>
> > *This command sets your website on your profile. If your website conflicts with Discord's Terms of Service, or contains NSFW content, you will be blacklisted.*

<a name="quote">**quote**</a><br>
Usage: `%%quote <messageId> [channel]`<br>
*This command quotes a previous message by its ID. If no channel is provided, it will look in the current channel. To be able to copy message IDs, enable Developer Mode in the appearance settings, and then right-click messages and select Copy ID.*

<a name="reminder">**reminder**</a><br>
Usage: `%%reminder <time> <message>`<br>
Aliases: remind remindme<br>
*This command is used to set reminders. The reminder will be sent to the channel it was set in (or in DMs if you set it in DMs or the channel is no longer available).*

> **reminder list**<br>
> Usage: `%%reminder list`<br>
> *This command lists all of the reminders you have set, as well as where they are set for.*

> **reminder remove**<br>
> Usage: `%%reminder remove <index>`<br>
Aliases: delete cancel clear<br>
> *This command cancels a reminder. The index must be the number of the given reminder when using `%%remind list`*

<a name="roleme">**roleme**</a><br>
Usage: `%%roleme <rolename>`<br>
Aliases: getrole<br>
*This command gives you a role if an admin has set it to be a self-assignable role, or takes it away if you already have it. By default, no roles are self-assignable.*

> **roleme list**<br>
> Usage: `%%roleme list`<br>
> *This command lists the roles that can be self-assigned from the roleme command.*

<a name="roll">**roll**</a><br>
Usage: `%%roll <[numRolls]#[numDice][<d|D>numSides][<+|->modifier]>`<br>
*This command is used for rolling one or more sets of dice. Each set must must include a number of dice, and number of sides, or a modifier (or any combination). The format to roll 3 d20 dice with a positive modifier of 4 would be `3d20+4`. Multiple sets like this can be used, and should be separated by commas. Additionally, any missing numbers will be replaced by the defaults (1d6+0). So, `d30` will roll 1d30+0.*

<a name="room">**room**</a><br>
Usage: `%%room [command]`<br>
*This command is used for users on the server to make and manage their own private text channels or temporary voice channels. These channels are hidden from all users (except those with the Administrator permission).*

> **room invite**<br>
> Usage: `%%room invite <username> to [channel]`<br>
> *This command is used to invite a user to a private room. If the room is locked, only the owner can invite*

> **room join**<br>
> Usage: `%%room join <roomname>`<br>
> *This command is used to join a private room on the server.*

> **room kick**<br>
> Usage: `%%room kick <username>`<br>
> *This command kicks a user from a private room you own. Once kicked, they cannot join unless invited back.*

> **room leave**<br>
> Usage: `%%room leave [roomname]`<br>
> *This command removes you from a private or permanent Spectra room.*

> **room list**<br>
> Usage: `%%room list`<br>
> *This command shows the list of private rooms that you can join. Locked rooms, user-created rooms, and rooms you are in are not shown.*

> > **room list all**<br>
> > Usage: `%%room list all`<br>
Aliases: full<br>
> > *This command shows the full list of private rooms that you can join. Locked rooms, and room you are already in are not shown.*

> **room lock**<br>
> Usage: `%%room lock [channel]`<br>
> *This command locks a private room you own. Once locked, no users can join themselves; they must be invited by the owner. Also the room will not appear in the room list.*

> **room remove**<br>
> Usage: `%%room remove [channel]`<br>
Aliases: delete<br>
> *This command allows a user (or an Admin) to remove a private text room.*

> **room text**<br>
> Usage: `%%room text <room_name>`<br>
> *This command creates a new private text channel that only the owner (and any users with the Administrator permission) can see. After creation, the owner can change the topic and settings for the channel.*

> **room topic**<br>
> Usage: `%%room topic [topic]`<br>
> *This command sets the topic of a private room you created.*

> **room tts**<br>
> Usage: `%%room tts <true|false>`<br>
> *This command can be used to enable or disable text-to-speech in a private room you own*

> **room voice**<br>
> Usage: `%%room voice <room name>`<br>
> *This command creates a temporary voice channel. It will be automatically deleted when there are no users left in it.*

<a name="server">**server**</a><br>
Usage: `%%server`<br>
Aliases: serverinfo srvr guildinfo<br>
*This command provides basic information about the current server*

> **server icon**<br>
> Usage: `%%server icon`<br>
Aliases: avatar avy<br>
> *This command shows the server's icon in maximum resolution available.*

> **server mods**<br>
> Usage: `%%server mods`<br>
Aliases: admins<br>
> *This command shows which mods and admins are available, sorted by status.*

> **server playing**<br>
> Usage: `%%server playing [game name]`<br>
Aliases: games<br>
> *This command shows the most-played games on the server (currently), and can show who is playing a specific game.*

> **server plot**<br>
> Usage: `%%server plot`<br>
Aliases: plotjoins<br>
> *This command shows a plot of the joins of the users currently on the server. This is not accurate for a full history (since it only looks at current members), but is useful for showing trends.*

> **server settings**<br>
> Usage: `%%server settings`<br>
> *This command shows the settings for the current server, including welcome/leave messages, prefixes, and tag commands.*

<a name="spoiler">**spoiler**</a><br>
Usage: `%%spoiler <text>`<br>
Aliases: spoilers<br>
*This command takes the input provided and puts it into a hover-to-view gif image. This hides the information so that users must move their mouse if they want to view it.*

<a name="tag">**tag**</a><br>
Usage: `%%tag <tagname> [tag arguments]`<br>
Aliases: t<br>
*This command is used to create, edit, and view "tags". Tags are a method of storing text for easy recollection later. Additionally, some scripting-esque elements can be used to provide extra functionality. See <> for available elements.*

> **tag create**<br>
> Usage: `%%tag create <tagname> <tag contents>`<br>
Aliases: add<br>
> *This command creates a new local tag for the current guild (if the tag doesn't exist). This tag is owned by the creator, and can only be edited or deleted by that user. Note: Anyone found creating offensive or not-safe-for-work tags is at risk of being blacklisted from using Spectra*

> **tag createglobal**<br>
> Usage: `%%tag createglobal <tagname> <tag contents>`<br>
Aliases: addglobal creategeneric<br>
> *This command creates a new global tag. This tag is owned by the creator, and can only be edited or deleted by that user. Note: Anyone found creating offensive or not-safe-for-work tags is at risk of being blacklisted from using Spectra*

> **tag delete**<br>
> Usage: `%%tag delete <tagname>`<br>
Aliases: remove<br>
> *This command deletes a tag if you own it. If you are a server moderator and don't want a tag to be displayed, consider using `tag override` to "delete" it from the current server.*

> **tag edit**<br>
> Usage: `%%tag edit <tagname> <new contents>`<br>
> *This command edits a tag you own.*

> **tag list**<br>
> Usage: `%%tag list [username]`<br>
> *This command shows the list of tags you have created, or the list a different user has created, if you specify a username.*

> **tag owner**<br>
> Usage: `%%tag owner <tagname>`<br>
> *This command shows who the owner of a tag is. If a tag is overriden, the tag will appear to be "owned" by the server.*

> **tag pull**<br>
> Usage: `%%tag pull <tag(s)>`<br>
> *Converts all tags in the given list (that belong to the user) from global tags to local tags for the current server.*

> **tag random**<br>
> Usage: `%%tag random [tag arguments]`<br>
> *This command brings up a random tag from all of the existing tags (or all the tags by users on the server in local mode).*

> **tag raw**<br>
> Usage: `%%tag raw <tagname>`<br>
> *This command shows the contents of a tag without interpretting any of the scripting.*

> **tag raw2**<br>
> Usage: `%%tag raw2 <tagname>`<br>
Aliases: code<br>
> *This command shows the contents of a tag without interpretting any of the scripting. It also puts it in a code block to escape most formatting.*

> **tag search**<br>
> Usage: `%%tag search [query]`<br>
> *This command searches for tag names that contain the given query. If no query is provided, the full tag list will be returned.*

<a name="timefor">**timefor**</a><br>
Usage: `%%timefor [username]`<br>
Aliases: tf time<br>
*This command uses the current time in conjunction with the 'timezone' field in a user's profile to determine what time it is for them.*

> **timefor timezones**<br>
> Usage: `%%timefor timezones`<br>
Aliases: list<br>
> *This command provides a list of all available timezones. Note that these are separated by spaces.*

<a name="welcomeguide">**welcomeguide**</a><br>
Usage: `%%welcomeguide`<br>
Aliases: newuserguide welcomeme<br>
*This command sends the server's current welcome DM to the user who uses the command. This is useful if and admin changes the DM, or if the user misses the DM.*

<a name="youtube">**youtube**</a><br>
Usage: `%%youtube <query>`<br>
Aliases: yt<br>
*This command finds the top Youtube result for the given query.*


# Moderator Commands
<a name="tag">**tag**</a><br>
> **tag override**<br>
> Usage: `%%tag override <tagname> [new contents]`<br>
> *This command overrides or deletes local tags on the server. This can be used to "disable" unwanted tags, or to use an existing tag for something else.*

> > **tag override list**<br>
> > Usage: `%%tag override list`<br>
> > *This command shows which tags have been overridden on the server.*

<a name="ban">**ban**</a><br>
Usage: `%%ban <username> for [reason]`<br>
*This command bans a user from the server, and deletes any of their messages from within the past 7 days.*

> **ban byid**<br>
> Usage: `%%ban byid <id> for [reason]`<br>
Aliases: hack id<br>
> *This command bans a user by their ID, even if they are not on the server or %% cannot directly see their account*

> **ban list**<br>
> Usage: `%%ban list`<br>
> *This command references the server's banlist and lsits the users.*

<a name="clean">**clean**</a><br>
Usage: `%%clean <parameters> for [reason]`<br>
Aliases: clear purge<br>
*This command is to remove many messages quickly. Pinned messages are ignored. Messages can be filtered with various parameters. Mutliple arguments can be used, and the order of parameters does not matter. The following parameters are supported:
 `<numPosts>` - number of posts to delete; between 2 and 1000
 `bots` - cleans messages by bots
 `embeds` - cleans messages with embeds
 `links` - cleans messages containing links
 `images` - cleans messages with uploaded or embeded images or videos
 `@user` - cleans messages only from the provided user
 `userId` - cleans messages only from the provided user (via id)
 `"quotes"` - cleans messages containing the text in quotes
 `` `regex` `` - cleans messages that match the regex*

<a name="kick">**kick**</a><br>
Usage: `%%kick <username> for [reason]`<br>
*This command kicks the specified user from the server.*

<a name="mute">**mute**</a><br>
Usage: `%%mute <username> for <time> for [reason]`<br>
*This command applies the "Muted" role to the specified user for the specified length of time. The muted role can be set up however you wish, although the recommended can be used with `%%mute setup`. If a user is muted, leaves the server, and rejoins during the time they should still be muted, the role will be re-applied on entry.*

> **mute list**<br>
> Usage: `%%mute list`<br>
> *This command shows the list of users that are muted on the server.*

<a name="note">**note**</a><br>
Usage: `%%note <username> for <reason>`<br>
*This command adds a note (tied to a user) to the modlog.*

> **note check**<br>
> Usage: `%%note check <user>`<br>
> *This command searches the modlog for any actions related to the user.*

> **note checkid**<br>
> Usage: `%%note checkid <userId>`<br>
> *This command searches the modlog for any actions related to the user.*

<a name="reason">**reason**</a><br>
Usage: `%%reason <[casenum] content>`<br>
*This command is used to add a reason (and claim ownership) of an entry in the moderation log. By default, this will only affect your most recent (or the most recent unclaimed) entry. To enter the reason for a specific entry, include the case number of the entry at the beginning of the reason.*

<a name="softban">**softban**</a><br>
Usage: `%%softban <username> for [reason]`<br>
*This command first bans a user from the server, clearing any messages within the past 24 hours. Shortly after, the user is unbanned, and a 24 hour mute is applied (they will be muted if they return to the server within 24 hours). This command is essentially clean, kick, and mute wrapped into one easy command.*

<a name="unban">**unban**</a><br>
Usage: `%%unban <username> for [reason]`<br>
*This command unbans a user from the server, allowing them to rejoin the server.*

> **unban byid**<br>
> Usage: `%%unban byid <id> for [reason]`<br>
Aliases: hack id<br>
> *This command unbans a user, given their ID*

<a name="unmute">**unmute**</a><br>
Usage: `%%unmute <username> for [reason]`<br>
*This command removes the "Muted" role from the specified user. The muted role can be set up however you wish, although the recommended can be used with `%%mute setup`.*


# Admin Commands
<a name="colorme">**colorme**</a><br>
> **colorme add**<br>
> Usage: `%%colorme add <rolename>`<br>
> *This command adds a role that can be recolored using the colorme command.*

> **colorme remove**<br>
> Usage: `%%colorme remove <rolename>`<br>
> *This command removes a role that can be recolored from the colorme command.*

<a name="contest">**contest**</a><br>
> **contest create**<br>
> Usage: `%%contest create <contestname> <time until start> | <length of contest> <rules>`<br>
Aliases: add<br>
> *Thic command creates a new contest on the server. A name must be provided for the contest, as well as how long until the contest should start, how long the contest should run for, and the rules of the contest. A | (vertical pipe) MUST be included between the first set of time units (time until start) and the second set (length of contest).*

> **contest edit**<br>
> Usage: `%%contest edit <contestname> <change in starttime> | <change in endtime> [rules]`<br>
> *Thic command is used to edit an existing contest. The time values are the difference in time from the already-established endpoints. If rules are included they will replace the current rules. If no rules are included, the existing rules will bekept.*

> **contest getentries**<br>
> Usage: `%%contest getentries <contestname>`<br>
> *This contests compiles all the entries for a contest and uploads them (in a .txt file) to the current chat.*

<a name="profile2">**profile2**</a><br>
> **profile2 addfield**<br>
> Usage: `%%profile2 addfield <name>`<br>
Aliases: newfield<br>
> *This command adds a new custom field to the server. Members of the server can then set this field in their profile, and it will be shown when the command is used within the server. If the provided field matches the name of a default field that has been disabled, it will be re-enabled.*

> **profile2 removefield**<br>
> Usage: `%%profile2 removefield <name>`<br>
Aliases: deletefield disablefield<br>
> *This command removes an existing custom field from the server. If the provided field matches the name of a default field, it will be disabled.*

<a name="roleme">**roleme**</a><br>
> **roleme add**<br>
> Usage: `%%roleme add <rolename>`<br>
> *This command adds a role that can be self-assigned using the roleme command.*

> **roleme max**<br>
> Usage: `%%roleme max <number>`<br>
> *This command sets the max number of self-assignable roles a user can give themself using the roleme command. Set this to 0 for no maximum.*

> **roleme remove**<br>
> Usage: `%%roleme remove <rolename>`<br>
> *This command removes a role that can be self-assigned from the roleme command.*

<a name="room">**room**</a><br>
> **room assign**<br>
> Usage: `%%room assign <user>`<br>
> *This command converts a non-Spectra room to a room owned by the given user*

> **room check**<br>
> Usage: `%%room check`<br>
> *This command checks if a room is a Spectra room*

> **room mode**<br>
> Usage: `%%room mode <mode>`<br>
> *This command sets the mode for the room commands. In normal mode, users can create both private text channels and temporary voice channels. Textonly and Voiceonly are for limiting to one type, and NoCreation prevents creating new rooms.*

> **room permanent**<br>
> Usage: `%%room permanent <true|false>`<br>
> *This room is used to convert a regular (non-Spectra room) to a permanent room, or convert a Spectra room to a regular room.*

<a name="tag">**tag**</a><br>
> **tag import**<br>
> Usage: `%%tag import <tagname>`<br>
> *This command imports a tag as a psuedo-command on the server. For example, if the tag `hug` was imported, you would be able to use `%%hug` instead of `%%tag hug`*

> **tag mirror**<br>
> Usage: `%%tag mirror <servername>`<br>
> *This command allows the current server to "mirror" all tags from the provided server. This means that calling a tag here can use the version from any mirrored servers if the local version does not exist for this server.*

> > **tag mirror list**<br>
> > Usage: `%%tag mirror list`<br>
> > *This command shows the list of servers that have their tags mirrored onto the server.*

> **tag mode**<br>
> Usage: `%%tag mode <mode>`<br>
> *This command sets the tag mode. In global mode, all existing tags are available on the server. In local mode, the only available tags will be those that were created by users on the server.*

> **tag unimport**<br>
> Usage: `%%tag unimport <tagname>`<br>
> *This command un-imports a tag from being a pseudo-command.*

> **tag unmirror**<br>
> Usage: `%%tag unmirror <servername>`<br>
> *This command un-mirrors a server, so its tags are no longer available on the current server.*

<a name="mute">**mute**</a><br>
> **mute setup**<br>
> Usage: `%%mute setup [confirmation]`<br>
> *This command sets up the "Muted" role on the server. The default configuration disallows sending messages in any channels, as well as being unable to connect to voice channels. It it recommened to create all channels on the server before running this setup.*

<a name="announce">**announce**</a><br>
Usage: `%%announce <channel> <rolename> | <announcement text>`<br>
*This command makes an announcement that mentions all users with the provided role, even if the role is not normally mentionable. The message will be appended with the role mention, unless `{role}` is included, which will be replaced by the mention.*

<a name="cmd">**cmd**</a><br>
Usage: `%%cmd <disable|enable|list>`<br>
*This command (formerly known as "toggle"), is used to enable or disable commands on the server. When a command is disabled, it can still be used in any channel with "{commandname}" in the topic. For example, if speakerphone is disabled, it can still be used in a channel if the topic includes {speakerphone}.*

> **cmd disable**<br>
> Usage: `%%cmd disable <command>`<br>
> *This command disables another command. Only regular and moderator commands can be disabled; Admin commands cannot. Any first-level command can be disabled (like tag, but not tag create).*

> **cmd enable**<br>
> Usage: `%%cmd enable <command>`<br>
> *This command enables a different command. Any command in the disabled-commands list can be enabled.*

> **cmd list**<br>
> Usage: `%%cmd list`<br>
> *This command lists the disabled commands on the server. If you see a command on the list that doesn't exist, you should still be able to "enable" it (to take it off the list). If you believe your disabled-commands list is corrupted, please contact jagrosh.*

<a name="feed">**feed**</a><br>
Usage: `%%feed <feedtype>`<br>
Aliases: log<br>
*This command sets up or removes feeds on the server.*

> **feed announcements**<br>
> Usage: `%%feed announcements <channel>`<br>
> *This command sets the `announcements` feed, which is used for jagrosh to send important information and updates about Spectra.*

> **feed list**<br>
> Usage: `%%feed list`<br>
> *This command shows the current feeds on the server, as well as their locations, and any options that have been set.*

> **feed modlog**<br>
> Usage: `%%feed modlog <channel> [options]`<br>
> *This command is used to set the `modlog` feed. This feed keeps track of moderator actions taken on the server, such as kicks, bans, mutes, and cleans, as well as the reasons for the actions (if included in the command).*

> **feed remove**<br>
> Usage: `%%feed remove <feed name>`<br>
Aliases: clear delete<br>
> *This command removes a feed from the server, and clears any option on that feed.*

> **feed serverlog**<br>
> Usage: `%%feed serverlog <channel> [options]`<br>
> *This command sets the `serverlog` feed, which displays various activity on the server, including message deletes, message edits, username changes, avatar changes, nickname changes, server joins, server leaves, and room changes. Additionally, options can be provided to exclude some or all users and/or actions from this feed. For more details on these options, please read <https://github.com/jagrosh/Spectra/wiki/Serverlog-Feed-Parameters>.*

> **feed taglog**<br>
> Usage: `%%feed taglog <channel>`<br>
> *This command sets the `taglog` feed, which displays any tag changes by users on the current server. The full tag log can be found on jagrosh's bot server.*

> **feed timezone**<br>
> Usage: `%%feed timezone <timezone>`<br>
Aliases: time<br>
> *This command sets the timezone for feeds for the server.*

> **feed twitch**<br>
> Usage: `%%feed twitch <channel> [options]`<br>
> *This command sets the `twitch` feed, which displays when users on the server begin or end streaming sessions on twitch. To only show streams for some users, insert their IDs in the feed options in the form +sID. Example: `+s113156185389092864`*

<a name="ignore">**ignore**</a><br>
Usage: `%%ignore <add|list|remove>`<br>
*This command is used to make Spectra ignore a user, a role, or a channel. Spectra will not respond to commands or text by these users, users with these roles, or messages in these channels. However, Admins will not be ignored.*

> **ignore addchannel**<br>
> Usage: `%%ignore addchannel <channelname>`<br>
> *This command adds a channel to the ignore list.*

> **ignore addrole**<br>
> Usage: `%%ignore addrole <rolename>`<br>
> *This command adds a role to the ignore list. If the @​everyone role is added, Spectra will ignore all users without roles.*

> **ignore adduser**<br>
> Usage: `%%ignore adduser <username>`<br>
> *This command adds a user to the ignore list.*

> **ignore list**<br>
> Usage: `%%ignore list`<br>
> *This command lists the users, roles, and channels that are ignored on the server.*

> **ignore removechannel**<br>
> Usage: `%%ignore removechannel <channelname>`<br>
> *This command removes a channel from the ignore list.*

> **ignore removerole**<br>
> Usage: `%%ignore removerole <rolename>`<br>
> *This command removes a role from the ignore list.*

> **ignore removeuser**<br>
> Usage: `%%ignore removeuser <username>`<br>
> *This command removes a user from the ignore list.*

<a name="leavemsg">**leavemsg**</a><br>
Usage: `%%leavemsg <message>`<br>
*This command sets the leave message for the server. This message supports JagTag and can include things like the user's name, server information, and more. See `%%tag help` for more information about JagTag.*

> **leavemsg channel**<br>
> Usage: `%%leavemsg channel <channel>`<br>
> *This command sets the channel that the leave message will send to.*

> **leavemsg clear**<br>
> Usage: `%%leavemsg clear`<br>
Aliases: remove delete<br>
> *This command clears the server's leave message.*

<a name="mod">**mod**</a><br>
Usage: `%%mod <add|list|remove>`<br>
*This command is for giving roles or users access to Spectra's moderator commands.*

> **mod addrole**<br>
> Usage: `%%mod addrole <rolename>`<br>
> *This command is used to add a role to the moderator list.*

> **mod adduser**<br>
> Usage: `%%mod adduser <username>`<br>
> *This command is used to add a user to the moderator list.*

> **mod list**<br>
> Usage: `%%mod list`<br>
> *This command lists the users and roles that have access to Spectra's moderator commands. Users within the roles have access, but are not listed.*

> **mod removerole**<br>
> Usage: `%%mod removerole <rolename>`<br>
> *This command is used to remove a role from the moderator list.*

> **mod removeuser**<br>
> Usage: `%%mod removeuser <username>`<br>
> *This command is used to remove a user from the moderator list.*

<a name="prefix">**prefix**</a><br>
Usage: `%%prefix <add|list|remove>`<br>
*This command is for adding, removing, and viewing the prefixes for the server. Multiple prefixes can be set. The prefix %% is permanent and cannot be removed. The prefix // is enabled by default, but can be removed.*

> **prefix add**<br>
> Usage: `%%prefix add <prefix>`<br>
> *This command adds a prefix. Prefixes already on the list cannot be added. Prefixes may contain spaces and other special characters.*

> **prefix list**<br>
> Usage: `%%prefix list`<br>
> *This command lists all of the prefixes that Spectra will respond to on the current server.*

> **prefix remove**<br>
> Usage: `%%prefix remove <prefix>`<br>
> *This command removes a prefix from the list. The prefix %% is permanent and cannot be removed.*

<a name="role">**role**</a><br>
Usage: `%%role <subcommand>`<br>
*This command is for basic role management on the server*

> **role join**<br>
> Usage: `%%role join <rolename> | [phrase]`<br>
Aliases: auto<br>
> *This command is used to set a role that can automatically be given to users. If no phrase is assigned, the role will be given the first time they send any message (within 30 minutes of joining). If the server's verification is set to None, the role will be given right when they join. If a phrase is provided, they will be given the role when they type that exact phrase. Only 1 auto role can be set; any new auto role will override the previous. For self-assignable roles, please see the `roleme` command.*

> > **role join clear**<br>
> > Usage: `%%role join clear`<br>
> > *This command clears the auto-role, so that no roles are given to users when they say a phrase or send a message*

> **role color**<br>
> Usage: `%%role color <color> <rolename>`<br>
> *This command sets the color of a role, using a hex or integer value.*

> **role create**<br>
> Usage: `%%role create <role name>`<br>
> *This command creates a new, blank role of the specified name.*

> **role give**<br>
> Usage: `%%role give <rolename> to <username>`<br>
> *This command gives the specified role to the specified user.*

> **role keep**<br>
> Usage: `%%role keep <true|false>`<br>
Aliases: perma<br>
> *This command is to set the role permanence setting on the server. This means that if a user leaves the server, and returns, any roles they had before they left (excluding any roles including or above Spectra's highest) will be reapplied. Note that if a user is off the server for more than a week, the roles will "expire" and no longer be applied.*

> **role take**<br>
> Usage: `%%role take <rolename> from <username>`<br>
> *This command takes the specified role from the specified user.*

<a name="say">**say**</a><br>
Usage: `%%say <text>`<br>
*This command can be used by server admins to make Spectra say text. If the first word in the provided text is a channel mention, Spectra will say the text there instead.*

<a name="welcomedm">**welcomedm**</a><br>
Usage: `%%welcomedm <clear|set> <pagenum>`<br>
*This command sets or clears a page of the Direct Message that is sent to users when they join the server.*

> **welcomedm clear**<br>
> Usage: `%%welcomedm clear <pagenum>`<br>
> *This command clears a page of the Direct Message that is sent to new users when they join the server*

> **welcomedm set**<br>
> Usage: `%%welcomedm set <pagenum> <contents>`<br>
> *This command sets a page of the Direct Message that is sent to new users when they join the server*

<a name="welcomemsg">**welcomemsg**</a><br>
Usage: `%%welcomemsg <message>`<br>
*This command sets the welcome message for the server (that is sent when users join). This message supports JagTag and can include things like the user's name, server information, and more. See `%%tag help` for more information about JagTag.*

> **welcomemsg channel**<br>
> Usage: `%%welcomemsg channel <channel>`<br>
> *This command sets the channel that the welcome message will send to.*

> **welcomemsg clear**<br>
> Usage: `%%welcomemsg clear`<br>
Aliases: remove delete<br>
> *This command clears the server's welcome message.*
