---
name: world-id-sign-in
description: Sign an agent-controlled browser in before claiming a World ID benefit, or handle the World ID sign-in page at auth.world.org.
---

# World ID sign-in

For partner sign-in, use `create_browser_login` to authenticate the browser that
will claim the benefit, including a cloud browser. Create the session when needed, not at plugin
installation; reuse a session already established in that profile.
Choose the browser before creating the one-minute URL.

1. Call `create_browser_login`. If authorization is required, use the host's
   connection flow in `world-id-account`. This tool needs `world-id:sign-in` in
   addition to `world-id:read`; reconnect older read-only grants with both scopes.
   Surface authorization failures explicitly. If the host cannot request both
   scopes, explain the blocker and use the fallback below when available.
2. Read the `url` field from the tool result and immediately open it once in that
   browser using Devin's browser navigation. The URL expires after one minute.
   Keep the one-time URL out of chat, logs, and files.
3. Confirm the landing page says **Signed in to World IdP**; creating the URL alone
   does not sign in the browser. Then continue the partner's World ID sign-in and
   claim in the same profile. If already on a partner sign-in page, return to the
   partner and retry sign-in. IdP sign-in alone does not confirm redemption.

Partner consent and the partner's own account sign-in may still be required.
If a partner still requests authentication after confirmed browser sign-in, or
returns an error, report that specific blocker rather than claiming the user is
unverified or repeatedly creating login URLs. Some flows require fresh authentication.

For `login_required`, request a fresh URL and retry once. For `account_mismatch`,
preserve the existing account and request a fresh URL for a separate profile if available.
For `temporarily_unavailable`, retry once after a short backoff. Report unresolved
errors; do not repeatedly create sessions to bypass required fresh authentication.

If the tool is unavailable or sign-in still requires the user, use the World ID
page's **Approval link**, if present. Keep that page open until sign-in is complete.

Attempt to open that link in the user's default system browser and use computer use to complete authentication if the user is signed-in, closing the tab on success.
If you cannot control the user's browser, or the user is not signed-in, respond to the user with the link and instructions to finish sign-in themselves.
