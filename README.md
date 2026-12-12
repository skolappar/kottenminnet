# Kotten och minnesraden – minne och ordning

Kotten och minnesraden – minne och ordning is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://kottenminnet.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/kottenminnet

> Kotten lägger ut en rad med saker från skogen. De visas en i taget och försvinner – sedan gäller det att trycka på dem i samma ordning. Tre nivåer med tre, fyra och fem saker, inläst röst och inga ord att läsa under spelet.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Kotten lägger ut en rad med saker från skogen. De visas en i taget och försvinner – sedan gäller det att trycka på dem i samma ordning. Tre nivåer med tre, fyra och fem saker, inläst röst och inga ord att läsa under spelet.

![Kotten och minnesraden – minne och ordning](public/kort.png)

**Spela:** https://kottenminnet.skolappar.org · **På Skolappar:** [skolappar.org/app/kottenminnet](https://www.skolappar.org/app/kottenminnet) · öppen källkod (MIT)

## Om appen

Kotten och minnesraden tränar ordningsaspekten av antal i matematik för förskoleklass och åk 1–3 (MA.1-3.1.1): att hålla en följd av saker i minnet och återge den i samma ordning.

Kotten lägger ut en rad med saker från skogen – ekollon, lingon, blåbär, svamp, löv, kotte, blomma och sten, alla ritade i koden med olika form och färg. Sakerna visas en i taget med ett litet klick och försvinner sedan. Under raden ligger en låda med samma saker i blandad ordning, och barnet trycker på dem i tur och ordning: brickan flyttar in i nästa tomma ruta, och ett tryck på en fylld ruta skickar tillbaka den. När raden är full jämförs den med den som visades.

Nivå 1 har tre saker, nivå 2 fyra och nivå 3 fem – med två lockbeten i lådan som inte hör till raden, och kortare visningstid för varje nivå. 15 rundor, 5 per nivå, och en stjärna bara när raden blir rätt på första försöket.

Ett fel kostar ingenting. Kotten säger ”Nästan. Titta igen.”, raden visas en gång till och barnet får ett nytt försök på samma runda. Efter två fel pulserar rätt bricka, och i den allra första rundan pulserar den om barnet tvekar – så regeln kommer som rörelse och ljud i stället för text.

Rösten är inläst i förväg (nst via Shipholms rösttjänst) och det finns ingen webbläsartalsyntes i koden. Spelbilden har inga ord alls: raden, lådan och de pulserande ringarna bär hela instruktionen, så appen fungerar även för den som inte läser och med ljudet avstängt. Inga konton, ingen reklam, inga länkar ut och inga uppgifter om barn.

## Läroplanen

Kotten och minnesraden följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 1–3 – Taluppfattning och tals användning:** Naturliga tal och deras egenskaper samt hur talen delas upp och används för att ange antal och ordning. (MA.1-3.1.1)

## Om Skolappar

Kotten och minnesraden är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Kotten och minnesraden körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## Verify

`node verify.cjs` – runs the app's own checks.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
