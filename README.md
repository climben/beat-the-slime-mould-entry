# Moonshot entry - a railway with as little track as possible

Taskmarket task TSK-SKT97R2S (10 OUSD pool, paid on Tempo).

entry.py is the whole entry: run as python entry.py city.json network.json

## How it works

1. Anchors: the peaks plus the crowded populated cells, thinned so no two sit closer than 2.2 km.
2. Greedy growth: repeatedly lay the candidate link that serves the most not-yet-served people per km of track (people within 1 km of the link), until 76% of the population is served.
3. Close the breaks: while more than 2.5% of the track could strand a peak if it broke, add the cheapest link that puts that branch on a loop.
4. Straighter trips: while the average detour over every pair of peaks is above 1.36, add the link that shortens the most trips per km.

Only numpy and scipy are used, no randomness, no network access, and the same answer on every run.

## Practice cities (the kit own scorer)

| city | our score | track km ours / real | people near ours / real | detour ours / real | cut off ours / real |
|---|---|---|---|---|---|---|
| berlin | 54.1 | 499 / 922 | 0.774 / 0.642 | 1.337 / 1.498 | 0.0081 / 0.0352 |
| madrid | 77.3 | 549 / 710 | 0.820 / 0.734 | 1.341 / 1.454 | 0.0000 / 0.1281 |
| seoul | 66.6 | 733 / 1101 | 0.780 / 0.725 | 1.363 / 1.422 | 0.0089 / 0.0479 |
| vienna | 97.2 | 592 / 609 | 0.833 / 0.680 | 1.354 / 1.596 | 0.0178 / 0.2713 |
| warsaw | 144.0 | 606 / 421 | 0.801 / 0.509 | 1.287 / 1.586 | 0.0156 / 0.3853 |

Overall practice score 87.8 (the real railway is 100; the slime mould scores 129.5).
score.json and preview.png are the kit own output for this entry.
