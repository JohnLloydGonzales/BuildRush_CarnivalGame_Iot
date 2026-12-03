# Close-gap block detection test

Photos 1 and 2 were used for training. Photos 3 and 4 were held out. Counts are in Sand, Rock, Brick order. The comparison used the scoring worker at 0.65 confidence and JPEGs resized to approximate the player upload. A photo that misses one Brick loses 70 Classic points.

| Photo | Split | Expected Sand/Rock/Brick | Expected Classic | Previous model | Updated model |
|---|---|---|---:|---|---|
| fff7e004 | train | 3/6/4 | 640 | 0/2/0 | 3/6/4 |
| 1f700563 | train | 3/6/4 | 640 | 0/3/1 | 3/6/4 |
| fb4d2813 | test | 3/6/4 | 640 | 1/1/0 | 3/6/3 |
| 08bd67d5 | test | 3/4/2 | 400 | 2/0/0 | 3/4/2 |
| earlier 240-point photo | regression | 0/2/2 | 240 | 0/2/2 | 0/2/2 |
| 02 | earlier test | 1/2/1 | 190 | 1/2/1 | 1/2/1 |
| 09 | earlier test | 2/0/2 | 180 | 2/0/2 | 2/0/2 |
| 10 | earlier test | 2/0/2 | 180 | 2/0/2 | 2/0/2 |
| 11 | earlier test | 1/2/1 | 190 | 1/1/1 | 1/2/1 |
| 12 | earlier test | 1/2/1 | 190 | 1/2/1 | 1/2/1 |
| 25 | earlier test | 0/0/0 | 0 | Retake | Retake |

