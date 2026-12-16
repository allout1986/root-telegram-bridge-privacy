# Privacy Policy: Root ↔ Telegram Bridge

**Effective date:** 16 December 2026

This policy covers the **Root ↔ Telegram Bridge** bot for Root ("the bot"), operated by eBazarr. The bot copies messages between Root channels and Telegram groups, channels or forum topics that a community's admins have linked together. Root's own privacy policy covers Root itself; this page covers only the bot.

## What the bot handles

**Messages in linked channels.** When someone posts in a linked Root channel or Telegram chat, the bot reads the message and posts a copy on the other side. The copy includes:
- the author's display name and which platform they wrote on
- the text, formatting, and any reply, edit or reaction
- attached photos, videos, GIFs and files

The bot only reads channels and chats that have been linked. It does not read direct messages or unlinked channels.

## What the bot stores, and for how long

The bot keeps a small database in Root's bot hosting. **It does not store the text of messages or the files attached to them.**

| Data | Why | How long |
|---|---|---|
| Linked channels and chats: Root channel, Telegram chat and topic IDs and their names | To know where to send copies | Until an admin unlinks them, the channel is deleted, or the bot is removed from the Telegram chat |
| Message ID pairs: which Root message matches which Telegram message | So replies, edits, deletes and reactions reach the right copy | 30 days |
| Reactions: the user ID and emoji of each reaction on a copied message | To show the right reactions on the other side and remove them when people take them back | 30 days (deleted with the message pairs) |
| Link codes: a one-time code and the chat that asked for it | To pair a Root channel with a Telegram chat | 10 minutes, or until used |
| Technical state: Telegram update position, the bot's own user IDs, emoji names, last-online time | To run reliably and avoid duplicate or looping messages | Until the bot is uninstalled |

Display names are held in memory for up to 10 minutes to avoid repeated lookups, and are not written to the database.

Error reports for community admins go to the community's app log in Root. They describe problems such as connection errors or removed links, not message content. Access tokens are removed from them.

## Who else receives data

- **Telegram** receives copies of messages from linked Root channels: the author's display name, the text and the attachments. Telegram's [privacy policy](https://telegram.org/privacy) applies to it.
- **Root** receives copies of messages from linked Telegram chats in the same way, and hosts the bot and its database. Root's privacy policy applies to it.
- **Cloudflare** (only if the community has set up the optional media link Worker): Root bots can't upload files, so Telegram photos and files appear in Root as links to a small Cloudflare Worker. When someone opens a link, the Worker fetches the file from Telegram and passes it on. It stores nothing itself, but Cloudflare may cache the file for up to 24 hours, and its request logs can include the file name, time and the viewer's browser details. The Worker is run by whoever set it up for the community, which may be the community's admins rather than eBazarr.

Data is not sold, used for advertising or shared with anyone else.

## Settings admins enter

Community admins enter a Telegram bot token, and optionally a media link address and secret, in the bot's settings in Root. Root stores these settings, and anyone in the community with permission to manage apps can see them.

## Your choices and deleting data

- **Community admins** can stop the bridge at any time with `!bridge unlink` in Root or `/unlink` in Telegram. This deletes the stored link straight away. Uninstalling the bot removes it from the community.
- **Message copies** already posted are ordinary messages on Root or Telegram. Delete them there. Deleting a Root message also deletes its Telegram copy. Telegram doesn't tell bots about deletions, so deleting on Telegram does not remove the Root copy; ask a Root moderator to remove it.
- **To ask for deletion** of anything the bot stores about you, contact [ebazarr@greybuys.com](mailto:ebazarr@greybuys.com). Include the community and, if you can, the platform user ID or the messages concerned. We will reply within 30 days. Most stored data is deleted automatically within 30 days anyway.

## Children

The bot is not aimed at children. It follows the age rules of Root and Telegram.

## Changes

If this policy changes, the new version will be posted at this address with a new effective date.

## Contact

[ebazarr@greybuys.com](mailto:ebazarr@greybuys.com)
