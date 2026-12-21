# KLM ocena – Scenarij 2: Pošiljanje kontaktnega obrazca (TS-02)

**Avtor:** Nejc Čeh (@janezibra)
**Scenarij:** [testni-scenariji/scenarij-2-kontakt.md](../testni-scenariji/scenarij-2-kontakt.md)

Začetno stanje: odprta je `index.html`, roka je na miški.

Uporabljeni časi: K = 0,28 s, P = 1,1 s, B = 0,1 s (klik BB = 0,2 s), H = 0,4 s, M = 1,35 s, R = izmerjeno.
R: nalaganje lokalne strani `kontakt.html` ≈ 0,3 s (izmerjeno v brskalniku, DevTools → Network → Load). Opozorilo brskalnika pri praznem polju se pokaže takoj (R ≈ 0 s).
Pri vpisu besedila štejemo en K za vsak znak (vključno s presledki, brez velikih začetnic s Shift).

## Tabela

| Korak | Opis | Operatorji | Čas |
|-------|------|------------|-----|
| 1 | Klik na »Kontakt« v meniju | M + P + BB + R | 1,35 + 1,1 + 0,2 + 0,3 = **2,95 s** |
| 2 | Klik na »Pošlji« pri praznem obrazcu | M + P + BB + R | 1,35 + 1,1 + 0,2 + 0 = **2,65 s** |
| 3 | Klik v »Ime in priimek«, roka na tipkovnico, vpis `Janez Novak` (11 znakov) | P + BB + H + M + 11K | 1,1 + 0,2 + 0,4 + 1,35 + 3,08 = **6,13 s** |
| 4 | Tab, vpis `janez@primer.si` (15 znakov) | K + M + 15K | 0,28 + 1,35 + 4,20 = **5,83 s** |
| 5 | Tab, vpis `Vprasanje` (9 znakov) | K + M + 9K | 0,28 + 1,35 + 2,52 = **4,15 s** |
| 6 | Tab, vpis `Ali imate SNES?` (15 znakov) | K + M + 15K | 0,28 + 1,35 + 4,20 = **5,83 s** |
| 7 | Roka na miško, klik na soglasje | H + M + P + BB | 0,4 + 1,35 + 1,1 + 0,2 = **3,05 s** |
| 8 | Klik na »Pošlji« | M + P + BB + R | 1,35 + 1,1 + 0,2 + 0,3 = **2,95 s** |
| 9 | Branje potrditve | M | **1,35 s** |

## Skupni predvideni čas

2,95 + 2,65 + 6,13 + 5,83 + 4,15 + 5,83 + 3,05 + 2,95 + 1,35 = **34,89 s** (≈ 35 s)

## Komentar

Največ časa vzame **tipkanje (K)**: 53 pritiskov tipk = 14,84 s, kar je skoraj polovica celotnega časa. Sledijo miselne priprave pred vsakim poljem in dva preklopa roke med miško in tipkovnico (H).

**Predlog izboljšave:** poljem dodamo atribute `name` in `autocomplete` (`autocomplete="name"`, `autocomplete="email"`), da jih brskalnik izpolni sam, polje »Zadeva« pa zamenjamo s spustnim seznamom (npr. Naročilo / Izdelek / Drugo). Tako odpade večina tipkanja v korakih 3–5 (prihranek okoli 9 s). Dodatno bi se dalo soglasje obkljukati s tipko Tab + preslednica, kar odpravi oba H.
