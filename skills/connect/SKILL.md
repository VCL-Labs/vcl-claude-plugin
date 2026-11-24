---
name: connect
description: "How a user signs in to VibeCodingList (VCL) from Claude Code, adds a permission or disconnects. Load this skill before you answer whenever a VibeCodingList tool returns AUTH_REQUIRED. You cannot sign in for the user: they run /mcp, choose plugin:vibecodinglist:vcl, choose Authenticate (Re-authenticate if they are already signed in) and tick the permission the task needs. Name it by its text on VCL's approval page: Read my project listings and moderation status, Submit and edit my project listings, or Read feedback and mission findings for projects I own."
---

The public tools (`search_projects`, `get_project`, `search_template_sources`, `search_vibe_jams`, `get_research_report`) need no sign-in. The account tools need the user to sign in to VCL from Claude Code. You cannot sign in for them, and an AUTH_REQUIRED answer does not open a sign-in page.

Call `get_account_connection` first. If it answers AUTH_REQUIRED, the user is not signed in. If it returns a username and scopes, the user is signed in and the tool that failed needs a permission that is not in that list.

Tell the user to run `/mcp`, choose the VibeCodingList server (`plugin:vibecodinglist:vcl`) and choose Authenticate, or Re-authenticate if they are already signed in. A browser opens VCL's approval page, where they sign in to VCL, tick the permissions the task needs and approve. Where the `/mcp` screen offers neither, they can run `claude mcp login plugin:vibecodinglist:vcl` in a terminal in this project's folder.

On a first sign-in only the first box is ticked. Name the boxes the task needs:

- `list_my_projects` needs `projects:read`: "Read my project listings and moderation status"
- `submit_project` and `update_project` need `projects:write`: "Submit and edit my project listings"
- `get_project_insights` needs `project_insights:read`: "Read feedback and mission findings for projects I own"

To add a permission later, the user chooses Re-authenticate in the same place; the boxes approved before start ticked. If they stop before approving, they are signed out on this machine and sign in again. When they say they have approved, call `get_account_connection` again and state which account is connected before any write.

Never ask for a password, token or API key, and never use one pasted into the chat. FEATURE_DISABLED means the capability is not available for that account; signing in again does not change it.

To end access, the user opens Connected agents in their VCL developer settings (https://vibecodinglist.com/me/developer?tab=mcp) and chooses Disconnect next to every entry named "Claude Code (plugin:vibecodinglist:vcl)"; there can be more than one. Signing out inside Claude Code only removes the sign-in from their machine; VCL keeps the connection until they disconnect it there.
