# VibeCodingList for Claude Code

Launch your app on VibeCodingList (VCL), a community where builders give each other feedback. Ask one focused feedback question, then turn the feedback you get into your next fixes. Without an account you can search public VCL projects, template catalogues and Vibe Jams (hackathons and build challenges), and read VCL's published State of Vibe Coding research.

Beta. Works in Claude Code. The Claude apps (claude.ai, desktop chat, mobile, Cowork) are not supported yet.

## Install

Install it from Anthropic's plugin directory if you found it there, or directly from our repository.

From our repository, in Claude Code (2.1.275 or later):

    /plugin install vibecodinglist --marketplace VCL-Labs/vcl-claude-plugin

Claude Code asks you to confirm the marketplace and to choose where to install. The plugin is then active; if you do not see it, start a new session.

Or from a terminal (2.1.292 or later), then start a new session:

    claude plugin install vibecodinglist --marketplace VCL-Labs/vcl-claude-plugin

On older versions:

    /plugin marketplace add VCL-Labs/vcl-claude-plugin
    /plugin install vibecodinglist@vibecodinglist

## Update

If you installed it from our repository, it does not update by itself. Run these two commands in a terminal, then start a new session:

    claude plugin marketplace update vibecodinglist
    claude plugin update vibecodinglist@vibecodinglist

If you installed it from Anthropic's plugin directory, you do not need these commands: new versions come from the directory.

## Connect your VCL account

Search and research work straight away. For your own listings and feedback you need a VCL account (create one at https://vibecodinglist.com first) and one sign-in:

1. Run `/mcp`, choose `plugin:vibecodinglist:vcl`, then Authenticate. Or, from a terminal in your project's folder: `claude mcp login plugin:vibecodinglist:vcl`
2. Your browser opens VibeCodingList. Sign in and tick the permissions you want. The first time, only the first is ticked for you. The sign-in link is valid for 10 minutes.
3. Approve. Claude Code confirms that you are signed in.

| Permission | What it allows |
|---|---|
| Connect to public VCL data and verify my account (always required) | Check which VCL account is connected. |
| Read my project listings and moderation status | List your projects with their moderation status and saved feedback question. Claude also uses this to find your project before it edits a listing or reads feedback. |
| Submit and edit my project listings | Submit a new listing, or change the fields you choose on a listing you own. |
| Read feedback and mission findings for projects I own | Read feedback and mission findings on projects you own. |

To add a permission later, run `/mcp` again, choose Re-authenticate and tick it. The permissions you approved before start ticked. If you stop before approving, you are signed out on this computer: sign in again.

The sign-in is stored for your user on this computer, not per project. Before you approve a listing, check the account name Claude shows.

To disconnect, open Connected agents at https://vibecodinglist.com/me/developer?tab=mcp and choose Disconnect next to every entry named "Claude Code (plugin:vibecodinglist:vcl)"; there can be more than one. Signing out inside Claude Code removes the sign-in from your computer but does not end the connection.

## Try

- `/vibecodinglist:launch` Prepare a VCL listing for this app and help me choose one useful feedback question.
- `/vibecodinglist:improve` Turn the feedback on my project into a prioritized plan with links to the original comments.
- Find VCL projects built for habit tracking.

For a listing you need the web address of your app and a link to a cover image that opens without signing in. The plugin tells Claude to show you the exact listing or change and to ask before it submits or edits anything. VCL cannot see your conversation, so read what Claude shows you before you agree.

New listings wait for VCL moderation before they appear publicly, which can take a few weeks. Before other members can leave public feedback on your own app, you also have to take one step for it outside the plugin: review another member's project on VCL (your review has to pass VCL's quality check), add the VCL badge to your site and verify it (it has to stay there), or buy a Launch Pack. Changes to a listing that is already live show on it straight away, without another review.

## What is sent where

The plugin adds one remote server, https://vibecodinglist.com/mcp/claude, and five skills. The skills are plain instructions: no scripts, hooks or local programs, so the plugin itself runs nothing and reads no files on your computer. Claude may read your project to draft a listing or a plan, as in any Claude Code session. VCL receives what Claude puts into a tool request, for example your search words and the listing or change you approve. No tool asks for your code, your files or your conversation. VCL downloads the cover image from the link in the listing and stores a copy that anyone can open. The answers go to Claude and its model provider. Sign-in happens in your browser, so the plugin never sees your password; Claude Code keeps the sign-in on your computer. To check a template's availability or license, or a Vibe Jam's rules and prizes, Claude may use its own web tools to open the page of the template catalogue or of the jam's organizer. The plugin asks Claude only to read these pages, not to send anything there. Details: https://vibecodinglist.com/privacy#connected-assistants

## Limits

The plugin cannot delete a listing, spend money, claim or pay out rewards, buy promotion, or read private feedback on another builder's project. It cannot change a listing's URL or its AI tools: edit those on VCL. It reads feedback and mission findings from the last 90 days at most.

## Help

https://vibecodinglist.com/claude or hello@vibecodinglist.com, also for security problems. Never send passwords or access tokens.

MIT License. Claude and Claude Code are products of Anthropic. VibeCodingList is not affiliated with or endorsed by Anthropic.
