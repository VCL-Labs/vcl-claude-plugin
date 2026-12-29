# VibeCodingList for Claude Code

Launch your app on VibeCodingList (VCL), a community where builders give each other feedback. Ask one focused feedback question, then turn the feedback you get into your next fixes. Without an account you can search public VCL projects, template catalogues and Vibe Jams (hackathons and build challenges), and read VCL's published State of Vibe Coding research.

Beta. Works in Claude Code. The Claude apps (claude.ai, desktop chat, mobile, Cowork) are not supported yet.

Getting started and help: [vibecodinglist.com/claude](https://vibecodinglist.com/claude)

## Connect your VCL account

Search and research work straight away. For your own listings and feedback you need a VCL account (create one on [vibecodinglist.com](https://vibecodinglist.com) first) and one sign-in:

1. In Claude Code, open the MCP server list, choose `plugin:vibecodinglist:vcl`, then Authenticate. If the server is not in the list, start Claude Code again. For the exact steps, ask Claude "How do I sign in to VibeCodingList?" or see the [help page](https://vibecodinglist.com/claude).
2. Your browser opens VibeCodingList. Sign in and tick the permissions you want. The first time, only the first is ticked for you. Finish within 5 minutes. After that, start again at step 1.
3. Approve. Claude Code confirms that you are signed in.

| Permission | What it allows |
|---|---|
| Connect to public VCL data and verify my account (always required) | Check which VCL account is connected. |
| Read my project listings and moderation status | List your projects with their moderation status and saved feedback question. Claude also uses this to find your project before it edits a listing or reads feedback. |
| Submit and edit my project listings | Submit a new listing, or change the fields you choose on a listing you own. |
| Read feedback and mission findings for projects I own | Read feedback and mission findings on projects you own. |

To add a permission later, repeat steps 1 to 3, but choose Re-authenticate. The permissions you approved earlier are already ticked. If you stop before approving, you are signed out on this computer: sign in again.

The sign-in is stored for your user on this computer, not per project. Before you approve a listing, check the account name Claude shows.

To disconnect, open [Connected agents on VCL](https://vibecodinglist.com/me/developer?tab=mcp) and choose Disconnect next to every entry named "Claude Code (plugin:vibecodinglist:vcl)"; there can be more than one. Signing out inside Claude Code removes the sign-in from your computer but may not end the connection.

## Try

- Prepare a VCL listing for this app and help me choose one useful feedback question.
- Turn the feedback on my project into a prioritized plan with links to the original comments.
- Find VCL projects about recipes.

For a listing you need the web address of your app and a link to a cover image that opens without signing in. The plugin tells Claude to show you the exact listing or change and to ask before it submits or edits anything. VCL cannot see your conversation, so read what Claude shows you before you agree.

New listings wait for VCL moderation before they appear publicly, which can take a few weeks. Before other members can leave public feedback on your own app, you also have to take one step for it outside the plugin: review another member's project on VCL (your review has to pass VCL's quality check), add the VCL badge to your site and verify it (it has to stay there), or buy a Launch Pack. Changes to a listing that is already live show on it straight away, without another review.

## What is sent where

The plugin adds one remote server, https://vibecodinglist.com/mcp/claude, and five skills. The skills are plain instructions. The plugin contains no program code, so the plugin itself runs nothing and reads no files on your computer. Claude may read your project to draft a listing or a plan, as in any Claude Code session. VCL receives what Claude puts into a tool request, for example your search words and the listing or change you approve. No tool asks for your code, your files or your conversation. VCL takes the cover image from the link in the listing and stores a copy that anyone can open. The answers go to Claude and its model provider. Sign-in happens in your browser, so the plugin never sees your password; Claude Code keeps the sign-in on your computer. To check a template's availability or license, or a Vibe Jam's rules and prizes, Claude may use its own web tools to open the page of the template catalogue or of the jam's organizer. The plugin asks Claude only to read these pages, not to send anything there. Details: [privacy policy](https://vibecodinglist.com/privacy#connected-assistants)

## Limits

The plugin cannot delete a listing, spend money, claim or pay out rewards, buy promotion, or read private feedback on another builder's project. It cannot change a listing's URL or its AI tools: edit those on VCL. It reads feedback and mission findings from the last 90 days at most.

## Help

[vibecodinglist.com/claude](https://vibecodinglist.com/claude) or hello@vibecodinglist.com, also for security problems. Never send passwords or other sign-in details.

MIT License. Claude and Claude Code are products of Anthropic. VibeCodingList is not affiliated with or endorsed by Anthropic.
