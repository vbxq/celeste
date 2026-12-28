# Bug Reports

Celeste reproduces the behavior of a large existing platform closely enough that clients, bots and apps built for Discord run on it. That means bugs: edge cases, wrong payloads, gateway quirks. If you found one, thanks, here is what to do with it.

---

### First: is it a security issue?

If it involves private data, authentication, permissions, sessions, account access, or anything that affects other users and shouldn't be public before it's fixed, don't post it here. Follow the [Vulnerability Disclosure Policy](./vulnerability_disclosure_policy.md) and write to `security@celeste.gg`. The machine-readable version is at https://celeste.gg/security.txt.

If you aren't sure, treat it as security. A gateway event that reaches the wrong user looks like an ordinary bug at first, and we'd much rather get an ordinary bug in private than see a vulnerability posted in public.

---

### What counts as a bug

Anything unintended that makes Celeste worse to use or breaks compatibility: an endpoint that returns the wrong payload, a gateway event that is missing, duplicated, malformed or late, a bot that works on Discord and fails here, a broken embed, a setting that won't save, wrong mentions, unread counts or read states, a client that crashes on data it didn't expect.

It doesn't have to be dramatic. If something feels wrong, report it.

---

### What doesn't count

A feature that isn't built yet. If it's marked planned or missing on the [roadmap](https://github.com/vbxq/celeste/issues/33), it isn't done.

Tiny differences nobody can see, like the order of JSON keys, a default that changes nothing or a one-pixel offset.

A report we can't reproduce. "It doesn't work" gives us nothing to fix.

---

### Where and how to report

Open an issue on https://github.com/vbxq/celeste/issues. Search the open and closed ones first. If yours is already there, add your details in a comment.

Tell us:

- what you expected and what happened;
- the exact steps to reproduce it;
- which client you used, and its version;
- whether it happens every time;
- whether Discord does the same.

Screenshots, logs and payloads help. For an API or gateway bug, give the endpoint, method, status code, request and response, the event name and the library. Issues are public: remove tokens, cookies, private messages and personal data first.

---

### What you can test

The bug has to happen on a client we support:

- Celeste in a browser, at https://celeste.gg/app
- the Android app
- the iPhone app
- the desktop app for Windows, macOS and Linux

Community modifications of the client aren't supported. Reproduce it on a clean client first.

You can make test accounts. For messages, servers, mentions, permissions, friends or blocks you often need them. Name them clearly, like `testuser_yourname_01`.

Don't spam endpoints, flood the gateway or mass-create objects. If a route seems to have no rate limit, tell us. You don't need to hammer it for an hour to prove it.

---

### What doesn't belong here

- Security issues: `security@celeste.gg`
- Reports about people or content: Report in the app, or `legal@celeste.gg`
- Bans and appeals: Account Standing in the app, or `appeals@celeste.gg`
- Billing and Patreon: Patreon
- Feature requests: the [roadmap](https://github.com/vbxq/celeste/issues/33)

We can't fix bugs that come from third-party bots, client mods such as Vencord, BetterDiscord or OpenAsar, or unstable networks, VPNs and proxies.

---

### Badges

There are two:

- Green Bug Hunter, for confirmed product, compatibility, API or gateway bugs reported here.
- Golden Bug Hunter, for valid security findings reported under the [Vulnerability Disclosure Policy](./vulnerability_disclosure_policy.md). It is rarer, because that work is harder and matters more.

They can't be bought. We decide in good faith who gets one, and nobody is owed one. Filing lots of thin reports to run up a count works against you. One bug that nobody else caught, or one written so clearly that the fix takes an hour, is worth more than fifty of those.
