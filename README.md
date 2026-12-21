# Pixel Corner

Pixel Corner je predstavitvena spletna stran trgovine z novimi in rabljenimi video igrami, konzolami in dodatki, s poudarkom na retro opremi (SNES, Sega Mega Drive, Game Boy ...). Projekt je nastal kot skupinska naloga pri predmetu Komuniciranje in delo v skupinah. Stran je narejena samo s HTML in CSS, brez JavaScripta, strežnika in baze.

## Namestitev in zagon

Potrebuješ samo spletni brskalnik (priporočeno Chrome, Edge ali Firefox, novejši od leta 2023, ker filtri v trgovini uporabljajo CSS `:has()`).

1. Prenesi repozitorij:
   ```bash
   git clone https://github.com/janezibra/pixel-corner.git
   cd pixel-corner
   ```
   ali na GitHubu klikni **Code → Download ZIP** in arhiv razširi.
2. Odpri datoteko `index.html` v brskalniku (dvoklik na datoteko).

Po želji lahko stran zaženeš prek lokalnega strežnika (potrebuješ Python 3):

```bash
python -m http.server 8000
```

nato v brskalniku odpri <http://localhost:8000>. Namesto tega lahko uporabiš tudi razširitev **Live Server** v VS Code.

Zemljevid na strani Kontakt se naloži z OpenStreetMap, zato zanj potrebuješ internetno povezavo. Vse ostalo deluje brez nje.

## Struktura

| Datoteka | Vsebina |
|----------|---------|
| `index.html` | domača stran (pasica, kategorije, izpostavljeni izdelki) |
| `trgovina.html` | seznam 18 izdelkov s filtri |
| `izdelek.html` | podrobnosti izdelka (Super Nintendo) |
| `kosarica.html` | košarica s povzetkom naročila |
| `kontakt.html` | kontaktni obrazec, podatki in zemljevid |
| `o-nas.html` | stran O nas |
| `css/` | `style.css` (skupni slog) in slogi posameznih strani |
| `FUNKCIONALNOSTI.md` | seznam načrtovanih funkcionalnosti (F01–F14) |
| `dokumentacija/`, `pregled.pdf` | dokumentacija iz prejšnjih nalog |

## Glavne funkcionalnosti

- Enak navigacijski meni na vseh straneh (Domov, Trgovina, O nas, Kontakt, Košarica).
- Domača stran s pasico, kategorijami in izpostavljenimi izdelki.
- Trgovina z 18 izdelki in filtri po kategoriji, platformi in stanju (novo / rabljeno), z gumbom »Počisti filtre«.
- Stran izdelka z galerijo, ceno, zalogo, oznako stanja rabljenega izdelka, razpirajočimi sekcijami (Opis, Specifikacije, Dostava) in podobnimi izdelki.
- Košarica z vmesno vsoto, dostavo in skupnim zneskom.
- Kontaktni obrazec z obveznimi polji, preverjanjem e-pošte in potrditvijo po oddaji.
- Prilagodljiv prikaz: na zaslonih, ožjih od 750 px, se meni skrije pod gumb »☰ Meni«.

## Znane pomanjkljivosti

- Košarica je statična: vedno prikaže iste 3 izdelke, števec v glavi vedno kaže 3. Gumbi »V košarico« samo odprejo stran košarice, izdelka pa ne dodajo.
- Iskalno polje v glavi ne deluje: odpre trgovino, a seznama ne filtrira.
- Podrobnosti ima samo izdelek Super Nintendo (SNES); na domači strani je klikljiva samo njegova kartica, v trgovini kartice ne vodijo na stran izdelka.
- Filtra po ceni (F07) in razvrščanja (F09) še ni; napis »Vsi izdelki« nad seznamom se pri filtriranju ne spremeni in ne pokaže števila zadetkov.
- Kontaktni obrazec sporočila ne pošlje, samo pokaže potrditev.
- Blagajna (F14) ni narejena, gumb »Na blagajno« je onemogočen.
- Slike izdelkov so nadomeščene z emoji ikonami; »Podobni izdelki« niso povezave.

## Testiranje in ocena uporabnosti

- [Testni scenariji](testni-scenariji/) – en scenarij na člana, s koraki, ki jih lahko izvede nekdo, ki projekta ne pozna.
- [KLM ocene](klm/) – ocena časa izvedbe vsakega scenarija z metodo Keystroke-Level Model.

| ID | Scenarij | KLM |
|----|----------|-----|
| TS-01 | [Filtriranje izdelkov](testni-scenariji/scenarij-1-filtriranje.md) | [klm-1-filtriranje.md](klm/klm-1-filtriranje.md) |
| TS-02 | [Kontaktni obrazec](testni-scenariji/scenarij-2-kontakt.md) | [klm-2-kontakt.md](klm/klm-2-kontakt.md) |
| TS-03 | [Od domače strani do košarice](testni-scenariji/scenarij-3-izdelek-kosarica.md) | [klm-3-izdelek-kosarica.md](klm/klm-3-izdelek-kosarica.md) |

## Člani skupine

| Član | GitHub | Vloga |
|------|--------|-------|
| Nejc Čeh | [@janezibra](https://github.com/janezibra) | **vodja skupine**, košarica, kontakt |
| Anže Sluga | [@sudo-sanzo](https://github.com/sudo-sanzo) | domača stran, O nas |
| Domen Arnuš | [@domenarnus07-droid](https://github.com/domenarnus07-droid) | trgovina, stran izdelka |

Vse spremembe v vejo `main` gredo prek pull requesta, ki ga mora odobriti vodja (glej `.github/CODEOWNERS`).
