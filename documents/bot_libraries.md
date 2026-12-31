# Connect a bot to Celeste

Celeste speaks the same language as Discord. A bot written with a library for Discord works here as soon as it's given our addresses. This page has the lines to write, library by library. Each one was tried against celeste.gg on December 31, 2026, in the version shown.

## The three addresses

| | Instead of | Write |
|---|---|---|
| API | `https://discord.com/api` | `https://celeste.gg/api` |
| Gateway | `wss://gateway.discord.gg` | `wss://alpha-gateway.celeste.gg` |
| Pictures | `https://cdn.discordapp.com` | `https://cdn.celeste.gg` |

Make the application and its token in the [developer portal](/developers/applications). The token is written as usual, and the rest of the bot doesn't change. The version of the API is `v10` or `v9`.

The address of the gateway is stable: you can write it in your code. Most libraries ask the API for it and don't need it. Names such as `gateway-fr-1.celeste.gg`, which you'll see go by, are one single machine: don't keep them.

## JavaScript

### discord.js 14

Tried with version 14.29.0.

```js
const client = new Client({
  intents: [GatewayIntentBits.Guilds],
  rest: { api: "https://celeste.gg/api", cdn: "https://cdn.celeste.gg" },
});
```

A script that registers commands with `new REST()` takes the same settings: `new REST({ api: "https://celeste.gg/api" })`.

### discord.js 13

Tried with version 13.17.1. The setting is called `http`.

```js
const client = new Client({
  intents: ["GUILDS"],
  http: { api: "https://celeste.gg/api", cdn: "https://cdn.celeste.gg" },
});
```

### oceanic.js

Tried with version 1.17.0. The address of the pictures has no setting, but it can be changed before the client is made, with `require`.

```js
const Oceanic = require("oceanic.js");

Oceanic.Routes.CDN_URL = "https://cdn.celeste.gg";
const client = new Oceanic.Client({
  auth: `Bot ${token}`,
  rest: { baseURL: "https://celeste.gg/api/v10" },
});
```

### eris

Tried with version 0.18.0. `domain` is a bare name, without `https`.

```js
const Eris = require("eris");

require("eris/lib/rest/Endpoints").CDN_URL = "https://cdn.celeste.gg";
const bot = new Eris(`Bot ${token}`, { rest: { domain: "celeste.gg" } });
```

## Python

These lines go before the bot is made.

### discord.py

Tried with version 2.7.1. It's the only one of the six that knows the gateway by heart.

```python
import discord
import yarl
from discord.gateway import DiscordWebSocket
from discord.http import Route

Route.BASE = "https://celeste.gg/api/v10"
discord.Asset.BASE = "https://cdn.celeste.gg"
DiscordWebSocket.DEFAULT_GATEWAY = yarl.URL("wss://alpha-gateway.celeste.gg/")
```

### nextcord

Tried with version 3.2.0.

```python
import nextcord
from nextcord.http import Route

Route.BASE = "https://celeste.gg/api/v10"
nextcord.Asset.BASE = "https://cdn.celeste.gg"
```

### disnake

Tried with version 2.12.2.

```python
import disnake
from disnake.http import Route

Route.BASE = "https://celeste.gg/api/v10"
disnake.Asset.BASE = "https://cdn.celeste.gg"
disnake.Asset.BASE_MEDIA = "https://media.celeste.gg"
```

### Pycord

Tried with version 2.8.1. `{API_VERSION}` stays as it is: Pycord fills it in.

```python
import discord
from discord.http import Route

Route.API_BASE_URL = "https://celeste.gg/api/v{API_VERSION}"
discord.Asset.BASE = "https://cdn.celeste.gg"
```

### hikari

Tried with version 2.7.0.

```python
import hikari

hikari.urls.CDN_URL = "https://cdn.celeste.gg"
hikari.urls.MEDIA_PROXY_URL = "https://media.celeste.gg"
bot = hikari.GatewayBot(token, rest_url="https://celeste.gg/api/v10")
```

### interactions.py

Tried with version 6.0.0.

