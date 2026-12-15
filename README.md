# Mapy 2 – dlaždice ortofot pro jongold83.github.io/JonGaussianSplatts

Pokračování repozitáře [maps](https://github.com/JonGold83/maps) (limit GitHub Pages je 1 GB na web). Struktura je stejná:
`<lokalita-datum>/ortho|dsm/{z}/{x}/{y}.webp` (XYZ, Web Mercator) a `elev/{z}/{x}/{y}.png` (Terrarium: výška = R·256 + G + B/256 − 32768 m).

| Složka | Lokalita | Zdroj |
|---|---|---|
| `horomerice-2026-11-22` | Deponie Horoměřice, 22. 11. 2026 | WebODM projekt 8 (M3E RTK fix, 418 fotek), GSD 1,0 cm; výšky 370,2–394,4 m |
| `horomerice-2026-07-29` | Deponie Horoměřice, 29. 7. 2026 | WebODM projekt 8 (M3E bez RTK, 415 fotek), GSD 1,0 cm; výšky 367,0–392,3 m |
| `klecany-2026-12-12` | Stavba Klecany (domy), 12. 12. 2026 | WebODM projekt 4 (Stavba 13, M3E RTK fix, 153 fotek), GSD 1,0 cm; výšky 316,3–338,3 m |
| `skola-2026-12-12` | Stavba školy, 12. 12. 2026 | WebODM projekt 5 (SKOLA 12, M3E RTK fix, 146 fotek), GSD 1,0 cm; výšky 318,1–341,0 m |
| `suchdol-hrbitov-2026-11-07` | Kaple Suchdol – jen hřbitov, 7. 11. 2026 | WebODM projekt 9 (Hřbitov 20 m, M3E RTK, 260 fotek), GSD 1,0 cm; výšky 307,8–326,0 m |
| `suchdol-hrbitov35-2026-11-07` | Kaple Suchdol – jen hřbitov, 7. 11. 2026 (35 m) | WebODM projekt 9 (Hřbitov 35 m, M3E RTK, 127 fotek); výšky 307,6–329,7 m |
| `suchdol-hrbitov-2025-04-22` | Kaple Suchdol – jen hřbitov, 22. 4. 2025 | WebODM projekt 9 (Hřbitov 20 m, Air 2S, 127 fotek), bez RTK, posun [-0,69, -0,48] m |
| `suchdol-2026-11-07` | Hřbitov a kaple Suchdol, 7. 11. 2026 | WebODM projekt 9 (hřbitov a kostel, M3E RTK, 220 fotek), GSD 1,0 cm; výšky 301,4–330,5 m |
| `suchdol-2025-04-22` | Hřbitov a kaple Suchdol, 22. 4. 2025 | WebODM projekt 9 (kostel a hřbitov, Air 2S, 136 fotek), bez RTK, posun [-0,08, 0,36] m |
| `domy-2026-09-03` | Domy nad Vltavským údolím, 3. 9. 2026 | WebODM projekt 3 (M3E PPK, 216 fotek), GSD 1,3 cm; výšky 302,9–332,7 m, bez posunu |
| `bydli-2026-10-17` | Stavba Bydlí, 17. 10. 2026 | WebODM projekt 7 (M3E RTK fix, 174 fotek), GSD 1,0 cm; výšky 300,9–347,2 m |
| `bydli-2026-08-29` | Stavba Bydlí, 29. 8. 2026 | WebODM projekt 7 (M3E bez RTK, 221 fotek), GSD 1,0 cm; výšky 318,8–351,8 m |
| `bydli-2025-08-10` | Stavba Bydlí, 10. 8. 2025 | WebODM projekt 7 (Mini 4 Pro, 88 fotek), GSD 3,5 cm, ortofoto jen do z21, DSM do z20; výšky 181,6–209,4 m (bez RTK) |
| `bydli-2025-07-05` | Stavba Bydlí, 5. 7. 2025 | WebODM projekt 7 (201 fotek, bez RTK), GSD 1,2 cm; výšky 258,9–283,7 m (bez RTK) |
| `klecany-2026-10-17` | Stavba Klecany (domy), 17. 10. 2026 | WebODM projekt 4 (Stavba 12, M3E RTK fix, 166 fotek), GSD 1,0 cm; má i dlaždice z23 (1,2 cm/px); výšky 309,5–338,8 m |
| `klecany-2026-08-29` | Stavba Klecany (domy), 29. 8. 2026 | WebODM projekt 4 (Stavba 11, M3E bez RTK, 226 fotek), GSD 1,0 cm; výšky 312,1–341,2 m |
| `klecany-2025-07-05` | Stavba Klecany (domy), 5. 7. 2025 | WebODM projekt 4 (Stavba 06, Air 2S, 211 fotek), GSD 1,1 cm; výšky 249,2–274,1 m (bez RTK) |
| `klecany-2025-06-14` | Stavba Klecany (domy), 14. 6. 2025 | WebODM projekt 4 (Stavba 05, Air 2S, 220 fotek); výšky 195,4–218,6 m (bez RTK) |
| `klecany-2025-06-07` | Stavba Klecany (domy), 7. 6. 2025 | WebODM projekt 4 (Stavba 04, Air 2S, 148 fotek), GSD 1,6 cm; výšky 261,8–289,9 m (bez RTK) |
| `klecany-2025-05-31` | Stavba Klecany (domy), 31. 5. 2025 | WebODM projekt 4 (Stavba 03, Air 2S, 133 fotek), GSD 1,5 cm; výšky 201,0–223,7 m (bez RTK) |
| `klecany-2025-05-04` | Stavba Klecany (domy), 4. 5. 2025 | WebODM projekt 4 (Stavba 02, Air 2S, 260 fotek), GSD 0,98 cm; ortofoto do z23; výšky 283,5–300,7 m (bez RTK) |
| `klecany-2025-04-20` | Stavba Klecany (domy), 20. 4. 2025 | WebODM projekt 6 (přepočet s 16 vlícovacími body a kalibrací objektivu z letu 14. 6. 2025, Air 2S, 100 fotek), GSD 1,2 cm; výšky 316,2–333,5 m (elipsoidické, kontrolní body ±5 cm poloha, ±8 cm výška) |

14. 12. 2026: verze bez RTK (klecany 2025-05-04 … 2026-08-29, bydli-2025-08-10) nahrazeny narovnanými dlaždicemi (afinní převzorkování na let s RTK, ±5–20 cm); posun (shift) v maps.js už nemají.
