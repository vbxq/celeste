# Celeste FAQ

Short answers to the questions people actually ask. For anything legal or exhaustive, the [Terms of Service](https://celeste.gg/tos) are the source of truth.

---

### What exactly is Celeste?

Celeste is an independent, from-scratch reimplementation of Discord's backend. Because it speaks the same API, the apps, bots, and clients built for Discord work with Celeste without modification, but the service itself is entirely separate: our own servers, our own rules, our own way of paying for it.

If you're here to talk with friends or run a community, that's all you need to know. Have fun!

---

### Why are you building this?

A few reasons, roughly in the order they matter to us.

Mostly because it's a hard, interesting problem. Rebuilding a backend this large from the outside, closely enough that unmodified clients can't tell the difference is genuinely difficult, and that's most of the appeal.

Then there's the age verification Discord is rolling out. For a lot of people that's a dealbreaker; it is for us too.

There's also where Discord has drifted. Orbs/quests, nitro, badges, avatar decorations, it turned into an RPG where everything is monetized. On Celeste those things are free. It costs us almost nothing to keep them that way, and it changes how the platform feels to use.

And there's moderation: accounts disabled without explanation, bans with no real recourse, decisions that look arbitrary from the outside. Celeste stays simple and predictable, we step in when something is illegal or puts people in danger, and the rest is left to server owners and their teams.

---

### Is Celeste open source / self-hostable?

Not fully, and not self-hostable today. Patreon supporters get read-only access to a large part of the codebase, but there's no public build to download or run.

Two reasons, and the first is the honest one: this is work we've put an enormous amount of time into, and we're not ready to hand all of it over. The second is practical, the main instance has to survive first, and a fully public backend would be trivial to clone and fragment. Some pieces may open up over time (libraries, tools, isolated components); the core service won't, for now.

That's not opacity: we write openly about the architecture and the tradeoffs on the blog, and while Celeste is small you can just ask in #general of our main guild, if we can answer without exposing something sensitive, we usually will.

---

### Are my messages private? Can you read them?

Messages on Celeste aren't end-to-end encrypted, same as Discord, and most platforms like it. Content is readable at the service level, so if you need a cryptographic guarantee that nobody, us included, can ever read a message, use Signal. Celeste isn't built for that.

In practice, we don't read private conversations, we don't monitor or scan them. The exceptions are narrow: something you report to us (the report includes the message), and anything involving CSAM, which we're legally and morally bound to verify.

The rest, arguments, content you don't like, someone being annoying, we don't handle by reading your messages. Block them; that's the tool.

---

### How many people are on the team?

Two, for now, after that, we'll see.

- **haydar** - engineering
- **mizuki** - trust & safety

That's the whole team, and it's deliberate. It keeps us saying no to a lot, decisions fast, and the direction coherent, no hidden machinery, what you see is what it is.

Small doesn't mean careless. We keep Celeste simple enough to run properly, and we grow the team only when there's a real reason to.

---

### How is Celeste funded?

Celeste is funded by the people who choose to support it, mainly through Patreon. The model is deliberately simple: those who can and want to chip in help cover the infrastructure, and everyone uses the same core platform either way.

The costs are nothing exotic: servers, file storage, bandwidth, and the time spent building and maintaining the service.

Support tiers can add technical perks: higher upload limits, read-only access to parts of the codebase, early features. But the main experience stays free: chat, voice, communities, and cosmetics are never behind a paywall. The full list of tiers and benefits is in the Patreon section.

Long term, the goal is to keep the business model aligned with the people using it. We don't want Celeste to become an ad platform, and we don't want user data to become the product. If Patreon stops being enough one day, we'll say so openly rather than quietly changing the privacy policy and hoping nobody notices.

---

### What happens if the project shuts down one day?

The goal is for Celeste to last, and we're serious about that, but it's a fair question, so here's the plan if it ever had to end.

Users would be warned well in advance, publicly and through every channel we have, not overnight, not silently. We'd provide ways to recover your data: messages, servers, files, contacts, and anything else that can reasonably be exported. Nobody should lose their history just because the project stops.

It's a scenario we take seriously without obsessing over it. The best way to avoid it is still to build something people genuinely want to keep using.

---

### What is not allowed on Celeste, and what is left to servers?

The general rule is simple: Celeste steps in when something is illegal, puts people in danger, or attacks the platform itself. Everything else belongs, as much as possible, to the governance of each server.

Some things are never tolerated and can trigger immediate platform-level action: CSAM, doxxing, credible threats, incitement to physical violence, organized fraud, content covered by international sanctions, and anything that clearly falls under criminal law. There's no grey area here, we comply with our legal obligations where required.

A second category is about keeping the service alive and usable for everyone: spam and mass automated abuse, ban evasion, attacks on the infrastructure, and similar behavior that isn't necessarily criminal but degrades the platform for everyone else.

Everything else is handled at the server level: personal disputes, unpleasant opinions, offensive content, bad jokes, or communities with a culture you simply don't like. Celeste doesn't try to be the referee of every social interaction between consenting adults. If someone bothers you in a server, talk to its moderators or block the person; if an entire server isn't for you, leave it.

**What about NSFW?**

NSFW communities are allowed, as long as they're clearly labeled and comply with French and European law. It isn't what Celeste is for, and it isn't a direction we want to push, so these communities aren't eligible for Verified Server status, Partner, or public Discovery placement. But within the legal rules, they can exist like any other.

For the full details, including the nuances this summary doesn't cover, we strongly recommend reading our [Terms of Service](https://celeste.gg/tos). We made an effort to keep them readable.

---

### How do I report problematic content or behavior?

Two channels, depending on what you're reporting.

For most cases, use the in-app reporting system: inappropriate messages, abusive behavior, anything that seems to break Celeste's rules. Right-click the message or profile and choose **Report**. This is the preferred channel: it carries the relevant context with the report and lets us track and handle each one properly.

Some matters need the other channel: legal requests, CSAM reports with context from outside the platform, formal requests from authorities, credible threats, doxxing, or anything involving someone's immediate safety. For these, contact us directly at **legal@celeste.gg**. Reports sent there are reviewed with priority, usually within 24 hours.

What is *not* a reporting channel: DMs to Celeste's staff, random messages on the official server, or mentions on social media. These aren't reliable, they can be missed, and they guarantee no proper follow-up.

---

### Where is my data stored?

Celeste is hosted in Europe, across two providers: OVH in France and Hetzner in Germany. That's where your messages, servers, profiles, and everything tied to your account live. Both operate under the GDPR and keep their servers on European soil.

Files are stored and distributed through Backblaze and Cloudflare. A CDN works by caching content close to users, so cached copies of a file may briefly live on edge servers elsewhere in the world, but the authoritative copy stays in Europe.

Voice is a separate case, because its constraints are nothing like the rest of the platform: low latency, high bandwidth, servers kept close to users. Voice may run on variable providers, chosen for the best balance of quality, latency, and cost in each region, but nothing about voice is stored. Audio is transmitted in real time, kept nowhere, and gone the moment the call ends.

Your persistent account data stays in Europe.

---

### How do I exercise my GDPR rights?

It depends on what you want to do.

To delete your account, you can do it straight from the app: **User Settings → My Account → Delete Account**.

To download a copy of your data (messages, servers, files, metadata), use the export tool in the same place: **User Settings → Data & Privacy → Request My Data**. The export is generated in an open format and sent to you within a few days.

One case needs the legal channel: a formal GDPR request, or anything more specific: deletion beyond the standard flow, rectification, objection to processing, complaints, or questions about data we're legally required to retain. For these, write to **legal@celeste.gg** from the email address linked to your account. They're handled within the timeframe the GDPR requires, usually within one month.

---

### Is there an inactivity policy? Will my account be automatically deleted?

No. If you create an account and don't log in for two years, it'll still be there when you come back. Your account stays yours until you choose to delete it.

---

### If I get banned, can I appeal?

Platform-level bans happen for clearly illegal content, serious abuse, or attacks on the service; things like CSAM and other criminal activity, or large-scale spam and ban evasion. They aren't bans for opinions, jokes, or arguments. If you've been banned at the platform level, there's a specific reason behind it.

If you think there's been a genuine mistake; mistaken identity, wrong context; you can appeal at **legal@celeste.gg** with the relevant details. Appeals are reviewed case by case. If the ban is confirmed, the decision is final.

Bans inside a specific server are a different thing entirely: those are decided by that server's owners and moderators, and they're the ones to talk to.

---

### Is there a mobile client?

Yes, on both iOS and Android. They're patched builds of the official Discord mobile apps, pointed at Celeste instead of Discord, the same principle as on web and desktop. So the experience is very close to Discord mobile: it's essentially the same app, aimed somewhere else.

- **Android:** https://github.com/vbxq/celeste-patcher/releases/latest/download/CelesteManager.apk
- **iOS:** temporarily unavailable while the build is reworked, it'll be back.

---

### Is there a desktop app?

Yes, a patcher is in the works.