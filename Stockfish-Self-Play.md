Stockfish Self Play
-------------------

### Components:

For running stockfish in self play mode.

#### 1. `cutechess-cli` (Cute Chess Command Line Interface):
 Download Cute Chess 1.0.0.
* https://github.com/cutechess/cutechess/releases
* Windows systems: Download `cutechess_setup.exe` and run the installation wizard.
* Linux (Ubuntu[Debian]): Download `cutechess_20170720.1.0.0.1.0.0-1_amd64.deb` and install it with 
`sudo apt-get install cutechess_20170720.1.0.0.1.0.0-1_amd64.deb`

#### 2. Multi-variant stockfish 10:
Download the latest release `variant_sf_10`
* https://github.com/ddugovic/Stockfish/releases
* Windows systems: Download the binary `stockfish-windows-x86_64-modern.exe`
* Linux (Ubuntu[Debian]): Download the binary `stockfish-x86_64-modern`

#### 3. Opening Suite
Download [1k_cz_lichess_startpos.pgn](https://github.com/QueensGambit/CrazyAra/blob/master/etc/sf_self_play/1k_cz_lichess_startpos.pgn).

This opening book is based on the neural network weights which was trained on the [lichess.org database](https://database.lichess.org/).
Consequently the opening book does correspond to the most popular human crazyhouse openings.
The file ` 1k_cz_lichess_startpos.pgn` features 1,000 unique opening positions where each opening has `5.84 +/- 2.77` plys. One ply is a half-move in chess notation.

#### 4. Game Generator Script
Download [sf_cz_game_generator.py](https://github.com/QueensGambit/CrazyAra/blob/master/etc/sf_self_play/sf_cz_game_generator.py).

Make sure you have [python](https://www.python.org/) installed on your system.

Start the script with `python sf_cz_game_generator.py --sf_path SF_PATH --opening_book_path OPENING_BOOK_PATH`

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
                        cutechess executable path (default: cutechess-cli
  --sf_path SF_PATH     cutechess executable path (default: /home/queensgambit
                        /Programs/crazyhouse_engines/stockfish/stockfish-x86_6
                        4-modern
  --opening_book_path OPENING_BOOK_PATH
                        opening book path (default: 1k_cz_lichess_startpos.pgn
  --pgnout_path PGNOUT_PATH
                        filepath where the games will be stored (default:
                        sf_vs_sf_queensgambit.pgn
  --threads THREADS     number of threads for generating games (default: 7
                        number of cores-1 detected by python,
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
Upload the games to [google drive](https://drive.google.com/drive/folders/1Ao_e5yDu4k2vyCOOy1uK6_79ti80O9e9).
The pgn-files will be concatenated to one big dataset on January 5th, 20:00 (UTC).

