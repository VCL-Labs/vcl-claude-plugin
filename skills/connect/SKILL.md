---
name: connect
description: "How a user signs in to VibeCodingList (VCL) from Claude Code, adds a permission or disconnects. Load this skill before you answer whenever a VibeCodingList tool returns AUTH_REQUIRED. You cannot sign in for the user: tell them what to type in Claude Code to open its MCP server list, to choose plugin:vibecodinglist:vcl there, to choose Authenticate (Re-authenticate if they are already signed in) and to tick the permission the task needs. Name it by its text on VCL's approval page: Read my project listings and moderation status, Submit and edit my project listings, or Read feedback and mission findings for projects I own."
---

The public tools (`search_projects`, `get_project`, `search_template_sources`, `search_vibe_jams`, `get_research_report`) need no sign-in. The account tools need the user to sign in to VCL from Claude Code. You cannot sign in for them, and an AUTH_REQUIRED answer does not open a sign-in page.

Call `get_account_connection` first. If it answers AUTH_REQUIRED, the user is not signed in. If it returns a username and scopes, the user is signed in and the tool that failed needs a permission that is not in that list.

Tell the user what to type in Claude Code to open its MCP server list, to choose the VibeCodingList server (`plugin:vibecodinglist:vcl`) there and to choose Authenticate, or Re-authenticate if they are already signed in. A browser opens VCL's approval page, where they sign in to VCL, tick the permissions the task needs and approve. Where that list offers neither, as in some editor panels, they open Claude Code outside the editor, in this project's folder, and do the same there.

On a first sign-in only "Connect to public VCL data and verify my account" is ticked. Name the other boxes the task needs:

- `list_my_projects` needs `projects:read`: "Read my project listings and moderation status"
- `submit_project` and `update_project` need `projects:write`: "Submit and edit my project listings"
- `get_project_insights` needs `project_insights:read`: "Read feedback and mission findings for projects I own"

To add a permission later, the user chooses Re-authenticate in the same place; the boxes approved before start ticked. If they stop before approving, they are signed out on this machine and sign in again. When they say they have approved, call `get_account_connection` again and state which account is connected before any write.

Never ask the user to paste a password or other sign-in details into the chat, and never use any that they paste. FEATURE_DISABLED means the capability is not available for that account; signing in again does not change it.

To end access, the user opens their dashboard on VCL, chooses Developer in the Account section of the menu, and under Connected agents chooses Disconnect next to every entry named "Claude Code (plugin:vibecodinglist:vcl)"; there can be more than one. Signing out inside Claude Code removes the sign-in from their machine but may not end the connection.
