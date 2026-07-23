# Bug Reports

If you're reading this, you probably found something, or you're looking for something to find. Either way, welcome!

Celeste is young, and compatibility is hard. We're reproducing the behavior of a large existing platform closely enough that clients, bots, and apps built for Discord run here unchanged, which guarantees bugs: edge cases, broken assumptions, weird payloads, gateway quirks, and small differences that matter more than they look. Finding them helps.

---

### First: is it a security issue?

This page is for product, compatibility, API, gateway, and client bugs. It is **not** the security channel. If your report involves private data, authentication, permissions, sessions, account access, or anything with cross-user impact that shouldn't be public before it's fixed, don't file it here.

Use the Vulnerability Disclosure Policy instead:

- https://celeste.gg/security.txt
- security@celeste.gg

When in doubt, treat it as security first. In a project like this the line between a compatibility bug and a security bug is thin, a mishandled permission check, or a gateway event reaching the wrong user, looks like an ordinary bug right up until it isn't. We'd much rather receive an ordinary bug privately than watch a real vulnerability get posted in public.

---

### What counts as a bug

A bug is unintended behavior that degrades the experience or breaks compatibility with what Celeste is expected to do: an endpoint returning an unexpected payload; a gateway event that's missing, duplicated, malformed, or mistimed; a bot that works on Discord but fails on Celeste; an embed rendering wrong; a setting that won't save; mentions, unread counts, or read-states misbehaving; the client crashing on data it didn't expect.

A bug doesn't have to be dramatic to matter. If it makes Celeste feel wrong or less compatible, it's worth reporting.

---

### What doesn't count

A feature that isn't built yet isn't a bug. If something is marked planned or missing on the [roadmap](https://github.com/vbxq/celeste/issues/33), it's simply not done.

Tiny differences with no visible impact usually aren't worth tracking: a harmless JSON key-ordering difference, a default that changes nothing, a one-pixel offset no one will ever notice.

And a report we can't reproduce, we can't fix. "It doesn't work" on its own gives us nothing to act on, not because we don't care, but because reproduction is the whole game.

---

### Where and how to report

Bugs go on the public repository, in **Issues**: https://github.com/vbxq/celeste/issues. Public tracking means duplicates are visible and there's a clear history of what was reported, confirmed, and fixed.

Before opening one, search existing issues, open and closed. If your problem is already there, add your details as a comment instead of opening a duplicate. An issue template is provided; please follow it, so we don't have to come back asking for what it already collects.

A good report doesn't need to be long, it needs to be clear: what you expected, what actually happened, exact steps to reproduce, the client you used, and whether it happens every time or only sometimes. Screenshots, logs, or payloads help, and so does telling us whether Discord behaves the same way. For API or gateway bugs, the more technical the better: endpoint, method, status code, request and response payloads, the gateway event name, the bot library involved.

---

### What you can test

Reports count when they reproduce on a client we officially support:

- the official Discord web or desktop client pointed at Celeste
- the official Android patcher
- iOS and the dedicated desktop patcher, when available

Community client modifications aren't a supported target, reproduce on a clean supported client first.

Test accounts are welcome, and for anything involving messages, servers, mentions, permissions, friendships, or blocking, they're often the only way to reproduce a bug properly. Name them clearly (`testuser_yourname_01`) so they're easy to spot.

Probing behavior is the point; abusing the service to see where it breaks is not. Don't spam endpoints, flood the gateway, or mass-create objects. If a route looks like it's missing a rate limit, tell us, you don't need to hammer it for an hour to make the case.

---

### What doesn't belong here

Some things go through other channels:

- **Security issues** → the VDP, security@celeste.gg
- **Moderation, bans, or appeals** → the in-app report system or legal@celeste.gg, per the ToS
- **Billing and Patreon** → the Patreon channels
- **Feature requests** → the roadmap

We also can't act on bugs that originate outside Celeste itself: third-party bots, client mods like Vencord, BetterDiscord, or OpenAsar, or unstable networks, VPNs, and proxies.

Everything else, bring it. A solid report gets confirmed, labeled, and tracked in the open, your name stays on the issue you filed, because reproduction is the whole game, and you're the one who found it.

---

### Badges

Let's be honest: some people are here for the badge, and there's no shame in saying so. It exists for exactly that reason, so that helping the platform can be recognized, a way to point at someone publicly and say, this person made Celeste better.

What it isn't is a number to farm. A stream of thin reports filed to run up a count is easy to spot, and it works against you, not for you, volume was never the point. A single report can be worth more than fifty: the one nobody else caught, or the one so cleanly written and reproduced that the fix took 1 hour instead of a day. Impact and quality get noticed; quantity on its own doesn't.

And to be clear, the badge is ours to grant, not something you're owed It's a judgment made in good faith about people who genuinely helped.

Two of them, mapping to the two tracks:

- **Green Bug Hunter**: for confirmed product, compatibility, and API/gateway bugs reported through this page.
- **Golden Bug Hunter**: for valid security findings disclosed responsibly through the [VDP](https://celeste.gg/security.txt). The rarer, higher one: that work is harder, and it matters more.

Neither can be bought, only earned.