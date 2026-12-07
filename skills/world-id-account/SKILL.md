---
name: world-id-account
description: Connect a World ID to Devin or check the user's account identifier and verification status.
---

# World ID account

Call `get_world_id_account` to check the current user's connection. If authorization is needed, offer to connect or proceed if the user already asked to sign in.

- In Devin cloud, direct the user to **Customize → MCPs → World ID → Connect** to authorize their own account. For an expired or read-only grant, reconnect there.
- In Devin CLI, find the installed server with `devin mcp list` and confirm its URL is `https://auth.world.org/mcp` with `devin mcp get <server-name>`. Use the listed name in `devin mcp login <server-name> --scopes world-id:read,world-id:sign-in`. Have the user complete the authorization in their browser.

If the server is missing, check the plugin installation and start a fresh session. After authorization, call `get_world_id_account` again. Report the verification status returned by the tool. If the check fails, tell the user their connection is unconfirmed.

For partner website sign-in, follow the `world-id-sign-in` skill.
