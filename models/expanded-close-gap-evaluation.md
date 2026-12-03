# Expanded close-gap evaluation

Counts are Sand, Rock, Brick. Both models used the same worker settings and JPEG sizing comparable to a phone upload. New photos 4 and 5 were held out. The first photo is a duplicate of the earlier 350-point example and was included only once in the dataset.

| Photo | Split | Expected count | Previous count | Updated count | Expected Classic | Updated Classic |
|---|---|---|---|---|---:|---:|
| fff7e004 | train | 3/6/4 | 3/6/4 | 3/3/1 | 640 | 280 |
| 1f700563 | train | 3/6/4 | 3/6/4 | 3/2/4 | 640 | 440 |
| fb4d2813 | test | 3/6/4 | 3/6/3 | 3/1/2 | 640 | 250 |
| 08bd67d5 | test | 3/4/2 | 3/4/2 | 2/3/1 | 400 | 260 |
| earlier 240-point photo | regression | 0/2/2 | 0/2/2 | 0/1/2 | 240 | 190 |
| 02 | earlier test | 1/2/1 | 1/2/1 | 0/2/1 | 190 | 170 |
| 09 | earlier test | 2/0/2 | 2/0/2 | 2/0/2 | 180 | 180 |
| 10 | earlier test | 2/0/2 | 2/0/2 | 2/0/2 | 180 | 180 |
| 11 | earlier test | 1/2/1 | 1/2/1 | 1/1/1 | 190 | 140 |
| 12 | earlier test | 1/2/1 | 1/2/1 | 1/1/1 | 190 | 140 |
| 25 | earlier test | 0/0/0 | Retake | Retake | 0 | Retake |
| New photo 1 | new train | 2/2/3 | 2/2/3 | 2/1/2 | 350 | 230 |
| New photo 2 | new train | 3/6/4 | 4/6/4 | 4/3/3 | 640 | 440 |
| New photo 3 | new train | 3/6/4 | 4/6/4 | 3/3/4 | 640 | 490 |
| New photo 4 | new test | 3/6/4 | 4/5/4 | 4/1/4 | 640 | 410 |
| New photo 5 | new test | 3/6/4 | 3/5/4 | 4/3/3 | 640 | 440 |
| New photo 6 | new train | 3/6/4 | 3/5/4 | 5/3/3 | 640 | 460 |
