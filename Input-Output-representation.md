Input representation
---------------------

The overall input representaiton can be seen as a hybrid between chess and shogi compared to to the 

Changes for both CrazyAra 0.1 and CrazyAra 0.2:
-> the main difference is the avoidance of a history representatin.

This has several motivations:
* Crazyhouse, as well as chess is a full information game. In theory the history isn't needed to find the best possible move.
* The avoidance of the history allows better compatibility as an analysis uci engine.
Otherwise one would have to add dummy layers which will distort the network predictions.
* Avoiding the history reduces model parameters, storage for saving the dataset and allows higher batch-sizes during training
* The en-passent capture possibility has been included in the input representation as an additional layer 
-> this allows fen-conversion capability while maintaining a small input shape.
* Deep Mind mentioned that the history acts as an attention mechanism.
If one is interested in this attention mechanism one could also only highlight only the last move squares.

Overview of the full input-plane representation:

### Crazyhouse

| Feature | Planes | Comment |
|---|:---:|:---|
|P1 piece | 6 | pieces are ordered: PAWN, KNIGHT, BISHOP, ROOK, QUEEN, KING
|P2 piece | 6 | pieces are ordered: PAWN, KNIGHT, BISHOP, ROOK, QUEEN, KING
|Repetitions | 2 | two planes (full zeros/ones) indicating how often the board positions has occurred
|P1 prisoner count | 5 | pieces are ordered: PAWN, KNIGHT, BISHOP, ROOK, QUEEN) (excluding the KING)
|P2 prisoner count | 5 | pieces are ordered: PAWN, KNIGHT, BISHOP, ROOK, QUEEN) (excluding the KING)
|P1 Promoted Pawns Mask | 1 | binary map indicating the pieces which have been promoted
|P2 Promoted Pawns Mask | 1 | binary map indicating the pieces which have been promoted
|En-passant square | 1 | Binary map indicating the square where en-passant capture is possible
|Colour | 1 | all zeros for black and all ones for white|
|Total move count | 1 | integer value setting the move count (uci notation))
|P1 castling | 2 | One if castling is possible, else zero
|P2 castling | 2 | One if castling is possible, else zero
|No-progress count | 1 | Setting the no progress counter as integer values, (described by uci halfmoves format)
---
The history list of the past 7 board states have been removed

The total number of planes is calculated as follows:

**27 + 7 = 34 planes total** 

    
* All Input planes are scaled to the linear range of [0.,1].

For this several constants are introduced `MAX_NB_PRISONERS`, `MAX_NB_MOVES`, `MAX_NB_NO_PROGRESS`. See `crazyhouse/constants.py` for more details.

This was essential when training with Stochastic Gradient Descent.
The Adam optimizer could handle un-normalized input features better, but converged overall to a worse local minimum compared to SGD Nesetrov Momentum on normalized features.


Output representation
---------------------

CrazyAra 0.1 used a simliar policy encoding as AlphaZero:
Using semantic planes for each compass directions, special planes for knight moves, etc.
The old policy description had two minor disadvantages:
1. The total flattened policy vector had 4992 entries of which more than half of the entries are illegal moves. 
This is due to the fact that you can't access the region out of the board if the piece is located at the edge.
Generally it should be avoided to train a neural net with classes that never occurred and will occur in the dataset.
2. Alpha-Zero's output description does only represent promoting to minor pieces treating promoting to queen as default.
This leads to am ambiguity when converting the move to uci-notation because `e7e8` and `e7e8q` are seen as two different moves.

CrazyAra 0.2 uses a more compact policy representation.
It makes uses of a constant vector which stores all possible uci-moves in any given Crazyhouse-Board-State.
Most of these entries are traditional chess moves. At the end of the vector all possible dropping moves have been added.
This vector has only 2272 entries.

Output representation
---------------------

CrazyAra 0.1 used a simliar policy encoding as AlphaZero:
Using semantic planes for each compass directions, special planes for knight moves, etc.
The old policy description had two minor disadvantages:
1. The total flattened policy vector had 4992 entries of which more than half of the entries are illegal moves. 
This is due to the fact that you can't access the region out of the board if the piece is located at the edge.
Generally it should be avoided to train a neural net with classes that never occurred and will occur in the dataset.
2. Alpha-Zero's output description does only represent promoting to minor pieces treating promoting to queen as default.
This leads to am ambiguity when converting the move to uci-notation because `e7e8` and `e7e8q` are seen as two different moves.

CrazyAra 0.2 uses a more compact policy representation.
It makes uses of a constant vector which stores all possible uci-moves in any given Crazyhouse-Board-State.
Most of these entries are traditional chess moves. At the end of the vector all possible dropping moves have been added.
This vector has only 2272 entries.
