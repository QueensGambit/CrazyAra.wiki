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

Three quick test matches have been done with Stockfish 10 using 1 Mio NPS and 4 GB hash - CrazyAra achieved 300 NPS:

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