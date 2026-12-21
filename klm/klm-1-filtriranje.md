# KLM ocena – Scenarij 1: Filtriranje izdelkov (TS-01)

**Avtor:** Domen Arnuš (@domenarnus07-droid)
**Scenarij:** [testni-scenariji/scenarij-1-filtriranje.md](../testni-scenariji/scenarij-1-filtriranje.md)

Začetno stanje: odprta je `index.html`, roka je na miški. Ves scenarij se izvede samo z miško, zato operator H ni potreben.

Uporabljeni časi: K = 0,28 s, P = 1,1 s, B = 0,1 s (klik BB = 0,2 s), H = 0,4 s, M = 1,35 s, R = izmerjeno.
R: nalaganje lokalne strani `trgovina.html` ≈ 0,3 s (izmerjeno v brskalniku, DevTools → Network → Load). Filtri delujejo s CSS, zato je odziv po kliku na polje takojšen (R ≈ 0 s).

## Tabela

| Korak | Opis | Operatorji | Čas |
|-------|------|------------|-----|
| 1 | Klik na »Trgovina« v meniju | M + P + BB + R | 1,35 + 1,1 + 0,2 + 0,3 = **2,95 s** |
| 2 | Klik na »Konzole« | M + P + BB + R | 1,35 + 1,1 + 0,2 + 0 = **2,65 s** |
| 3 | Klik na »Nintendo« | M + P + BB + R | 1,35 + 1,1 + 0,2 + 0 = **2,65 s** |
| 4 | Klik na »Rabljeno« in pregled rezultata | M + P + BB + R + M | 1,35 + 1,1 + 0,2 + 0 + 1,35 = **4,00 s** |
| 5 | Klik na »Počisti filtre« | M + P + BB + R | 1,35 + 1,1 + 0,2 + 0 = **2,65 s** |

## Skupni predvideni čas

2,95 + 2,65 + 2,65 + 4,00 + 2,65 = **14,90 s**

(Operatorji skupaj: 6 × M, 5 × P, 5 × BB, R = 0,3 s.)

## Komentar

Največ časa vzame **miselna priprava (M)**, skupaj 8,1 s oz. več kot polovico: uporabnik mora pred vsakim klikom v dolgem seznamu potrditvenih polj poiskati pravo skupino in pravo polje, na koncu pa še prešteti, kateri izdelki so ostali, ker stran ne izpiše, koliko zadetkov je.

**Predlog izboljšave:** nad seznamom izdelkov naj se izpiše število zadetkov (npr. »Prikazana 2 od 18 izdelkov«) in izbrani filtri kot oznake. S tem odpade zadnji M (preverjanje rezultata, −1,35 s), uporabnik pa takoj vidi, ali je filtriranje uspelo.
