## Stockfish 10 - Crazyhouse Self Play

### UPDATE 14.01.2018: 
The event for creating the Stockfish Crazyhouse dataset is over:

Thanks to `crazyhorse`, `ObiWanBenoni`, `Pichau`, `varvarakh` and `queensgambit` for helping generating:

```
121571  games total
White-Black-Draw: 80303-38796-2472
White-Black-Draw: 66.05% 31.91% 2.03%
```

The full dataset is available here (licensed under GPLV3):
* https://drive.google.com/drive/folders/1Ao_e5yDu4k2vyCOOy1uK6_79ti80O9e9

The dataset was split in a train, validation and test set:

```119571 training samples - 1000 validation samples - 1000 test samples```

Afterwards the pre-trained human based CNN was used for learning from Stockfish. 
Before training it achieved `46.29%` validation move accuracy.
After 11 hours of training using a GTX 1080ti it scored `56.6%`.
More metrics can be found in the train log:
* https://github.com/QueensGambit/CrazyAra/tree/master/DeepCrazyhouse/src/experiments/html/sf_self_play/1_cycle_training

The weights can be downloaded here:
* https://drive.google.com/drive/folders/1LvwNxKYejpcS7sjPghAFu6OVVgWuTZri

_(You need to put the weight files in CrazyAra_X.X.X/model and remove or move the old weights somewhere else)_

### Strength Evaluation

