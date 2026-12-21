# Scenarij 3: Od domače strani do izdelka v košarici

**Avtor:** Anže Sluga (@sudo-sanzo)
**ID testa:** TS-03
**Funkcionalnost:** F01 – Domača stran, F04 – Podrobnosti izdelka, F05 – Košarica

## Namen

Preverjamo, ali uporabnik z domače strani odpre izpostavljeni izdelek, vidi njegove podrobnosti (cena, zaloga, specifikacije) in ga doda v košarico, kjer je pravilno izračunana skupna cena.

## Predpogoji

1. Repozitorij `janezibra/pixel-corner` je prenesen na računalnik (veja `main`).
2. Datoteka `index.html` je odprta v sodobnem brskalniku (Chrome, Edge ali Firefox), glej README.
3. Testni podatki: izdelek »Super Nintendo (SNES)«, cena 89,99 €. Košarica je v tej verziji predstavitvena in vedno vsebuje 3 izdelke (SNES, Zelda, Krmilnik USB).

## Koraki

| Št. | Korak | Pričakovano po koraku |
|-----|-------|-----------------------|
| 1 | Na domači strani pod naslovom **Izpostavljeni izdelki** klikni na sliko ali naslov prve kartice **Super Nintendo (SNES)**. | Odpre se stran »Podrobnosti izdelka«. Na vrhu je pot »Domov / Trgovina / Konzole / Super Nintendo (SNES)«. |
| 2 | Na desni strani preberi ceno in zalogo. | Cena je **89,99 €**, pod njo piše »Na zalogi (3 kosi)«, nad ceno »Platforma: Nintendo · Stanje: rabljeno«. |
| 3 | Pod gumboma klikni na vrstico **Specifikacije**. | Razpre se besedilo »Kategorija: Konzole. Platforma: Nintendo.« |
| 4 | Klikni gumb **Dodaj v košarico**. | Odpre se stran »Tvoja košarica«. |
| 5 | V tabeli in v okvirju »Povzetek naročila« preveri vrstico izdelka in zneske. | V tabeli je vrstica »🕹️ Super Nintendo (SNES)«, količina 1, cena 89,99 €. Vmesna vsota 139,97 €, dostava 3,90 €, **Skupaj 143,87 €**. |

## Pričakovani rezultat

Klik na izpostavljeni izdelek odpre stran s pravimi podatki (89,99 €, 3 kosi na zalogi, rabljeno, Nintendo), sekcija »Specifikacije« se razpre, gumb »Dodaj v košarico« odpre košarico, v kateri je Super Nintendo (SNES) z 89,99 € in skupnim zneskom 143,87 € (vmesna vsota 139,97 € + dostava 3,90 €).

## Dejanski rezultat / status

_Izpolni tester:_ ☐ Uspešno ☐ Neuspešno — opomba: ________
