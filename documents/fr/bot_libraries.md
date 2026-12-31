# Connecter un bot à Celeste

Celeste parle la même langue que Discord. Un bot écrit avec une bibliothèque pour Discord marche ici dès qu'on lui donne nos adresses. Cette page donne les lignes à écrire, bibliothèque par bibliothèque. Chacune a été essayée contre celeste.gg le 31 décembre 2026, dans la version indiquée.

## Les trois adresses

| | À la place de | Écrivez |
|---|---|---|
| API | `https://discord.com/api` | `https://celeste.gg/api` |
| Gateway | `wss://gateway.discord.gg` | `wss://alpha-gateway.celeste.gg` |
| Images | `https://cdn.discordapp.com` | `https://cdn.celeste.gg` |

Créez l'application et son jeton dans le [portail des développeurs](/developers/applications). Le jeton s'écrit comme d'habitude, et le reste du bot ne change pas. La version de l'API est `v10` ou `v9`.

L'adresse de la gateway est stable : vous pouvez l'écrire dans votre code. La plupart des bibliothèques la demandent à l'API et n'en ont pas besoin. Les noms comme `gateway-fr-1.celeste.gg`, que vous verrez passer, désignent une seule machine : ne les gardez pas.

## JavaScript

### discord.js 14

Essayé avec la version 14.29.0.

```js
const client = new Client({
  intents: [GatewayIntentBits.Guilds],
  rest: { api: "https://celeste.gg/api", cdn: "https://cdn.celeste.gg" },
});
```

Un script qui pose les commandes avec `new REST()` prend les mêmes réglages : `new REST({ api: "https://celeste.gg/api" })`.

### discord.js 13

Essayé avec la version 13.17.1. Le réglage s'appelle `http`.

```js
const client = new Client({
  intents: ["GUILDS"],
  http: { api: "https://celeste.gg/api", cdn: "https://cdn.celeste.gg" },
});
```

### oceanic.js

Essayé avec la version 1.17.0. L'adresse des images n'a pas de réglage, mais elle se change avant de créer le client, avec `require`.

```js
const Oceanic = require("oceanic.js");

Oceanic.Routes.CDN_URL = "https://cdn.celeste.gg";
const client = new Oceanic.Client({
  auth: `Bot ${token}`,
  rest: { baseURL: "https://celeste.gg/api/v10" },
});
```

### eris

Essayé avec la version 0.18.0. `domain` est un nom seul, sans `https`.

```js
const Eris = require("eris");

require("eris/lib/rest/Endpoints").CDN_URL = "https://cdn.celeste.gg";
const bot = new Eris(`Bot ${token}`, { rest: { domain: "celeste.gg" } });
```

## Python

Ces lignes se mettent avant de créer le bot.

### discord.py

Essayé avec la version 2.7.1. C'est la seule des six qui connaît la gateway par cœur.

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

Essayé avec la version 3.2.0.

```python
import nextcord
from nextcord.http import Route

Route.BASE = "https://celeste.gg/api/v10"
nextcord.Asset.BASE = "https://cdn.celeste.gg"
```

### disnake

Essayé avec la version 2.12.2.

```python
import disnake
from disnake.http import Route

Route.BASE = "https://celeste.gg/api/v10"
disnake.Asset.BASE = "https://cdn.celeste.gg"
disnake.Asset.BASE_MEDIA = "https://media.celeste.gg"
```

### Pycord

Essayé avec la version 2.8.1. `{API_VERSION}` reste écrit tel quel : Pycord le remplit.

```python
import discord
from discord.http import Route

Route.API_BASE_URL = "https://celeste.gg/api/v{API_VERSION}"
discord.Asset.BASE = "https://cdn.celeste.gg"
```

### hikari

Essayé avec la version 2.7.0.

```python
import hikari

hikari.urls.CDN_URL = "https://cdn.celeste.gg"
hikari.urls.MEDIA_PROXY_URL = "https://media.celeste.gg"
bot = hikari.GatewayBot(token, rest_url="https://celeste.gg/api/v10")
```

### interactions.py

Essayé avec la version 6.0.0.

```python
import interactions
from interactions.api.http.route import Route

Route.BASE = "https://celeste.gg/api/v10"
interactions.Asset.BASE = "https://cdn.celeste.gg"
```

Les images des émojis et des autocollants gardent l'adresse de Discord : elle est écrite dans leurs fonctions, sans réglage.

## Java et Kotlin

### JDA

Essayé avec la version 6.8.0. JDA connaît la gateway par cœur, d'où la petite classe.

```java
class Celeste extends ConcurrentSessionController {
    @Override public String getGateway() { return "wss://alpha-gateway.celeste.gg/"; }
}

JDABuilder.createDefault(token)
    .setRestConfig(new RestConfig().setBaseUrl("https://celeste.gg/api/v10/"))
    .setSessionController(new Celeste())
    .build();
```

