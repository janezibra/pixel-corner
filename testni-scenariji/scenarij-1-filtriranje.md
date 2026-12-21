# Scenarij 1: Filtriranje izdelkov v trgovini

**Avtor:** Domen Arnuš (@domenarnus07-droid)
**ID testa:** TS-01
**Funkcionalnost:** F07 – Filtriranje izdelkov (stran `trgovina.html`)

## Namen

Preverjamo, ali filtri v trgovini (kategorija, platforma, stanje) pravilno skrijejo izdelke, ki ne ustrezajo izbiri, in ali gumb »Počisti filtre« spet prikaže vse izdelke.

## Predpogoji

1. Repozitorij `janezibra/pixel-corner` je prenesen na računalnik (veja `main`).
2. Uporablja se sodoben brskalnik (Chrome, Edge ali Firefox, novejši od leta 2023), ker filtri delujejo s CSS selektorjem `:has()`.
3. Datoteka `index.html` je odprta v brskalniku (dvoklik na datoteko ali prek lokalnega strežnika, glej README).
4. Okno brskalnika je široko vsaj 800 px, da sta filtri in seznam izdelkov drug ob drugem.
5. Testni podatki: v trgovini je 18 izdelkov, ki so že zapisani v `trgovina.html`. Dodatni podatki niso potrebni.

## Koraki

| Št. | Korak | Pričakovano po koraku |
|-----|-------|-----------------------|
| 1 | V meniju na vrhu strani klikni povezavo **Trgovina**. | Odpre se stran »Trgovina«. Levo je okvir »Filtri«, desno 18 kartic izdelkov. Nobeno potrditveno polje ni obkljukano. |
| 2 | V okvirju »Filtri« pod naslovom **Kategorija** klikni potrditveno polje **Konzole**. | Vidnih je 7 kartic: Super Nintendo (SNES), Sega Mega Drive, PlayStation 2, Xbox 360, Nintendo Switch, PlayStation 5, Game Boy Color. |
| 3 | Pod naslovom **Platforma** klikni potrditveno polje **Nintendo**. | Vidne so 3 kartice: Super Nintendo (SNES), Nintendo Switch, Game Boy Color. |
| 4 | Pod naslovom **Stanje** klikni potrditveno polje **Rabljeno**. | Vidni sta 2 kartici: Super Nintendo (SNES) in Game Boy Color. Pri obeh piše »Nintendo · rabljeno«. |
| 5 | Na dnu okvirja »Filtri« klikni gumb **Počisti filtre**. | Vsa potrditvena polja so prazna, spet je vidnih vseh 18 kartic. |

## Pričakovani rezultat

Po vsakem obkljukanem filtru ostanejo vidni samo izdelki, ki ustrezajo **vsem** izbranim skupinam filtrov (kategorija IN platforma IN stanje). Po koraku 4 sta vidna natanko 2 izdelka (Super Nintendo (SNES), Game Boy Color). Po kliku na »Počisti filtre« so filtri prazni in vidnih je vseh 18 izdelkov. Stran se med testom ne osveži in ne pokaže nobene napake.

## Dejanski rezultat / status

_Izpolni tester:_ ☐ Uspešno ☐ Neuspešno — opomba: ________
