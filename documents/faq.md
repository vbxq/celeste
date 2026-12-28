# Celeste FAQ

Short answers. The binding texts are the [Terms of Service](./terms_of_service.md), the [Privacy Policy](./privacy_policy.md) and the [Community Guidelines](./community_guidelines.md).

---

### What exactly is Celeste?

A chat service that runs on its own reimplementation of Discord's backend, written from scratch. It speaks the same API, so the clients, bots and libraries made for Discord work here once they are pointed at Celeste. Everything else is separate: our servers, our rules, our way of paying for it. It is not affiliated with Discord.

If you came to talk with friends or run a community, that's all you need to know.

---

### Why are you building this?

Mostly because it's a hard and interesting problem. Rebuilding a backend this large from the outside, closely enough that the client can't tell, is most of the appeal.

Then there is the age verification Discord is rolling out. For a lot of people that's a dealbreaker, and for us too.

There is also where Discord went with Orbs, quests, Nitro, badges and avatar decorations. It turned into an RPG where everything is monetized. Here, those things are free. It costs us almost nothing to keep them that way.

And there is moderation: accounts disabled without explanation, bans with no real recourse. On Celeste we step in when something is illegal, puts people in danger or attacks the service, we tell you why, and the rest is left to server owners and their teams.

---

### Is Celeste open source / self-hostable?

No, and you can't self-host it today. Patreon supporters get read-only access to a large part of the code, but there is no public build to download or run.

We put an enormous amount of time into this and we aren't ready to hand all of it over. The main instance also has to survive first, and a fully public backend would be easy to clone and fragment. Some pieces may open up over time, such as libraries and tools. The core service won't, for now.

If you want to know how something works, ask in #general on our main server. If we can answer without exposing something sensitive, we usually will.

---

### Are my messages private? Can you read them?

They aren't end-to-end encrypted, same as Discord. Our servers can read them, and the people who run Celeste have the technical means to open a conversation, private ones included. Calls aren't end-to-end encrypted either, and they aren't recorded. If you need a guarantee that nobody can read a message, us included, use Signal.

We don't go reading private conversations. We look when something is reported to us (the report brings the message and some of those around it), when child abuse material is involved, when the security of the service needs it, or when the law requires it. Programs also compare messages and links to catch spam, in private conversations too.

If someone annoys you or posts things you don't like, block them.

---

### How many people are on the team?

Two, for now.

- haydar, engineering
- mizuki, trust & safety

We'll grow the team when there is a real reason to.

---

### How is Celeste funded?

By the people who choose to support it, mainly through Patreon. The money goes to servers, file storage, bandwidth, and the time spent building and maintaining the service.

Support tiers can add extras: higher upload limits, read-only access to parts of the code, early features. The Patreon page has the full list. Chat, voice, communities and cosmetics are never behind a paywall.

We don't want Celeste to become an ad platform, or user data to become the product. If Patreon stops being enough one day, we'll say so openly before changing anything.

---

### What happens if the project shuts down one day?

We want Celeste to last. If it had to end, we would warn everyone well in advance, publicly and through every channel we have, and give you ways to get your data back: messages, servers, files, contacts and whatever else can reasonably be exported. An emergency or a legal order could make that impossible, and the [Terms](./terms_of_service.md#service-changes-availability-and-shutdown) say so.

---

### What is not allowed on Celeste, and what is left to servers?

We step in when something is illegal, puts people in danger or attacks the platform.

Some things are never tolerated and can get you removed at once: child abuse material, doxxing, credible threats, incitement to violence, organized fraud, content covered by international sanctions, and anything that clearly falls under criminal law. We follow our legal obligations where they apply.

We also act on what makes the service worse for everyone without always being criminal, such as spam, mass automated abuse, ban evasion and attacks on the infrastructure.

Personal disputes, unpleasant opinions, offensive content, bad jokes and communities whose culture you don't like are handled by each server. Talk to its moderators, block the person, or leave.

**What about NSFW?**

NSFW communities are allowed if they are clearly labeled, age-restricted and follow French and European law. They can't get Verified Server status, become Partners or appear in public Discovery.

The full rules are in the [Community Guidelines](./community_guidelines.md).

---

### How do I report problematic content or behavior?

In the app: right-click (or long-press) the message, profile or server and choose Report. It sends the context with it, so use this whenever you can.

Write to `legal@celeste.gg` for legal requests, requests from authorities, child abuse material with context from outside Celeste, credible threats, doxxing, anything about someone's immediate safety, or if you have no account. We give these priority and usually read them within 24 hours. If someone is in danger right now, call the emergency services first.

Messages to staff, posts on the official server and mentions on social media aren't reports. They can be missed.

---

### Where is my data stored?

Our databases and main servers are at OVH, in France. That's where your messages, servers and profile live.

Files are stored at Backblaze, in Amsterdam, and delivered through Cloudflare, which keeps copies close to the people who open them, anywhere in the world.

We also have two servers at IONOS in the United States. One runs our staff panel and the status page. The other carries calls, makes link previews and converts media. More servers for voice may be added in other regions, to stay close to users. Calls aren't recorded.

The full list of companies is in the [Privacy Policy](./privacy_policy.md#with-service-providers).

---

### How do I exercise my GDPR rights?

To delete your account: User Settings, Account, Delete Account. You have 14 days to change your mind by signing in again.

To get a copy of your data: User Settings, Data & Privacy, then request your data. You need a verified email. You get a message with a link when the copy is ready, usually the same day. The copy has your messages, servers and account in open formats, and links to your files.

For anything else (corrections, objections, a deletion the button doesn't cover, a complaint, a question about what we have to keep), write to `privacy@celeste.gg` from the email address of your account. We answer within a month, as the GDPR requires. Complex requests can take up to two more, and we tell you if yours does.

---

### Is there an inactivity policy? Will my account be automatically deleted?

No. If you don't log in for two years, your account will still be there. If that ever changes, we'll warn you first.

---

### If I get banned, can I appeal?

Yes. Sign in with your password: the page tells you why the account is closed and lets you ask for a second look. You can also write to `appeals@celeste.gg` with the details. A person reads it. It's free, and you have at least six months.

Platform bans are for clearly illegal content, serious abuse or attacks on the service. They aren't for opinions, jokes or arguments. If the ban is confirmed, we only look at it again if you bring something new. You can still go to court.

Bans inside a server are decided by its owners and moderators. Talk to them.

---

### Is there a mobile client?

Yes, for Android and iPhone. Both are the official Discord app, patched to connect to Celeste.

- Android: https://github.com/vbxq/celeste-patcher/releases/latest/download/CelesteManager.apk
- iPhone: install it with AltStore, SideStore or Sideloadly, from https://github.com/vbxq/celeste-ipa/releases/latest/download/source.json

Notifications while the app is closed only work on Android for now. If you'd rather install nothing on an iPhone, open Celeste in Safari and add it to your home screen.

---

### Is there a desktop app?

Yes, for Windows, macOS and Linux, 64-bit: https://celeste.gg/download

It updates itself. Windows and macOS warn you the first time you open it, because it isn't signed with a paid certificate.
