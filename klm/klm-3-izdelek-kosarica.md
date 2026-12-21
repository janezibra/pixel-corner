# KLM ocena – Scenarij 3: Od domače strani do izdelka v košarici (TS-03)

**Avtor:** Anže Sluga (@sudo-sanzo)
**Scenarij:** [testni-scenariji/scenarij-3-izdelek-kosarica.md](../testni-scenariji/scenarij-3-izdelek-kosarica.md)

Začetno stanje: odprta je `index.html`, roka je na miški. Ves scenarij se izvede z miško, zato H ni potreben.

Uporabljeni časi: K = 0,28 s, P = 1,1 s, B = 0,1 s (klik BB = 0,2 s), H = 0,4 s, M = 1,35 s, R = izmerjeno.
R: nalaganje lokalne strani (`izdelek.html`, `kosarica.html`) ≈ 0,3 s (izmerjeno v brskalniku, DevTools → Network → Load). Razpiranje »Specifikacije« je takojšnje (R ≈ 0 s).

## Tabela

| Korak | Opis | Operatorji | Čas |
|-------|------|------------|-----|
| 1 | Klik na kartico Super Nintendo (SNES) | M + P + BB + R | 1,35 + 1,1 + 0,2 + 0,3 = **2,95 s** |
| 2 | Branje cene in zaloge | M | **1,35 s** |
| 3 | Klik na »Specifikacije« | M + P + BB + R | 1,35 + 1,1 + 0,2 + 0 = **2,65 s** |
| 4 | Klik na »Dodaj v košarico« | M + P + BB + R | 1,35 + 1,1 + 0,2 + 0,3 = **2,95 s** |
| 5 | Pregled vrstice in zneska v košarici | M | **1,35 s** |

## Skupni predvideni čas

2,95 + 1,35 + 2,65 + 2,95 + 1,35 = **11,25 s**

## Komentar

Največ časa vzamejo **miselne priprave (M)**: 5 × 1,35 = 6,75 s oz. 60 % časa. Uporabnik mora na domači strani ugotoviti, kam klikniti (klikljiva sta samo slika in naslov prve kartice, gumb »V košarico« pa vodi naravnost v košarico), na strani izdelka pa poiskati ceno in zalogo med več podatki.

**Predlog izboljšave:** cela kartica izdelka na domači strani (in v trgovini) naj bo povezava na stran izdelka, po kliku na »Dodaj v košarico« pa naj se pokaže kratko obvestilo »Izdelek dodan v košarico« in posodobi števec v glavi, namesto da stran preskoči v košarico. Tako uporabnik ostane pri nakupovanju in odpade en R in en M pri preverjanju košarice.
