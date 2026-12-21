# Scenarij 2: Pošiljanje kontaktnega obrazca

**Avtor:** Nejc Čeh (@janezibra)
**ID testa:** TS-02
**Funkcionalnost:** F06 – Kontaktni obrazec (stran `kontakt.html`)

## Namen

Preverjamo, ali kontaktni obrazec ne dovoli pošiljanja, dokler niso izpolnjena vsa obvezna polja, in ali po pravilni izpolnitvi prikaže potrditev.

## Predpogoji

1. Repozitorij `janezibra/pixel-corner` je prenesen na računalnik (veja `main`).
2. Datoteka `index.html` je odprta v sodobnem brskalniku (Chrome, Edge ali Firefox), glej README.
3. Testni podatki:
   - Ime in priimek: `Janez Novak`
   - E-pošta: `janez@primer.si`
   - Zadeva: `Vprasanje`
   - Sporočilo: `Ali imate SNES?`

## Koraki

| Št. | Korak | Pričakovano po koraku |
|-----|-------|-----------------------|
| 1 | V meniju na vrhu strani klikni povezavo **Kontakt**. | Odpre se stran »Kontaktiraj nas« z obrazcem (Ime in priimek, E-pošta, Zadeva, Sporočilo, potrditveno polje za soglasje, gumb Pošlji) in desno okvirjem »Podatki« ter zemljevidom. |
| 2 | Ne da bi karkoli vpisal, klikni gumb **Pošlji**. | Obrazec se ne pošlje. Brskalnik pri polju »Ime in priimek« pokaže opozorilo, da je polje obvezno (npr. »Izpolnite to polje«). |
| 3 | Klikni v polje **Ime in priimek** in vpiši `Janez Novak`. | Besedilo je vpisano. |
| 4 | Pritisni tipko **Tab** in v polje **E-pošta** vpiši `janez@primer.si`. | Besedilo je vpisano. |
| 5 | Pritisni **Tab** in v polje **Zadeva** vpiši `Vprasanje`. | Besedilo je vpisano. |
| 6 | Pritisni **Tab** in v polje **Sporočilo** vpiši `Ali imate SNES?`. | Besedilo je vpisano. |
| 7 | Z miško obkljukaj polje **Strinjam se z obdelavo osebnih podatkov**. | Polje je obkljukano. |
| 8 | Klikni gumb **Pošlji**. | Stran se ponovno naloži, naslov v brskalniku se konča z `#potrditev`. |
| 9 | Preberi besedilo pod gumbom Pošlji. | Viden je stavek »Obrazec je izpolnjen. Stran je predstavitvena, zato se sporočilo ne pošlje.« |

## Pričakovani rezultat

Pri praznem obrazcu (korak 2) brskalnik prepreči pošiljanje in označi prvo prazno obvezno polje. Ko so vsa polja izpolnjena in soglasje obkljukano, se po kliku na »Pošlji« pod gumbom prikaže potrditveno sporočilo »Obrazec je izpolnjen. Stran je predstavitvena, zato se sporočilo ne pošlje.« Polja obrazca so po potrditvi prazna (stran se je naložila na novo).

## Dejanski rezultat / status

_Izpolni tester:_ ☐ Uspešno ☐ Neuspešno — opomba: ________
