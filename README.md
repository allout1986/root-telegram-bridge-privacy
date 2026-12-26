# Privacy Policy: eBazarr Bot

**Effective date:** 26 December 2026

This policy covers **eBazarr Bot**, a bot for Root ("the bot"), operated by eBazarr. The bot copies messages between Root channels, Telegram groups, channels or forum topics, and Discord channels or threads that a community's admins have linked together, and helps a Root community's staff run it: moderation, a word filter, spam and raid protection, verification, tickets, and the other features listed below. Root's own privacy policy covers Root itself; this page covers only the bot.

## What the bot handles

**Messages in linked channels.** When someone posts in a linked Root channel, Telegram chat or Discord channel, the bot reads the message and posts a copy in each of the other chats it is linked with. The copy includes:
- the author's display name and which platform they wrote on
- the text, formatting, and any reply, edit or reaction
- attached photos, videos, GIFs and files

The bot only relays channels and chats that have been linked. It does not read direct messages. Telegram and Discord send the bot every message in the groups and servers it has been added to; messages from chats that are not linked are discarded as they arrive and are not kept in the bot's database. The one exception is a bridge command (such as `!bridge link`), which the bot answers in the chat it was typed in.

**Moderation in Root.** A community can turn on moderation by choosing moderators in the bot's settings. The bot then checks each new message in the Root channels it can see for a moderation command. It doesn't keep the messages it checks. When someone is warned, timed out, kicked, banned or unbanned, the bot records it as described below. If the moderation admins turn on automatic escalation, the bot counts a member's recorded warnings each time they get a new one, and can time out, kick or ban them by itself when there are too many. Moderation covers only the Root community, not its linked Telegram or Discord chats.

**Word filter in Root.** A community's moderation admins can list words they don't allow. The bot then checks new and edited messages in the Root channels it can see for those words, and keeps nothing about messages without one. When a member's message has a listed word, the bot deletes it, normally posts it again with the word changed and the member's display name, and records it as described below. Messages copied into Root from Telegram or Discord are changed in the copy and not recorded.

**Spam protection in Root.** When a community's moderation admins turn it on, the bot also checks messages for scam links, invites, mass mentions and repeated or rapid posting. To notice repeats, it remembers for about a minute, in memory only, when and where each member posted and a fingerprint of the message, not its text. It deletes messages it finds to be spam. It keeps a count of each kind for 7 days, without who sent them.

**Time-outs in Root.** While a member is timed out, by a moderator, automatic escalation or spam protection, the bot deletes the messages they post and doesn't keep them.

**Other features in Root.** Each is off until a community's moderation admins turn it on, except slow mode, lockdown and purging, which moderators use when needed.

- **Staff notes:** moderators can write notes about a member. The member isn't told, but can ask the community's admins what is recorded.
- **Reports:** a member can report a message. The bot shows staff the message, who wrote it and the reason. Staff can also see who reported it.
- **Message log:** the bot keeps a copy of each member's message in the channels it can see, and shows staff what was deleted or edited. It also records when members join, leave, or change name or roles.
- **Self-assigned roles:** the bot reads reactions to its role messages to give or take roles. It doesn't keep them.
- **Returning roles:** the bot remembers each member's roles, to give them back if they rejoin.
- **Verification:** the bot looks at how old a new member's Root account is, whether they have a profile picture, whether their name is like that of someone who is banned, and whether staff removed them before. It may ask questions, and shows the answers to staff.
- **Raid protection:** the bot remembers who joined during a raid, so staff can let them in or ban them. It can time out or kick new members by itself.
- **Welcome messages:** the bot posts new members' names, and those of members who leave if the community wants that. It doesn't keep them.
- **Suggestions, starboard and trader reputation:** the bot posts what members suggest, copies of messages that many people starred, and what members say about a trade, each with their name. Anyone who can read those channels can see them. Staff see a bad vouch first.
- **Counting game:** the bot reads the numbers in the counting channel and keeps each member's score.
- **Auto responses:** the bot looks for listed phrases in messages and keeps nothing about who wrote them.
- **Tickets:** a member can open a private channel with staff. The bot saves what is written there, including earlier versions and deleted messages, which only staff can read. It can post closed tickets in a channel for staff.
- **Staff posting:** the bot posts what staff write, now or at a set time.
- **Anti-nuke:** the bot looks at who banned each member. When one person bans many people quickly, it can take away their roles.