L'adresse des images n'a pas de réglage. Changez-la au moment de vous en servir :

```java
static String cdn(String url) { return url.replace("https://cdn.discordapp.com", "https://cdn.celeste.gg"); }

String shown = cdn(user.getEffectiveAvatarUrl());
new ImageProxy(shown).download();
```

### Kord

Essayé avec la version 0.18.1. Un seul endroit suffit pour les trois adresses.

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

Kord télécharge ainsi les images au bon endroit. Pour en montrer l'adresse, remplacez son début : `url.replace("https://cdn.discordapp.com", "https://cdn.celeste.gg")`.

## Go

### discordgo

Essayé avec la version 0.29.0, des deux façons. La plus courte ne touche pas au code, seulement à la construction :

```sh
D=github.com/bwmarrin/discordgo
go build -ldflags "-X $D.EndpointDiscord=https://celeste.gg/ -X $D.EndpointCDN=https://cdn.celeste.gg/"
```

Ou dans le code. Changer `discordgo.EndpointAPI` ne suffit pas : les autres adresses en sont déjà tirées quand votre programme commence.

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
// de même pour EndpointCDNIcons, EndpointCDNBanners
discordgo.EndpointCDNAvatars = "https://cdn.celeste.gg/avatars/"
```

## .NET

### Discord.Net

Essayé avec la version 3.20.0.

```csharp
using Discord.Net.Rest;

var client = new DiscordSocketClient(new DiscordSocketConfig {
    RestClientProvider = _ => DefaultRestClientProvider.Instance("https://celeste.gg/api/v10/"),
});
```

L'adresse des images n'a pas de réglage. Changez-la au moment de vous en servir :

```csharp
string Cdn(string url) => url.Replace("https://cdn.discordapp.com", "https://cdn.celeste.gg");
```

### DSharpPlus 5

Essayé avec la version 5.0.0-nightly-02625.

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

Les images se corrigent comme avec Discord.Net.

### DSharpPlus 4

Essayé avec les versions 4.5.1 et 4.5.3. Elle n'a aucun réglage pour son adresse. Ces lignes lui changent son client HTTP de l'extérieur, avant `ConnectAsync`. Elles s'appuient sur des noms internes de la bibliothèque : essayez-les de nouveau à chaque mise à jour, ou passez à la version 5.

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

Essayé avec la version 0.12.5, des deux façons. Par ses réglages :

```rust
let http = HttpBuilder::new(token).proxy("https://celeste.gg").ratelimiter_disabled(true).build();
let mut client = ClientBuilder::new_with_http(http, intents).event_handler(Handler).await?;
```

`ratelimiter_disabled(true)` est obligatoire : sans lui, serenity ignore `proxy` et parle à Discord. Le prix est qu'elle n'attend plus d'elle-même quand elle va trop vite : une réponse 429 vous revient comme une erreur. L'adresse des images ne change pas non plus : `url.replace("https://cdn.discordapp.com", "https://cdn.celeste.gg")`.

Pour un bot qui parle beaucoup, prenez une copie de serenity avec ses deux adresses changées. L'attente et les images marchent alors, sans rien changer au bot :

```sh
git clone -b v0.12.5 https://github.com/serenity-rs/serenity
sed -i 's#https://discord.com/api#https://celeste.gg/api#; s#https://cdn.discordapp.com#https://cdn.celeste.gg#' serenity/src/internal/macros.rs
```

```toml
[patch.crates-io]
serenity = { path = "serenity" }
```

### twilight

Essayé avec la version 0.17.1. `proxy` prend un nom seul. `false` veut dire `https`. L'attente des limites reste active.

```rust
let http = twilight_http::Client::builder().token(token.clone()).proxy("celeste.gg".to_owned(), false).build();
let config = ConfigBuilder::new(token, intents).proxy_url("wss://alpha-gateway.celeste.gg".to_owned()).build();
let mut shard = Shard::with_config(ShardId::ONE, config);
```

twilight ne fabrique pas l'adresse des images : écrivez `https://cdn.celeste.gg/avatars/{id}/{avatar}.png` vous-même.

## Un webhook donné par son lien

Un lien de webhook d'ici commence par `https://celeste.gg/api/webhooks/`. discord.js, discord.py, nextcord, disnake, Pycord, interactions.py, JDA, Discord.Net et DSharpPlus refusent un lien qui n'est pas à Discord. Donnez-leur l'identifiant et le jeton, qui sont les deux derniers morceaux du lien : `https://celeste.gg/api/webhooks/{id}/{token}`.

## Une autre bibliothèque

Cherchez `discord.com/api` dans son code. C'est souvent un réglage du client, ou une valeur qu'on peut changer avant de le créer. Cherchez ensuite `gateway.discord.gg` : s'il n'y est pas, la bibliothèque demande la gateway à l'API et il n'y a rien à écrire. S'il n'y a aucun réglage, changez l'adresse dans une copie de la bibliothèque.