The opening suite [zh-50_startpos.pgn](https://github.com/QueensGambit/CrazyAra/blob/master/etc/media/wiki/Strength_Evaluation/v0.3.1/zh-50_startpos.pgn) was used for generating the following matches using sequential ordering.

### Time control 5min/40 moves:

```python
[TimeControl "40/300"]
Score of CrazyAraFish-Dev vs CrazyAra_0.3.1: 16 - 4 - 0 [0.800]
Elo difference: 240.82 +/- 274.06

20 of 20 games finished.
```

#### Raw Networks policy comparison using greedy policy
_(Note: This takes no value predictions into account only policy)_

```python
Score of CrazyAraFish-0.3.1-RawNet vs CrazyAra-0.3.1-RawNet: 76 - 22 - 2 [0.770]
Elo difference: 209.91 +/- 82.47

100 of 100 games finished.
```


## Example Matches vs multi-variant Stockfish 10

### Test matches: Stockfish 10 (1 Mio NPS, 4 GB hash) - (CrazyAraFish 250-300 NPS):

### Time control 5min/40 moves:
* https://lichess.org/iGCLybsU/white#0
```
[Event "?"]
[Site "?"]
[Date "2019.01.14"]
[Round "?"]
[White "CrazyAra-Dev"]
[Black "stockfish-x86_64-modern  2018-11-29"]
[Result "1-0"]
[PlyCount "117"]
[TimeControl "40/300"]
[Variant "crazyhouse"]

1. e4 {+2.75/20 6.0s} Nf6 {-1.93/23 24s} 2. Nc3 {+3.37/24 5.7s}
e5 {-0.57/19 2.5s} 3. Nf3 {+2.99/27 5.7s} Nc6 {-0.73/21 7.0s}
4. Bc4 {+2.92/28 5.8s} Bc5 {-2.39/22 18s} 5. d3 {+3.77/28 7.4s}
d6 {-1.89/20 4.4s} 6. O-O {+3.81/33 7.4s} O-O {-2.06/22 15s}
7. Bg5 {+4.76/35 7.5s} h6 {-3.67/23 23s} 8. Bh4 {+5.39/31 3.7s}
Bd7 {-3.62/22 9.4s} 9. Nd5 {+9.53/22 7.1s} Nxd5 {-2.97/20 1.3s}
10. Bxd5 {+12.19/20 7.6s} Qb8 {-7.18/22 35s} 11. Bxc6 {+14.18/19 7.6s}
Bxc6 {-2.46/19 5.3s} 12. N@e7+ {+9.32/23 7.3s} Kh8 {-2.21/18 2.6s}
13. N@g6+ {+8.81/21 6.8s} fxg6 {-2.50/20 4.0s} 14. Nxg6+ {+8.29/25 3.8s}
Kg8 {-3.53/20 5.8s} 15. Nfxe5 {+14.46/18 7.8s} dxe5 {+2.88/18 2.0s}
16. P@e7 {+15.90/15 7.8s} N@h3+ {-4.52/21 11s} 17. Kh1 {+18.17/11 7.8s}
Rf4 {-6.30/19 5.4s} 18. Nxf4 {+14.55/17 7.2s} Nxf4 {-5.81/16 2.6s}
19. Qg4 {+11.28/16 7.9s} Qe8 {-9.50/20 30s} 20. P@f6 {+16.62/15 7.9s}
B@g6 {-14.08/20 23s} 21. fxg7 {+16.68/18 4.0s} Kxg7 {-13.31/16 1.2s}
22. R@f8 {+17.37/16 10s} N@h5 {-15.67/19 19s} 23. Rxe8 {+16.30/18 6.6s}
Rxe8 {-7.53/15 0.77s} 24. P@f5 {+17.33/15 10s} P@h3 {-4.20/16 1.1s}
25. Rg1 {+17.17/14 9.5s} N@h8 {-18.09/16 15s} 26. fxg6 {+27.55/19 6.5s}
Nhxg6 {-15.80/14 0.60s} 27. B@f6+ {+17.94/16 9.4s} Kh7 {-10.49/13 0.70s}
28. Q@f7+ {+17.96/15 7.5s} P@g7 {-13.55/15 5.3s} 29. Bxg7 {+21.38/13 7.3s}
Bxe7 {-34.73/15 9.9s} 30. Bxe5+ {+21.84/14 7.6s} N@g7 {-29.00/13 2.2s}
31. Bxe7 {+24.16/14 9.3s} R@f8 {-35.18/14 5.3s} 32. Bxf8 {+31.28/13 7.7s}
Rxf8 {-M14/14 0.65s} 33. Qgxg6+ {+19.23/17 8.4s} Nxg6 {-28.60/12 0.31s}
34. Qxg6+ {+21.00/17 8.5s} Kxg6 {-27.87/12 1.0s} 35. N@h4+ {+21.97/16 8.9s}
Kf7 {-24.10/12 0.47s} 36. B@g6+ {+23.52/15 8.2s} Ke6 {-31.37/14 2.6s}
37. P@d5+ {+23.24/15 8.2s} Kxe5 {-23.85/12 0.33s} 38. N@c4+ {+20.07/12 6.2s}
Kf6 {-25.32/14 1.5s} 39. dxc6 {+22.78/13 6.3s} B@e6 {-24.17/11 0.82s}
40. Bxh5 {+29.37/13 6.5s} Nxh5 {-28.30/10 0.47s} 41. B@e5+ {+23.10/12 7.4s}
Kg5 {-M14/27 25s} 42. N@f3+ {+16.93/21 7.4s} Rxf3 {-M14/24 4.2s}
43. Nxf3+ {+21.61/19 7.4s} Kg6 {-M12/30 6.3s} 44. P@f5+ {+34.04/17 7.4s}
Bxf5 {-M10/34 6.5s} 45. exf5+ {+30.56/17 3.7s} Kxf5 {-M8/36 7.7s}
46. B@e4+ {+27.51/19 8.6s} Ke6 {-M12/28 5.1s} 47. Nd4+ {+29.88/18 7.7s}
Kf7 {-M10/29 5.1s} 48. Bd5+ {+24.63/16 7.7s} Kg6 {-M10/29 5.9s}
49. Be4+ {+21.22/16 8.2s} Kf7 {-M10/23 7.2s} 50. Bd5+ {+18.02/17 7.5s}
Kg6 {-M10/31 7.2s} 51. gxh3+ {+27.05/17 7.5s} N@g3+ {-M18/14 7.0s}
52. fxg3 {+33.90/11 7.5s} B@f3+ {-M12/21 7.8s} 53. Bxf3 {+36.14/9 7.6s}
P@g2+ {-M12/21 4.1s} 54. Rxg2 {+37.28/9 7.6s} Q@f6 {-M10/25 10s}
55. Bxh5+ {+37.25/13 3.8s} Kh7 {-M8/28 3.1s} 56. P@g6+ {+55.72/11 6.8s}
Kg8 {-M6/48 4.7s} 57. P@h7+ {+65.48/9 5.5s} Kf8 {-M4/81 4.3s}
58. R@g8+ {+66.42/11 4.0s} Ke7 {-M2/1 0s} 59. R@e8# {+M1/1 10s, White mates} 1-0
```

### Time control: 5min/40 moves:
* https://lichess.org/p1fVcJNI/black
```
[Event "?"]
[Site "?"]
[Date "2019.01.14"]
[Round "?"]
[White "stockfish-x86_64-modern  2018-11-29"]
[Black "CrazyAra-Dev"]
[Result "1-0"]
[PlyCount "53"]
[TimeControl "40/300"]
[Variant "crazyhouse"]

1. e4 {+2.07/24 22s} e5 {-2.38/19 5.8s} 2. Nf3 {+2.29/22 3.0s}
Nc6 {-2.27/19 2.9s} 3. Bc4 {+2.46/23 5.4s} Be7 {-2.36/25 6.3s}
4. d4 {+3.53/20 4.2s} exd4 {-3.27/27 2.9s} 5. Nxd4 {+3.46/20 3.5s}
Nf6 {-1.63/34 8.6s} 6. Nc3 {+2.15/19 7.5s} d5 {-1.08/33 8.6s}
7. Nxc6 {+3.04/19 7.1s} bxc6 {-1.83/20 4.3s} 8. exd5 {+3.65/17 2.5s}
P@h3 {-1.34/19 8.7s} 9. P@h6 {+3.80/17 2.1s} hxg2 {-2.59/20 4.4s}
10. Rg1 {+4.24/18 3.5s} Rg8 {-1.70/22 11s} 11. hxg7 {+5.55/18 4.0s}
Rxg7 {-1.04/20 10s} 12. Bh6 {+3.85/19 11s} P@d2+ {-0.99/25 8.4s}
13. Kxd2 {+4.28/19 4.4s} N@e4+ {-0.93/26 9.8s} 14. Ke1 {+5.41/18 2.3s}
Bc5 {-0.78/21 8.4s} 15. Bxg7 {+12.12/16 4.9s} Bxf2+ {-2.57/24 8.7s}
16. Ke2 {+11.14/1 0s} Bg4+ {-2.07/22 9.3s} 17. P@f3 {+18.71/15 4.4s}
Bxg1 {+0.28/21 9.1s} 18. R@f8+ {+62.31/22 2.7s} Ke7 {-2.74/19 3.7s}
19. d6+ {+M21/19 4.1s} Nxd6 {-2.26/23 9.3s} 20. Rxf7+ {+M17/20 4.1s}
Nxf7 {-12.67/26 7.3s} 21. Bxf6+ {+M13/25 4.2s} Kxf6 {-13.54/24 4.1s}
22. Qxd8+ {+M11/30 4.7s} Rxd8 {-18.26/22 6.4s} 23. N@e4+ {+M9/32 3.8s}
Ke7 {-16.18/21 5.0s} 24. N@f5+ {+M7/37 7.4s} Bxf5 {-14.77/20 4.3s}
25. Q@f6+ {+M5/39 4.8s} Kd7 {-19.65/13 3.2s} 26. Qxf5+ {+M3/51 4.4s}
B@e6 {-48.32/2 13s} 27. Qxe6# {+M1/127 0.013s, White mates} 1-0
```

### Time control: 20min/40 moves 
_(Note: Due to higher reached depth the evaluation in lichess.org is different)_:
_This is CrazyAra's first win vs Stockfish (1 Mio NPS, 4 GB Hash) playing the black pieces._
* https://lichess.org/rOCqtDFy/black
```
[Event "?"]
[Site "?"]
[Date "2019.01.14"]
[Round "?"]
[White "stockfish-x86_64-modern  2018-11-29"]
[Black "CrazyAra-Dev"]
[Result "0-1"]
[PlyCount "126"]
[TimeControl "40/1200"]
[Variant "crazyhouse"]

1. e4 {+1.85/25 48s} e5 {-2.81/29 24s} 2. Nf3 {+2.75/24 12s} Nc6 {-2.70/27 8.2s}
3. Bc4 {+2.79/24 17s} Nf6 {-2.26/31 27s} 4. Ng5 {+4.23/22 10s}
d5 {-1.97/30 9.2s} 5. exd5 {+4.12/23 42s} Nd4 {-1.30/34 35s}
6. Nc3 {+4.07/23 20s} Bg4 {-0.98/34 39s} 7. f3 {+4.39/23 11s} Bf5 {-0.87/32 38s}
8. Nxf7 {+5.07/23 14s} Kxf7 {-1.07/21 8.3s} 9. P@e6+ {+2.76/21 31s}
Ke8 {-0.63/31 36s} 10. O-O {+1.75/23 68s} Bc5 {+0.92/18 7.3s}
11. P@e3 {+1.79/23 31s} Bxc2 {+1.55/20 32s} 12. Qe1 {+2.33/25 89s}
N@d3 {+1.71/18 32s} 13. Bxd3 {+2.48/21 7.7s} Bxd3 {+1.01/22 8.2s}
14. exd4 {+2.84/20 8.3s} Bxd4+ {+0.85/22 8.2s} 15. N@e3 {+2.44/23 39s}
B@g6 {+1.00/21 36s} 16. N@e2 {+0.04/23 100s} P@f4 {+1.71/22 34s}
17. b3 {+0.48/20 5.6s} fxe3 {+1.91/23 37s} 18. dxe3 {+2.66/21 8.7s}
Bxc3 {+1.79/20 8.2s} 19. Nxc3 {+3.94/18 8.3s} N@c2 {+2.46/21 35s}
20. Qf2 {+3.26/23 109s} Bxf1 {+2.96/26 35s} 21. Qxf1 {+3.47/20 18s}
Nxa1 {+2.96/19 37s} 22. Ba3 {+4.19/19 28s} P@d6 {+3.14/16 7.9s}
23. P@c5 {+0.17/22 102s} R@c2 {+10.10/27 36s} 24. B@h4 {+0.75/18 9.1s}
dxc5 {+5.10/23 38s} 25. Bxc5 {-1.55/18 26s} P@d6 {+4.92/16 8.0s}
26. Ne4 {-1.20/20 32s} R@c1 {+5.12/23 38s} 27. Nxf6+ {-4.57/20 41s}
gxf6 {+14.54/12 7.2s} 28. P@f7+ {-4.67/21 39s} Ke7 {+3.26/33 41s}
29. B@e1 {-4.30/18 12s} N@h5 {+4.38/24 39s} 30. Ba3 {-3.61/20 48s}
Rd1 {+5.31/30 41s} 31. N@g8+ {-2.78/22 6.9s} Rxg8 {+12.05/18 8.0s}
32. fxg8=N+ {-5.79/22 64s} Qxg8 {+13.43/17 8.2s} 33. R@d7+ {-7.38/20 16s}
Kf8 {+9.72/24 38s} 34. Bxd6+ {-5.17/20 26s} cxd6 {+4.32/24 9.3s}
35. P@e7+ {-0.34/18 3.6s} Ke8 {+7.49/26 38s} 36. Rxb7 {-16.52/19 16s}
P@e2 {+6.50/26 39s} 37. Qf2 {-9.07/22 6.8s} N@c5 {+15.13/18 36s}
38. Bxf6 {-15.97/20 13s} Nxf6 {+8.78/22 8.5s} 39. P@f7+ {-19.47/17 7.1s}
Bxf7 {+4.56/33 9.8s} 40. exf7+ {-19.38/19 3.9s} Kxf7 {+16.12/23 34s}
41. e8=Q+ {-18.84/20 95s} Kxe8 {+18.29/1 0.027s} 42. P@f7+ {-36.75/21 113s}
Qxf7 {+21.72/15 8.7s} 43. Rxf7 {-22.44/20 63s} Kxf7 {+20.01/16 7.7s}
44. B@e6+ {-39.53/20 60s} Nxe6 {+23.83/15 8.0s} 45. dxe6+ {-25.98/18 13s}
Kxe6 {+17.22/19 8.6s} 46. N@g5+ {-44.94/22 237s} Kd7 {+20.63/18 8.4s}
47. Q@f5+ {-36.38/20 65s} Kc7 {+23.80/15 34s} 48. Qxc2+ {-42.41/19 37s}
Nxc2 {+20.63/15 8.3s} 49. Qxe2 {-44.48/19 58s} Rxe1+ {+17.53/16 8.7s}
50. Qxe1 {-42.29/16 6.2s} Nxe1 {+21.57/16 8.8s} 51. R@f2 {-48.80/19 132s}
Nd3 {+25.36/18 38s} 52. Rc2+ {-M22/18 68s} P@c5 {+27.48/9 9.2s}
53. R@f1 {-M20/20 5.1s} P@f2+ {+20.22/19 9.3s} 54. Rcxf2 {-M18/22 8.8s}
Nxf2 {+27.26/21 9.0s} 55. Ne6+ {-M16/22 8.1s} Kd7 {+29.64/15 8.9s}
56. Nf8+ {-M14/23 6.8s} Rxf8 {+30.45/13 8.8s} 57. P@c6+ {-M12/26 6.1s}
Kxc6 {+30.26/15 39s} 58. P@b5+ {-M12/25 5.6s} Kb7 {+31.43/19 38s}
59. Rxf2 {-M8/36 6.1s} Q@e1+ {+35.09/16 8.6s} 60. N@f1 {-M6/37 6.5s}
Qxf2+ {+42.02/15 34s} 61. Kxf2 {-M6/45 5.9s} N@d3+ {+46.94/12 7.1s}
62. Kg3 {-M4/41 7.1s} B@f2+ {+60.84/13 6.2s} 63. Kh3 {-M2/1 0s}
Q@h4# {+M1/1 19s, Black mates} 0-1
```

### Test matches: Stockfish 10 (6.5-7.5 Mio NPS, 4 GB hash) - (CrazyAraFish 250-300 NPS):

#### Time control 20min/40 moves:

```python
Score of CrazyAraFish-0.3.1 vs stockfish-x86_64-modern  2018-11-29: 0 - 6 - 0 [0.000]
Elo difference: -inf +/- nan

6 of 6 games finished.
```

### Example Game 1 / 6

__CrazyAraFish had a +M12, +M16, +M26 but failed to execute them.__

```
[Event "crazyarafish_dev_vs_sf10_20min"]
[Site "?"]
[Date "2019.01.17"]
[Round "1"]
[White "CrazyAraFish-0.3.1"]
[Black "stockfish-x86_64-modern  2018-11-29"]
[Result "0-1"]
[PlyCount "218"]
[TimeControl "40/1200"]
[Variant "crazyhouse"]

1. e4 {book} d5 {-2.10/27 79s} 2. exd5 {+4.03/27 8.9s} Nf6 {-1.88/23 7.8s}
3. Nc3 {+4.33/28 8.5s} Nxd5 {-3.11/26 50s} 4. d4 {+4.35/33 25s}
e6 {-1.20/23 25s} 5. Nf3 {+4.17/31 9.3s} Bb4 {-1.41/25 22s}
6. Bd2 {+4.29/29 8.7s} P@a3 {-1.76/24 35s} 7. Nxd5 {+2.43/22 8.7s}
Bxd2+ {-1.02/21 10s} 8. Nxd2 {+2.75/24 39s} exd5 {-2.90/23 30s}
9. Bb5+ {+2.89/25 34s} B@c6 {0.00/22 17s} 10. Qe2+ {+2.99/18 8.0s}
Be6 {0.00/25 67s} 11. P@f5 {+3.19/27 37s} Bxb5 {-3.06/24 67s}
12. Qxb5+ {+3.81/20 8.7s} Nd7 {-5.26/26 151s} 13. fxe6 {+11.63/19 7.5s}
fxe6 {-5.38/23 21s} 14. B@h3 {+9.73/19 34s} B@a6 {-5.20/25 87s}
15. Qxa6 {+11.56/27 35s} bxa6 {-9.51/21 32s} 16. Bxe6 {+6.50/26 37s}
axb2 {-9.36/20 69s} 17. B@f7+ {+7.60/24 37s} Kf8 {-6.05/21 21s}
18. B@a3+ {+5.35/21 8.5s} N@d6 {-11.59/23 96s} 19. Bxb2 {+9.69/12 7.6s}
Nxf7 {-7.42/18 11s} 20. O-O {+9.51/11 7.5s} Ng5 {-6.96/21 46s}
21. P@b7 {+10.65/16 35s} Rb8 {-9.69/20 18s} 22. N@c6 {+9.67/17 35s}
Nxe6 {-7.64/21 36s} 23. Ba3+ {+7.45/23 38s} P@c5 {-10.59/21 59s}
24. Nxd8 {+17.31/13 7.1s} Rxd8 {-8.05/16 1.8s} 25. B@g4 {+15.12/16 35s}
Q@f6 {-10.57/22 45s} 26. Rae1 {+14.64/16 35s} B@f7 {-8.12/17 2.9s}
27. Bxe6 {+16.56/17 35s} Bxe6 {-6.75/16 1.8s} 28. Rxe6 {+14.61/14 35s}
Qxe6 {-10.95/18 17s} 29. N@f4 {+13.44/16 35s} Qe7 {-11.51/21 29s}
30. Q@e6 {+17.69/13 7.5s} R@e8 {-11.78/19 2.9s} 31. Bxc5 {+18.95/18 35s}
Nxc5 {-8.71/17 1.7s} 32. dxc5 {+14.77/24 36s} Qxe6 {-4.97/17 3.0s}
33. Nxe6+ {+4.54/20 9.1s} Rxe6 {-4.06/17 1.7s} 34. N@g5 {+12.77/18 35s}
B@f7 {-2.13/14 4.5s} 35. Q@f5 {+13.34/18 34s} B@f6 {-0.71/20 7.0s}
36. Nxe6+ {+3.97/28 42s} Bxe6 {+0.01/16 1.2s} 37. Qxe6 {+10.18/17 7.8s}
B@f7 {0.00/19 7.1s} 38. Qxf6 {+6.87/24 39s} N@h3+ {0.00/19 7.5s}
39. Kh1 {+19.43/13 8.1s} gxf6 {0.00/21 1.3s} 40. B@h6+ {+3.83/26 41s}
P@g7 {0.00/24 8.0s} 41. Bxg7+ {+4.20/24 40s} Kg8 {0.00/26 24s}
42. B@g1 {+4.24/18 8.8s} Q@g6 {-8.45/25 232s} 43. R@g3 {+6.85/21 8.8s}
Q@g5 {-10.61/25 255s} 44. P@e7 {+13.75/16 37s} Kxg7 {-9.08/21 12s}
45. exd8=Q {+10.03/20 39s} Rxd8 {-10.99/23 31s} 46. P@e7 {+7.66/21 9.1s}
Rg8 {-13.37/25 105s} 47. Rxg5 {+15.35/23 37s} Nxg5 {-13.95/24 32s}
48. b8=Q {+16.28/22 38s} Kh8 {-18.55/22 85s} 49. P@h6 {+13.58/20 38s}
Qxh6 {-9.26/24 12s} 50. B@f8 {+10.87/21 38s} P@g7 {-4.77/24 21s}
51. Bxg7+ {+2.88/27 38s} Qxg7 {-4.44/24 9.4s} 52. Q@f8 {+4.67/30 38s}
B@h6 {-10.71/24 64s} 53. Qxg7+ {+5.01/28 45s} Bxg7 {-6.24/24 4.9s}
54. Qxg8+ {+3.74/24 9.9s} Bxg8 {-5.02/21 6.1s} 55. R@f8 {+6.70/26 39s}
B@f7 {-8.41/24 49s} 56. Rxg8+ {+5.72/27 39s} Bxg8 {-7.45/19 3.4s}
57. B@f8 {+6.68/24 39s} R@g6 {-5.78/23 11s} 58. Bxg7+ {+5.57/22 10.0s}
Rxg7 {-5.35/23 23s} 59. P@h6 {+5.69/20 9.7s} Rxe7 {-5.49/22 9.2s}
60. Q@f8 {+11.85/18 37s} Q@f7 {-4.93/22 11s} 61. Qxf7 {+14.96/22 31s}
Rxf7 {-2.44/21 5.2s} 62. R@f8 {+11.78/17 39s} B@g7 {-7.36/25 68s}
63. Rxf7 {+10.99/24 37s} Bxh6 {-3.11/20 3.1s} 64. B@g7+ {+4.39/28 44s}
Bxg7 {-3.11/1 0s} 65. Rxg7 {+4.52/21 9.9s} B@f8 {-7.81/22 28s}
66. Rxg5 {+15.12/15 40s} fxg5 {-10.52/23 37s} 67. Q@d8 {+13.13/16 41s}
R@f7 {-10.12/18 2.6s} 68. B@d4+ {+6.36/19 44s} P@g7 {-11.56/21 22s}
69. Qxf8 {+8.65/28 45s} Rxf8 {-11.89/18 7.5s} 70. Bxg7+ {+7.16/22 9.9s}
Kxg7 {-11.89/1 0s} 71. P@e7 {+14.61/18 41s} Rf7 {-10.61/18 10s}
72. e8=Q {+15.45/15 9.3s} B@h3 {-13.95/15 7.2s} 73. R@g3 {+15.90/16 9.3s}
R@g6 {-13.32/15 1.7s} 74. Rxh3 {+19.40/19 42s} Q@g4 {-12.53/14 0.28s}
75. Rg3 {+20.25/21 43s} Qb4 {-15.40/14 3.6s} 76. B@c3+ {+19.89/24 43s}
Qxc3 {-16.87/15 1.7s} 77. Rxc3 {+20.35/14 9.7s} N@c6 {-18.05/15 1.4s}
78. Qxf7+ {+21.47/18 42s} Kxf7 {-23.46/15 0.79s} 79. Q@d7+ {+23.59/18 42s}
P@e7 {-23.86/12 0.45s} 80. Qxc6 {+28.82/14 9.5s} Rxc6 {-27.79/8 0.26s}
81. N@e5+ {+20.27/17 9.4s} Kf6 {-M12/36 133s} 82. N@e8+ {+16.71/20 41s}
Kxe5 {-M16/21 29s} 83. f4+ {+17.34/16 36s} Ke6 {-33.73/17 66s}
84. fxg5 {+23.71/20 36s} Kd7 {-29.31/16 74s} 85. P@f7 {+22.09/16 36s}
B@h3 {-25.30/17 107s} 86. Rxh3 {+24.32/15 9.7s} Bxf7 {-48.17/15 219s}
87. Rxf7 {+22.50/13 9.4s} Q@d8 {-M26/16 160s} 88. Nf6+ {+20.68/20 43s}
Rxf6 {-31.43/13 6.7s} 89. gxf6 {+19.86/18 9.8s} Q@g5 {-42.37/13 115s}
90. fxe7 {+26.26/17 38s} Qxg2+ {-36.57/17 24s} 91. Kxg2 {+14.60/1 0.049s}
Qg8+ {-35.56/16 5.3s} 92. R@g7 {+21.90/16 39s} N@e1+ {-28.31/17 28s}
93. Kf1 {+24.88/11 8.6s} Qxf7+ {-38.18/17 11s} 94. Rxf7 {+18.60/11 9.0s}
P@e2+ {-33.62/16 23s} 95. Kxe2 {+21.23/9 8.8s} P@d3+ {-33.96/15 52s}
96. cxd3 {+18.46/9 9.4s} N@c3+ {-18.73/12 2.0s} 97. Ke3 {+16.79/15 34s}
d4+ {-31.69/15 38s} 98. Kf4 {+8.31/21 45s} Nxd3+ {-30.26/16 33s}
99. Rxd3 {+23.89/11 9.5s} Ne2+ {-39.94/15 19s} 100. Kf3 {+23.07/9 10.0s}
Nxg1+ {-28.20/11 1.5s} 101. Ke4 {+20.77/7 10s} P@d5+ {-28.02/14 9.1s}
102. Kxd5 {+20.16/11 38s} P@e6+ {-5.74/14 4.4s} 103. Kxd4 {+20.80/8 9.7s}
R@d5+ {-4.85/13 4.1s} 104. Kc3 {+17.68/9 9.7s} Rxd3+ {+M21/18 0.99s}
105. Kxd3 {+1.63/19 11s} N@e1+ {+M19/21 0.91s} 106. Kd4 {+3.09/34 49s}
Ne2+ {+M13/28 1.1s} 107. Ke4 {-10.33/16 31s} R@e5+ {+M5/59 0.88s}
108. Kxe5 {+9.39/1 0.062s} B@d4+ {+M3/65 1.2s} 109. Ke4 {+1.61/1 0.056s}
P@d5# {+M1/127 0.019s, Black mates} 0-1
```

### Goal
The goal is to create a dataset from stockfish 10 playing against itself with at least **250k crazyhouse games** and at maximum **1 million crazyhouse game**.
The starting positions are based on one thousand unique opening positions in the [lichess.org opening explorer](https://lichess.org/analysis/crazyhouse).

For each game position stockfish will use **1 million +/- 100k** nodes with a hash size of **512mb**.

### Motivation
* Having an engine based perspective on human based opening helps developing crazyhouse opening theory.
* It can help to discover stockfish's weaknesses which can later be fixed.
* It can be used to train a neural network which tries to mimic 1 million nodes Stockfish play using only 1 node.

### Components:

For running stockfish in self play mode.

#### 1. `cutechess-cli` (Cute Chess Command Line Interface):
 Download Cute Chess 1.0.0.
* https://github.com/cutechess/cutechess/releases
* Windows systems: Download `cutechess_setup.exe` and run the installation wizard.
* Linux (Ubuntu[Debian]): Download `cutechess_20170720.1.0.0.1.0.0-1_amd64.deb` and install it with

`sudo apt-get install cutechess_20170720.1.0.0.1.0.0-1_amd64.deb`

_The `cutechess-cli` should be added to the environment path variable by default after installing cutechess. This way you can run `cutechess-cli` from any location. If you built `cutechess-cli` manually it should be located at `cutechess/projects/cli/cutechess-cli`._

#### 2. Multi-variant stockfish 10:
Download the latest release `variant_sf_10`
* https://github.com/ddugovic/Stockfish/releases
* Windows systems: Download the binary `stockfish-windows-x86_64-modern.exe`
* Linux (Ubuntu[Debian]): Download the binary `stockfish-x86_64-modern`

#### 3. Opening Suite
Download [1k_cz_lichess_startpos.pgn](https://raw.githubusercontent.com/QueensGambit/CrazyAra/master/etc/sf_self_play/1k_cz_lichess_startpos.pgn).

This opening book is based on the neural network weights which was trained on the [lichess.org database](https://database.lichess.org/).
Consequently the opening book does correspond to the most popular human crazyhouse openings.
The file ` 1k_cz_lichess_startpos.pgn` features 1,000 unique opening positions where each opening has `5.84 +/- 2.77` plys. One ply is a half-move in chess notation.

#### 4. Game Generator Script
Download [sf_cz_game_generator.py](https://raw.githubusercontent.com/QueensGambit/CrazyAra/master/etc/sf_self_play/sf_cz_game_generator.py).

Make sure you have [python](https://www.python.org/) installed on your system.

Start the script on your command line with

`python sf_cz_game_generator.py --sf_path SF_PATH --opening_book_path OPENING_BOOK_PATH`

and set the paths accordingly. Give the full path for the excecutable file including `.exe` on windows.

(_If python has trouble parsing a path which contain spaces you can try putting the path in `"` or relocate the executable somewhere else._) 

If you put [1k_cz_lichess_startpos.pgn](https://raw.githubusercontent.com/QueensGambit/CrazyAra/master/etc/sf_self_play/1k_cz_lichess_startpos.pgn) in the same directory as [sf_cz_game_generator.py](https://raw.githubusercontent.com/QueensGambit/CrazyAra/master/etc/sf_self_play/sf_cz_game_generator.py) then you don't have to set `OPENING_BOOK_PATH`.

The games will be exported to a file `sf_vs_sf_USERNAME.pgn` in your local directory.

You can change the name of the file via `--pgnout_path PGNOUT_PATH`.

You can stop the generation any time using `ctrl+c`/`command+c`/`closing terminal` and continue with the same command as above. New games will be appended to the pgn-file. 

_Speed: Using a `Intel® Core™ i5-8250U CPU @ 1.60GHz × 8` every minute 4 new games are generated._
_The generator script will call the `cutechess-cli` excecutable and will define the settings for the matches, so you don't have to start the `cutechess-cli` in parallel._

`$ python sf_cz_game_generator.py -h`
```sh
usage: sf_cz_game_generator.py [-h] [--cutechess_cli_path CUTECHESS_CLI_PATH]
                               [--sf_path SF_PATH]
                               [--opening_book_path OPENING_BOOK_PATH]
                               [--pgnout_path PGNOUT_PATH] [--threads THREADS]
                               [--hash HASH] [--variant VARIANT]

Sf self play game generator v1.0

optional arguments:
  -h, --help            show this help message and exit
  --cutechess_cli_path CUTECHESS_CLI_PATH
                        cutechess executable path (default: cutechess-cli)
  --sf_path SF_PATH     cutechess executable path (default: /home/queensgambit
                        /Programs/crazyhouse_engines/stockfish/stockfish-x86_6
                        4-modern)
  --opening_book_path OPENING_BOOK_PATH
                        opening book path (default: 1k_cz_lichess_startpos.pgn
  --pgnout_path PGNOUT_PATH
                        filepath where the games will be stored (default:
                        sf_vs_sf_queensgambit.pgn)
  --threads THREADS     number of threads for generating games (default: 7
                        number of cores-1 detected by python)
  --hash HASH           hash size in mb (default: 512)
  --variant VARIANT     define the chess variant (default:
                        crazyhouse)'3check': Three-check Chess '5check': Five-
                        check Chess 'atomic': Atomic Chess 'berolina':
                        Berolina Chess 'capablanca': Capablanca Chess
                        'caparandom': Capablanca Random Chess 'checkless':
                        Checkless Chess 'chessgi': Chessgi (Drop Chess)
                        'crazyhouse': Crazyhouse (Drop Chess) 'extinction':
                        Extinction Chess 'fischerandom': Fischer Random
                        Chess/Chess 960 'gothic': Gothic Chess 'horde': Horde
                        Chess (v2) 'janus': Janus Chess 'kinglet': Kinglet
                        Chess 'kingofthehill': King of the Hill Chess 'loop':
                        Loop Chess (Drop Chess) 'losers': Loser's Chess
                        'racingkings': Racing Kings Chess 'standard': Standard
                        Chess.
```

### Upload:
Upload the games to the full dataset by uploading the pgn-file to [google drive](https://drive.google.com/drive/folders/1Ao_e5yDu4k2vyCOOy1uK6_79ti80O9e9).

The pgn-files will be concatenated to one big dataset on:

[Saturday, 5 January 2019, 20:00:00 (UTC time)](https://www.timeanddate.com/countdown/generic?iso=20190105T20&p0=%3A&font=cursive).

**UPDATE:**
On 5 January 2019: 49172 games have been generated by 3 people
* queensgambit (18458)
* crazyhorse (16682)
* picachu (14032)

The deadline for creating the dataset was extended to [Saturday, 12 January 2019, 20:00:00 (UTC time)](https://www.timeanddate.com/countdown/generic?iso=20190112T20&p0=%3A&font=cursive).

## Appendix:

### NPS check
You can check if the game generation is working properly by creating a 1 min crazyhouse using `cutechess-gui`.

After launching `cutechess-gui` add stockfish to the engine list:

Go to `Tools->Settings->Engines->+->`

`Tab: Basic`

`Name: stockfish-x86_64-modern` `Command: ./stockfish-x86_64-modern` `Working Directory: /home/queensgambit/Programs/crazyhouse_engines/stockfish`

Now give proper settings in `Tab: Advanced`:
* `Threads=7` (depending on your system)
* `Hash=512`

Start a new game `Game->New->` and select `CPU: stockfish-x86_64-modern`, `Variant: crazyhouse`, `Time Control: 40 moves in 1min`.
During the game you should see `NPS` statistics as well as the reached `depth`.