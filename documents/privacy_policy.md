# Privacy Policy

Last updated: July 23, 2026

## Who we are, and our approach

Celeste is an independent backend project, funded directly by community donations and Patreon subscriptions. There's no corporate or advertising business behind it, and no interest on our part in tracking you or building a profile on you.

We don't sell, rent, or trade personal data, and we don't use your messages, images, or media attachments to train AI models. This policy describes what our backend processes, stores, routes and why.

## Information we collect

### What you provide directly

Running a real-time messaging service means processing the data you create. When you register, we collect your email address, username, and global display name. Your password is never stored in plaintext, it's converted to a secure hash before it's saved, and we never see the original.

Using the service also creates data we store so it can work. That includes the content you send: text messages, images, videos, voice notes, attachments, custom emojis, and stickers, across servers, group chats, and direct messages. It includes what makes the platform function for you: the servers you belong to, your channels, roles, and permissions, and your presence or status. And it includes the social graph you set up: your friends list, pending requests, block list, and profile customization (avatars, banners, bios, decorations, effects).

### What we collect automatically

To keep the service stable, our backend logs a few technical details. When you connect, we record your IP address and use it for network continuity, routing, and rate limiting. For security and auditing, these IP logs stay linked to your account for as long as the account exists.

We also measure how our servers handle requests, how many milliseconds it takes to build a large server's member list, process a payload, and so on. This operational telemetry is anonymized and aggregated, used only to optimize Celeste's code and reduce latency. None of it is used to track or profile you as an individual.

## Our infrastructure partners

We don't operate our own data centers. To route traffic and host files, we rely on a few trusted providers, each processing data under its own privacy policy:

- **Cloudflare** handles our network edge, DNS routing and SSL/TLS. It processes your IP address and connection metadata to protect the service from malicious traffic.
- **Backblaze (B2)** is our object storage provider. When you upload an image, file, or attachment, it's hosted on their network.
- **Scaleway** handles transactional email (account verification, password reset, and similar system messages). It processes your email address for that purpose. Scaleway is a French provider, and this processing takes place within the EU.
- **OVHcloud** and **Hetzner** provide the physical, bare-metal servers our backend runs on. These are located in France and Germany, so your data stays within the European Union.

Voice is a separate case. Because it needs low latency and servers kept close to users, voice may be carried by regional providers that vary by location, but no voice data is stored. Audio is transmitted in real time and kept nowhere; it's gone the moment the call ends.

## How we use your information

We process the collected data strictly for operational needs:

- **To deliver the core service**, routing your messages to their destinations and synchronizing your history across your devices.
- **To maintain security**, analyzing technical logs to prevent infrastructure abuse.
- **To handle reports**, when you submit an in-app report, our backend isolates the flagged message along with the 200 surrounding messages, so the enforcement decision can be reviewed with proper context.
- **To improve and scale**, analyzing error logs and performance metrics to optimize our code and manage capacity.

## Data sharing

Because Celeste is a communication platform, your profile, message content, and presence are inherently shared with the users and servers you interact with. Beyond those user-directed actions, we don't share your information with outside parties, except where legally required: if we receive a valid, legally binding order from a competent authority under French or EU law, we comply with our statutory obligations as a hosting provider.

Message content and media you upload can be accessed by us only for moderation, and only through the in-app reporting system or under the legal conditions described above.

## Data retention and your rights

Your data stays in our production systems only as long as your account is active, or until you delete it. When you delete a message or attachment, it's removed from our live production databases immediately; it may persist in system backups for up to 90 days before automated maintenance cycles permanently overwrite it.

If you close your account from the application settings, your profile identity, email address, and account metadata are permanently deleted or anonymized within 30 calendar days.

Because our core infrastructure is in France and Germany, Celeste operates under the European Union's General Data Protection Regulation (GDPR), and we extend these rights to all users, everywhere. You have the right to request a full export of the personal data tied to your identity, to correct inaccurate profile data, and to request permanent erasure of your account. You can manage these directly from your account dashboard, or by writing to privacy@celeste.gg.

## Changes to this policy

If this policy changes in a way that affects you, we'll say so openly, through the app and the channels we normally use, rather than editing it quietly and hoping nobody notices.

## Contact

For privacy questions, data configuration, formal GDPR requests, contact **privacy@celeste.gg**.   
For legal matters, contact **legal@celeste.gg**.