## What the bot stores, and for how long

The bot keeps a small database in Root's bot hosting. **It does not store the text of messages or the files attached to them,** except where the table below says so.

| Data | Why | How long |
|---|---|---|
| Linked channels and chats: Root channel, Telegram chat and topic, and Discord channel IDs and their names (a Discord name includes the server's name) | To know where to send copies | Until an admin unlinks them, the channel is deleted, or the bot is removed from the Telegram chat or Discord server |
| Message ID sets: which Root, Telegram and Discord messages are copies of each other | So replies, edits, deletes and reactions reach the right copies | 30 days |
| Reactions: the Root, Telegram or Discord user ID and emoji of each reaction on a copied message | To show the right reactions in the other chats and remove them when people take them back | 30 days (deleted with the message ID sets) |
| Moderation records: the action, the Root user IDs and display names of the member and the moderator, the reason, when it happened, when a ban or time-out ends and who cancelled a warning | So moderators can see a member's history | Until a moderator deletes them on request, or the bot is uninstalled |
| Filtered messages: the original text of a message the word filter acted on, the words it matched, the author's Root user ID and display name, the channel, the time, and the IDs of the bot's posts that replaced it | So moderators can see what was changed, and authors can take their post down | The text for 90 days. The rest until a moderator deletes it on request, or the bot is uninstalled |
| Settings of each feature: rules, listed words and websites, messages and answers written by staff, options, chosen or exempt roles and channels, and members the community's owner trusts | To run them | Until an admin removes them or the bot is uninstalled |
| Staff notes: the text, who wrote it and who it is about | So staff can share what they know | Until staff delete it, or the bot is uninstalled |
| Reports: the reported message's text and file names, its author, who reported it, why, and what staff did | So staff can deal with it | The text and reasons for 90 days, once dealt with. The rest until a moderator deletes it on request, or the bot is uninstalled |
| Purged messages: the text, file names, author and time of messages a moderator deleted with `!purge` | So staff can check what was deleted | 90 days |
| Message log: the text, earlier versions, file names, author, channel and time of members' messages, and members' joins, leaves, and name and role changes | So staff can see what was deleted, edited or changed | As long as the community chooses, 30 days by default and at most 90. All of it is deleted when the feature is turned off |
| Returning roles: each member's Root user ID, display name and roles, and when they left | To give their roles back if they rejoin | Until a moderator deletes them on request, or the bot is uninstalled |
| Verification: the Root user ID and display name, the reasons for a closer look, the questions and answers, who decided and when | So staff can decide, and people let in before needn't do it again | Until a moderator deletes them on request, or the bot is uninstalled |
| Raids: when they were, and the Root user ID and display name of who joined | So staff can let them in or ban them | Until a moderator deletes them on request, or the bot is uninstalled |
| Suggestions: the text, the author's Root user ID and display name, when it was made, the result of the vote and the staff's decision | To show and decide on them | Until staff remove them or a moderator deletes them on request, or the bot is uninstalled |
| Starred messages: the text, file names, author, channel and number of stars | To keep the starboard up to date | Until the message is deleted or loses its stars, a moderator deletes them on request, or the bot is uninstalled |
| Counting scores: the Root user ID, display name and score | To show the best counters | Until a moderator deletes them on request, or the bot is uninstalled |
| Vouches: who gave and received them, the comment, when, and what staff decided | So members can check a trader | Until a moderator deletes them on request, or the bot is uninstalled. The comment is deleted when someone takes their vouch back |
| Tickets: who opened them, what they are about, and the text, earlier versions, file names, author and time of each message | So staff can help, and read them later | The text for 90 days after the ticket is closed. The rest until a moderator deletes it on request, or the bot is uninstalled |
| Members who can't open tickets: their Root user ID | To stop them from opening more | Until staff undo it, or the bot is uninstalled |
| Staff posts: the text, channel, time and who wrote them | To send and change them | Until staff cancel them or a moderator deletes them on request, or the bot is uninstalled |
| Attack alarms: the Root user ID and display name of the person, the roles taken away and when | So the owner can undo a false alarm | Until a moderator deletes them on request, or the bot is uninstalled |
| Moderation log channel: the Root channel moderators chose | To post moderation actions there | Until it is turned off or the bot is uninstalled |
| Link codes: a one-time code and the chat that asked for it | To pair two chats | 10 minutes, or until used |
| Technical state: Telegram update position, the ID of the last Discord message seen, the bot's own user IDs, emoji names, last-online time | To run reliably, catch up after a restart, and avoid duplicate or looping messages | Until the bot is uninstalled |

Display names are held in memory for up to 10 minutes to avoid repeated lookups, and are not written to the database. The names of Discord servers and channels the bot can see are also held in memory while it runs, to label links and to show channel mentions as text.

To post a file into Telegram or Discord, the bot may download it and upload it there. The file is held in memory only for that moment and is never written to storage.

Error reports for community admins go to the community's app log in Root. They describe problems such as connection errors, missing permissions or removed links, and can name the channel or chat concerned. They do not contain message content. Access tokens are removed from them.

The bot also writes a technical log that Root keeps for the bot's developer, eBazarr, to find faults. It records events, not conversations: message, channel and user IDs, channel names, and for files and links attached to a message their type, size, name and address. It does not record message text.

When someone uses a link command in Discord, the bot asks Discord for the server's roles to check that the person may link channels. The answer is used for that check and not stored.

## Who else receives data

- **Telegram** receives copies of messages from the Root channels and Discord channels linked with a Telegram chat: the author's display name, the text and the attachments. Telegram's [privacy policy](https://telegram.org/privacy) applies to it.
- **Discord** receives copies of messages from the Root channels and Telegram chats linked with a Discord channel, in the same way. If a community uses both Discord and spam protection, the bot asks Discord which server a Discord invite posted in Root leads to; it sends only the invite's code. Discord's [privacy policy](https://discord.com/privacy) applies to it. A community that has not set a Discord bot token sends nothing to Discord.
- **Other members of the Root community** can see the bot's replies to moderation commands, and its moderation log, in the channels where they are posted. The log shows the original text of filtered messages and of messages removed as spam. Someone who is warned or timed out, or whose message is removed, also gets a Root notification with the reason. Moderation records and what the features above post are not sent to Telegram or Discord.
- **Root** receives copies of messages from linked Telegram chats and Discord channels in the same way, and hosts the bot and its database. Root's privacy policy applies to it. A file posted in Discord appears in Root as a link to Discord's own file address, so opening it fetches the file from Discord.
- **Cloudflare** (only if the community has set up the optional media link Worker): Root bots can't upload files, so Telegram photos and files appear in Root as links to a small Cloudflare Worker. When someone opens a link, the Worker fetches the file from Telegram and passes it on. It stores nothing itself, but Cloudflare may cache the file for up to 24 hours, and its request logs can include the file name, time and the viewer's browser details. The Worker is run by whoever set it up for the community, which may be the community's admins rather than eBazarr.

Data is not sold, used for advertising or shared with anyone else.

## Settings admins enter

Community admins enter a Telegram bot token, a Discord bot token, or both, and optionally a media link address and secret, in the bot's settings in Root. Root stores these settings, and anyone in the community with permission to manage apps can see them.

## Your choices and deleting data

- **Community admins** can stop the bridge at any time with `!bridge unlink` in Root or Discord, or `/unlink` in Telegram. This deletes that chat's stored link straight away. Uninstalling the bot removes it from the community.
- **Message copies** already posted are ordinary messages on Root, Telegram or Discord. Delete them there. Deleting a Root or Discord message also deletes its copies on the other platforms. Telegram doesn't tell bots about deletions, so deleting on Telegram does not remove the copies; ask a moderator of the other chat to remove them.
- **Moderation records** can be deleted by the moderators of the Root community that holds them, so ask them first. Deleting removes what every feature has recorded about you, such as cases, filtered messages, notes, reports, tickets and vouches, and takes your name off cases you handled as a moderator. It does not lift a ban, which Root keeps, or delete messages already posted in Root.
- **To ask for deletion** of anything the bot stores about you, contact [ebazarr@greybuys.com](mailto:ebazarr@greybuys.com). Include the community and, if you can, the platform user ID or the messages concerned. We will reply within 30 days. The table above says which data is deleted automatically, and when.

## Children

The bot is not aimed at children. It follows the age rules of Root, Telegram and Discord.

## Changes

If this policy changes, the new version will be posted at this address with a new effective date.

## Contact

[ebazarr@greybuys.com](mailto:ebazarr@greybuys.com)
