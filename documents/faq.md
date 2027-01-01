# Celeste FAQ

Short answers. The binding texts are the [Terms of Service](./terms_of_service.md), the [Privacy Policy](./privacy_policy.md) and the [Community Guidelines](./community_guidelines.md).

---

### What exactly is Celeste?

It's a chat app running on our own reimplementation of Discord's backend, written from scratch. It speaks the same API, so clients, bots and libraries made for Discord work here once you point them at Celeste. The servers, the rules and the bugs are all ours.

We're not affiliated with Discord.

---

### Why are you building this?

Honestly? We wanted to see if we could.

Rebuilding a backend this big from the outside, closely enough that the client doesn't notice, is a ridiculous amount of work and a lot of fun. That's pretty much the whole story.

---

### Why would I use Celeste?

You might not need to! If all your friends are on Discord and you're happy there, stay. It's a great app.

But you might like it here if:

- you're curious how something like this works, and want to poke at it
- you want a small place where the people who build it actually answer
- you like your profile fancy: cosmetics are free
- you make bots and want somewhere new to run them

And it doesn't have to be one or the other. You can use both.

---

### Is Celeste open source / self-hostable?

Not today. We're two people, and we'd rather get it right before opening it up. Some libraries and tools may come first.

Want to know how something works? Ask us in #public-chat, or take a look at our [engineering blog](https://celeste.gg/blog), where we explain how Celeste is built.

---

### Are my messages private? Can you read them?

Messages aren't end-to-end encrypted, and the people who run Celeste have the technical means to open them. Calls aren't end-to-end encrypted either, unlike on Discord, where they are. They're never recorded.

We don't go reading private conversations. We look when something is reported to us (the report brings the message and some of those around it), when child abuse material is involved, when the security of the service needs it, or when the law requires it.

If you need a guarantee that nobody can read you, us included, use Signal. We mean it.

---

### How many people are on the team?

Two, for now.

- haydar, engineering
- mizuki, trust & safety

We'll grow the team when there is a real reason to.

---

### How is Celeste funded?

It isn't, for now. Celeste is in alpha: nothing is sold, there are no ads and no subscription. What it costs is servers, file storage, bandwidth, and the time spent building and maintaining it.

We don't want Celeste to become an ad platform, or user data to become the product. Chat, voice, communities and cosmetics are never behind a paywall. If we need money one day, we'll say so openly before changing anything.

---

### What happens if the project shuts down one day?

We want Celeste to last. If it had to end, we would warn everyone well in advance, publicly and through every channel we have, and give you ways to get your data back: messages, servers, files, contacts and whatever else can reasonably be exported. An emergency or a legal order could make that impossible, and the [Terms](./terms_of_service.md#outages-and-shutdown) say so.

---

### What is not allowed on Celeste, and what is left to servers?

We step in when something is illegal, puts people in danger or attacks the platform.

Some things are never tolerated and can get you removed at once: child abuse material, doxxing, credible threats, hateful conduct, incitement to violence, organized fraud, content covered by international sanctions, and anything that clearly falls under criminal law. We follow our legal obligations where they apply.

We also act on what makes the service worse for everyone without always being criminal, such as spam, mass automated abuse, ban evasion and attacks on the infrastructure.

Personal disputes, unpleasant opinions, bad jokes and communities whose culture you don't like are handled by each server. Talk to its moderators, block the person, or leave.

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

Some data also passes through servers in the United States, for calls, link previews and media conversion. More servers for voice may be added in other regions, to stay close to users. Calls aren't recorded.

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
