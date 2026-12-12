# Teknikvalet – för- och nackdelar med teknik, åk 4–6

Teknikvalet – för- och nackdelar med teknik, åk 4–6 is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://teknikvalet.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/teknikvalet

> Väg för- och nackdelar med tekniska lösningar: flergångsflaska eller engångs, tvättlina eller torktumlare, solceller, vindkraft, vattenkraft, elbil, tåg och flyg. 15 frågor i tre nivåer med förinspelad röst. Teknik åk 4–6.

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

Väg för- och nackdelar med tekniska lösningar: flergångsflaska eller engångs, tvättlina eller torktumlare, solceller, vindkraft, vattenkraft, elbil, tåg och flyg. 15 frågor i tre nivåer med förinspelad röst. Teknik åk 4–6.

![Teknikvalet – för- och nackdelar med teknik, åk 4–6](public/kort.png)

**Spela:** https://teknikvalet.skolappar.org · **På Skolappar:** [skolappar.org/app/teknikvalet](https://www.skolappar.org/app/teknikvalet) · öppen källkod (MIT)

## Om appen

Teknikvalet är en frågespelapp för teknik åk 4–6 om vad ett teknikval får för följder för människa och miljö.

Nivå 1, Bättre val: två lösningar som gör samma nytta, och eleven väljer den som belastar miljön minst – flergångsflaska i stället för engångsflaskor, tvättlina i stället för torktumlare, LED i stället för glödlampa, cykel i stället för bil, tygpåse i stället för plastpåse.

Nivå 2, Nackdelen: lösningen är bra för miljön, men vad är baksidan? Solceller ger ingen el på natten, vindkraft låter och tar plats i landskapet, en damm stoppar fiskarnas vandring, elbilens batteri kräver metaller som bryts ur marken, och pappersåtervinning kostar energi.

Nivå 3, Väg för och nackdel: ett vägval där svaret måste rymma båda sidorna – LED-byte i skolan, elbil i Norrland, vindkraft nära en by, damm i älven och tåg i stället för flyg på korta resor.

Varje fråga har tre svarskort. Rätt svar ger en stjärna och en förklaring som både skrivs och läses upp. Fel svar kostar inget: första felet ger en ledtråd, andra felet visar rätt kort och förklarar varför. Tre nivåer med fem uppgifter var, ungefär fem minuter för en hel runda, ingen timer och inga liv.

Rösten är förinspelad (omni) och varje mening finns också som text, så appen fungerar med ljudet avstängt.

Lgr22, teknik åk 4–6: "Konsekvenser av teknikval: olika tekniska lösningars för- och nackdelar för människa och miljö." (TK.4-6.1.3)

## Läroplanen

Teknikvalet följer Lgr22 och tränar det här centrala innehållet:

- **Teknik, åk 4–6 – Teknik, människa, samhälle och miljö:** Konsekvenser av teknikval: olika tekniska lösningars för- och nackdelar för människa och miljö. (TK.4-6.1.3)

## Om Skolappar

Teknikvalet är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Teknikvalet körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

Det finns också en `Dockerfile` för att köra appen i en container.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## Verify

`node verify.cjs` – runs the app's own checks.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
