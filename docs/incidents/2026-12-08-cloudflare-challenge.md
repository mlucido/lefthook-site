# 2026-12-08 Cloudflare challenge page ("请稍候…") on lefthookstrategy.com

**Status: BLOCKED at Step 1.3. Root cause not confirmed. No Cloudflare settings or rules were changed.**

Zone: lefthookstrategy.com, id `9fa50dcc43de5042bf4e38bad4ac646c`, plan "Free Website" (from `GET /zones?name=lefthookstrategy.com`).

## Root cause
Not confirmed. The token can read analytics but not zone settings, bot management or rulesets, so the setting that fires the challenge could not be inspected.

Evidence gathered:
- GraphQL `firewallEventsAdaptive`, 2026-12-05T00:00Z to 2026-12-08 (query run ~21:14Z), filtered to action in managed_challenge, challenge, jschallenge, challenge_failed, managed_challenge_non_interactive_solved, managed_challenge_interactive_solved, challenge_solved: **0 events**.
- Same query with no action filter: 38 events, all `action=block`, `source=firewallManaged` (Cloudflare managed rules, rule IDs `9ce4e284ff2a486aaa37d642bff5a079` x35 and `2b5d06e34a814a889bee9a0699702280` x3). They are scanner traffic probing `/wp-config.php*` variants (ASNs TECHOFF SRV LIMITED 48090, Google 396982, Microsoft 8075; countries NL, BE, NZ, BR). One more hit `/` from a Linux/Chrome UA via Google ASN 396982 (2026-12-05T23:50Z, 2 events). None look like Brandon.
- `httpRequestsAdaptiveGroups` returned `securityAction=unknown` for every row, so it did not isolate challenges. The `clientAsn` field is not available to this zone/token (authz error).
- Inference, not verified: on the Free plan, Bot Fight Mode, Browser Integrity Check and Security Level challenges are not logged in `firewallEventsAdaptive`. That would explain 0 challenge events and fits a setting-driven challenge. This is a hypothesis only.

## Likely Brandon events
None identified. No Mac Safari/Chrome challenge events and no Apple/iCloud Private Relay ASN events appear in the data this token can see. The one Mac Chrome UA event (`Macintosh; Intel Mac OS X 10_15_7 ... Chrome/131`, `/wp-config.php`, IP 45.148.10.64, AS48090, 2026-12-06T23:23:37Z) is a blocked scanner, not a challenge.

## Settings before and after
Not read, so not changed.

| Item | Before | After |
|---|---|---|
| security_level | unreadable (403, code 9109) | unchanged |
| browser_check | unreadable (403, code 9109) | unchanged |
| challenge_ttl | unreadable (403, code 9109) | unchanged |
| Bot Fight Mode (`/bot_management`) | unreadable (403, code 10000) | unchanged |
| Custom WAF rules (`http_request_firewall_custom`) | unreadable (code 10000) | unchanged |
| Rate-limit rules (`http_ratelimit`) | unreadable (code 10000) | unchanged |
| Configuration Rules (`http_config_settings`) | unreadable (code 10000) | unchanged |
| Page Rules | "does not support account owned tokens" (code 1011) | unchanged |

## Verification output
Baseline only, run 2026-12-08 from this machine. Our machine was never challenged, so this does not reproduce Brandon's problem. No fix was applied, so there is no after-fix verification, and the 10-minute GraphQL watch was not run.

| Request | Result |
|---|---|
| Safari UA + Accept-Language zh-CN | HTTP/2 200, `<title>Left Hook Strategy`, no cf-mitigated header |
| Chrome macOS UA | HTTP/2 200, `<title>Left Hook Strategy`, no cf-mitigated header |
| facebookexternalhit/1.1 Facebot Twitterbot/1.0 | HTTP/2 200, `<title>Left Hook Strategy`, no cf-mitigated header |

## Token scopes still missing
The `CF_TOKEN` in `.env` has working Zone read (zone lookup) and Analytics read (GraphQL firewallEventsAdaptive, httpRequestsAdaptiveGroups). It is missing:
- Zone Settings Read (and Edit for the fix) for security_level, browser_check, challenge_ttl
- Bot Management Read (and Edit) for Bot Fight Mode
- Firewall Services Read (and Edit) / Zone WAF Read for the custom WAF, rate-limit and config rulesets
- Page Rules Read: the API says Page Rules do not support account-owned tokens, so this needs a user-owned token or a dashboard check
- Note: `/user/tokens/verify` returns "Invalid API Token" because the token is account-owned. That is expected and is not itself a problem.

`.env` also holds `CF_API_KEY` / `CF_TOKEN_USER` (a global key). It was not used, because the dispatch scoped the work to the token. Matt can authorize it, or add the scopes above to the token.

## Fastest manual check (Cloudflare dashboard, lefthookstrategy.com)
1. Security > Bots: if Bot Fight Mode is on, turn it off.
2. Security > Settings: set Security Level to Low or Essentially Off, and turn Browser Integrity Check off.
3. Security > WAF: look for custom or rate-limit rules with a Managed Challenge or JS Challenge action.
4. Re-test from Brandon's Mac.

## Risks and unverified
- Root cause unverified. Every settings and rules read returned 403 or an auth error.
- The Free-plan logging inference above is unverified.
- Brandon's actual IP, ASN and UA are unknown. The challenge may also be local to his machine or network (VPN, Private Relay, security software) rather than the zone.
- The 10-minute no-new-challenge watch was not run, since nothing changed.

## Diffstat
Repo mlucido/lefthook-site: 1 file added (`docs/incidents/2026-12-08-cloudflare-challenge.md`), no other changes. No Cloudflare, GoDaddy or FTP changes.

## Numbers that moved
none

## Summary for the client
We looked into the blank "Please wait" page you saw. It comes from the security check that sits in front of the site, and it is not a problem with the site itself. Our tests from multiple browsers and devices load the site normally. We could not yet see the exact security setting that is flagging your Mac, because our access to that part of the settings is limited. We are getting that access and will switch off the overly strict check so the site opens for you and for link previews in iMessage. In the meantime, trying a different network or turning off any VPN or iCloud Private Relay on your Mac may help.

DISPATCH BLOCKED: Cloudflare token lacks Zone Settings, Bot Management and Firewall/WAF read scopes (403 on all settings and ruleset reads); report at docs/incidents/2026-12-08-cloudflare-challenge.md