```python
import interactions
from interactions.api.http.route import Route

Route.BASE = "https://celeste.gg/api/v10"
interactions.Asset.BASE = "https://cdn.celeste.gg"
```

The pictures of emojis and stickers keep Discord's address: it's written inside their functions, with no setting.

## Java and Kotlin

### JDA

Tried with version 6.8.0. JDA knows the gateway by heart, hence the small class.

```java
class Celeste extends ConcurrentSessionController {
    @Override public String getGateway() { return "wss://alpha-gateway.celeste.gg/"; }
}

JDABuilder.createDefault(token)
    .setRestConfig(new RestConfig().setBaseUrl("https://celeste.gg/api/v10/"))
    .setSessionController(new Celeste())
    .build();
```

The address of the pictures has no setting. Change it where you use it:

```java
static String cdn(String url) { return url.replace("https://cdn.discordapp.com", "https://cdn.celeste.gg"); }

String shown = cdn(user.getEffectiveAvatarUrl());
new ImageProxy(shown).download();
```

### Kord

Tried with version 0.18.1. One single place is enough for the three addresses.

```kotlin
val Celeste = createClientPlugin("Celeste") {
    onRequest { request, _ ->
        when (request.url.host) {
            "discord.com" -> request.url.host = "celeste.gg"
            "gateway.discord.gg" -> request.url.host = "alpha-gateway.celeste.gg"
            "cdn.discordapp.com" -> request.url.host = "cdn.celeste.gg"
        }
    }
}

val kord = Kord(token) { httpClient = HttpClient(OkHttp) { install(Celeste) } }
```

This way Kord downloads pictures from the right place. To show their address, replace its beginning: `url.replace("https://cdn.discordapp.com", "https://cdn.celeste.gg")`.

## Go

### discordgo

Tried with version 0.29.0, both ways. The shorter one doesn't touch the code, only the build:

```sh
D=github.com/bwmarrin/discordgo
go build -ldflags "-X $D.EndpointDiscord=https://celeste.gg/ -X $D.EndpointCDN=https://cdn.celeste.gg/"
```

Or in the code. Changing `discordgo.EndpointAPI` isn't enough: the other addresses are already made from it when your program begins.

```go
type celeste struct{}

func (celeste) RoundTrip(r *http.Request) (*http.Response, error) {
	if r.URL.Host == "discord.com" {
		r = r.Clone(r.Context())
		r.URL.Host, r.Host = "celeste.gg", "celeste.gg"
	}
	return http.DefaultTransport.RoundTrip(r)
}

s, err := discordgo.New("Bot " + token)
s.Client.Transport = celeste{}
discordgo.EndpointCDN = "https://cdn.celeste.gg/"
// the same for EndpointCDNIcons, EndpointCDNBanners
discordgo.EndpointCDNAvatars = "https://cdn.celeste.gg/avatars/"
```

## .NET

### Discord.Net

Tried with version 3.20.0.

```csharp
using Discord.Net.Rest;

var client = new DiscordSocketClient(new DiscordSocketConfig {
    RestClientProvider = _ => DefaultRestClientProvider.Instance("https://celeste.gg/api/v10/"),
});
```

The address of the pictures has no setting. Change it where you use it:

```csharp
string Cdn(string url) => url.Replace("https://cdn.discordapp.com", "https://cdn.celeste.gg");
```

### DSharpPlus 5

Tried with version 5.0.0-nightly-02625.

```csharp
class Celeste : DelegatingHandler {
    protected override Task<HttpResponseMessage> SendAsync(HttpRequestMessage r, CancellationToken c) {
        if (r.RequestUri!.Host == "discord.com") r.RequestUri = new UriBuilder(r.RequestUri) { Host = "celeste.gg" }.Uri;
        return base.SendAsync(r, c);
    }
}

var client = DiscordClientBuilder.CreateDefault(token, intents)
    .ConfigureServices(s => s.AddHttpClient("DSharpPlus.Rest.HttpClient").AddHttpMessageHandler(() => new Celeste()))
    .Build();
```

