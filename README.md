# Privacy Policy: Root ↔ Telegram ↔ Discord Bridge

**Effective date:** 24 December 2026

This policy covers the **Root ↔ Telegram ↔ Discord Bridge** bot for Root ("the bot"), operated by eBazarr. The bot copies messages between Root channels, Telegram groups, channels or forum topics, and Discord channels or threads that a community's admins have linked together. Root's own privacy policy covers Root itself; this page covers only the bot.

## What the bot handles

**Messages in linked channels.** When someone posts in a linked Root channel, Telegram chat or Discord channel, the bot reads the message and posts a copy in each of the other chats it is linked with. The copy includes:
- the author's display name and which platform they wrote on
- the text, formatting, and any reply, edit or reaction
- attached photos, videos, GIFs and files

The bot only relays channels and chats that have been linked. It does not read direct messages. Telegram and Discord send the bot every message in the groups and servers it has been added to; messages from chats that are not linked are discarded as they arrive and are not kept in the bot's database. The one exception is a bridge command (such as `!bridge link`), which the bot answers in the chat it was typed in.

## What the bot stores, and for how long

The bot keeps a small database in Root's bot hosting. **It does not store the text of messages or the files attached to them.**

| Data | Why | How long |
|---|---|---|
| Linked channels and chats: Root channel, Telegram chat and topic, and Discord channel IDs and their names (a Discord name includes the server's name) | To know where to send copies | Until an admin unlinks them, the channel is deleted, or the bot is removed from the Telegram chat or Discord server |
| Message ID sets: which Root, Telegram and Discord messages are copies of each other | So replies, edits, deletes and reactions reach the right copies | 30 days |
| Reactions: the Root, Telegram or Discord user ID and emoji of each reaction on a copied message | To show the right reactions in the other chats and remove them when people take them back | 30 days (deleted with the message ID sets) |
| Link codes: a one-time code and the chat that asked for it | To pair two chats | 10 minutes, or until used |
| Technical state: Telegram update position, the ID of the last Discord message seen, the bot's own user IDs, emoji names, last-online time | To run reliably, catch up after a restart, and avoid duplicate or looping messages | Until the bot is uninstalled |

Display names are held in memory for up to 10 minutes to avoid repeated lookups, and are not written to the database. The names of Discord servers and channels the bot can see are also held in memory while it runs, to label links and to show channel mentions as text.

To post a file into Telegram or Discord, the bot may download it and upload it there. The file is held in memory only for that moment and is never written to storage.

Error reports for community admins go to the community's app log in Root. They describe problems such as connection errors, missing permissions or removed links, and can name the channel or chat concerned. They do not contain message content. Access tokens are removed from them.

The bot also writes a technical log that Root keeps for the bot's developer, eBazarr, to find faults. It records events, not conversations: message, channel and user IDs, channel names, and for files and links attached to a message their type, size, name and address. It does not record message text.

When someone uses a link command in Discord, the bot asks Discord for the server's roles to check that the person may link channels. The answer is used for that check and not stored.

## Who else receives data

- **Telegram** receives copies of messages from the Root channels and Discord channels linked with a Telegram chat: the author's display name, the text and the attachments. Telegram's [privacy policy](https://telegram.org/privacy) applies to it.
- **Discord** receives copies of messages from the Root channels and Telegram chats linked with a Discord channel, in the same way. Discord's [privacy policy](https://discord.com/privacy) applies to it. A community that has not set a Discord bot token sends nothing to Discord.
- **Root** receives copies of messages from linked Telegram chats and Discord channels in the same way, and hosts the bot and its database. Root's privacy policy applies to it. A file posted in Discord appears in Root as a link to Discord's own file address, so opening it fetches the file from Discord.
- **Cloudflare** (only if the community has set up the optional media link Worker): Root bots can't upload files, so Telegram photos and files appear in Root as links to a small Cloudflare Worker. When someone opens a link, the Worker fetches the file from Telegram and passes it on. It stores nothing itself, but Cloudflare may cache the file for up to 24 hours, and its request logs can include the file name, time and the viewer's browser details. The Worker is run by whoever set it up for the community, which may be the community's admins rather than eBazarr.

Data is not sold, used for advertising or shared with anyone else.

## Settings admins enter

Community admins enter a Telegram bot token, a Discord bot token, or both, and optionally a media link address and secret, in the bot's settings in Root. Root stores these settings, and anyone in the community with permission to manage apps can see them.

## Your choices and deleting data

- **Community admins** can stop the bridge at any time with `!bridge unlink` in Root or Discord, or `/unlink` in Telegram. This deletes that chat's stored link straight away. Uninstalling the bot removes it from the community.
- **Message copies** already posted are ordinary messages on Root, Telegram or Discord. Delete them there. Deleting a Root or Discord message also deletes its copies on the other platforms. Telegram doesn't tell bots about deletions, so deleting on Telegram does not remove the copies; ask a moderator of the other chat to remove them.
- **To ask for deletion** of anything the bot stores about you, contact [ebazarr@greybuys.com](mailto:ebazarr@greybuys.com). Include the community and, if you can, the platform user ID or the messages concerned. We will reply within 30 days. Most stored data is deleted automatically within 30 days anyway.

## Children

The bot is not aimed at children. It follows the age rules of Root, Telegram and Discord.

## Changes

If this policy changes, the new version will be posted at this address with a new effective date.

## Contact

[ebazarr@greybuys.com](mailto:ebazarr@greybuys.com)