Pictures are corrected as with Discord.Net.

### DSharpPlus 4

Tried with versions 4.5.1 and 4.5.3. It has no setting for its address. These lines change its HTTP client from the outside, before `ConnectAsync`. They rely on internal names of the library: try them again at each update, or move to version 5.

```csharp
using System.Reflection;

class Celeste() : DelegatingHandler(new HttpClientHandler()) {
    protected override Task<HttpResponseMessage> SendAsync(HttpRequestMessage r, CancellationToken c) {
        if (r.RequestUri!.Host == "discord.com") r.RequestUri = new UriBuilder(r.RequestUri) { Host = "celeste.gg" }.Uri;
        return base.SendAsync(r, c);
    }
    public static void Use(DiscordClient client) {
        const BindingFlags F = BindingFlags.Instance | BindingFlags.NonPublic;
        object Get(object o, Type t, string name) => t.GetProperty(name, F)!.GetValue(o)!;
        var api = Get(client, typeof(BaseDiscordClient), "ApiClient");
        var rest = Get(api, api.GetType(), "_rest");
        var old = (HttpClient)Get(rest, rest.GetType(), "HttpClient");
        var http = new HttpClient(new Celeste()) { BaseAddress = new Uri("https://celeste.gg/api/v10"), Timeout = old.Timeout };
        foreach (var h in old.DefaultRequestHeaders) http.DefaultRequestHeaders.TryAddWithoutValidation(h.Key, h.Value);
        rest.GetType().GetField("<HttpClient>k__BackingField", F)!.SetValue(rest, http);
    }
}

var client = new DiscordClient(new DiscordConfiguration { Token = token });
Celeste.Use(client);
await client.ConnectAsync();
```

## Rust

### serenity

Tried with version 0.12.5, both ways. By its settings:

```rust
let http = HttpBuilder::new(token).proxy("https://celeste.gg").ratelimiter_disabled(true).build();
let mut client = ClientBuilder::new_with_http(http, intents).event_handler(Handler).await?;
```

`ratelimiter_disabled(true)` is required: without it, serenity ignores `proxy` and talks to Discord. The price is that it no longer waits by itself when it goes too fast: a 429 answer comes back to you as an error. The address of the pictures doesn't change either: `url.replace("https://cdn.discordapp.com", "https://cdn.celeste.gg")`.

For a bot that talks a lot, take a copy of serenity with its two addresses changed. Waiting and pictures then work, with nothing to change in the bot:

```sh
git clone -b v0.12.5 https://github.com/serenity-rs/serenity
sed -i 's#https://discord.com/api#https://celeste.gg/api#; s#https://cdn.discordapp.com#https://cdn.celeste.gg#' serenity/src/internal/macros.rs
```

```toml
[patch.crates-io]
serenity = { path = "serenity" }
```

### twilight

Tried with version 0.17.1. `proxy` takes a bare name. `false` means `https`. Waiting for the limits stays on.

```rust
let http = twilight_http::Client::builder().token(token.clone()).proxy("celeste.gg".to_owned(), false).build();
let config = ConfigBuilder::new(token, intents).proxy_url("wss://alpha-gateway.celeste.gg".to_owned()).build();
let mut shard = Shard::with_config(ShardId::ONE, config);
```

twilight doesn't make the address of pictures: write `https://cdn.celeste.gg/avatars/{id}/{avatar}.png` yourself.

## A webhook given by its link

A webhook link from here begins with `https://celeste.gg/api/webhooks/`. discord.js, discord.py, nextcord, disnake, Pycord, interactions.py, JDA, Discord.Net and DSharpPlus refuse a link that isn't Discord's. Give them the id and the token, which are the last two pieces of the link: `https://celeste.gg/api/webhooks/{id}/{token}`.

## Another library

Look for `discord.com/api` in its code. It's often a setting of the client, or a value that can be changed before the client is made. Then look for `gateway.discord.gg`: if it isn't there, the library asks the API for the gateway and there's nothing to write. If there's no setting at all, change the address in a copy of the library.
