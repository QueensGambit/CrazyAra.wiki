Engine settings
---------------
The Monte-Carlo-Tree-Search runs playouts also called simulations in the search tree and updates the node statistics.
final move is chosen according to the visit count of each direct child node.
One playout is defined as expanding one new node in the tree. In the case of chess this means evaluating a new board position.

If the evaluation for one move takes too long on your hardware you can decrease the value for:

`nb_playouts_empty_pockets` and `nb_playouts_filled_pockets`.

For more details and the mathematical equations please take a look at src/domain/agent/README.md as well as the official DeepMind-papers.

![engine_settings](https://raw.githubusercontent.com/QueensGambit/CrazyAra/master/etc/media/wiki/Install_Guide/engine_settings.png)

|Parameter | Description| 
|:--------|:-------|
| threads | Number of threads to evaluate the nodes in parallel
| playouts_empty_pockets | Number of playouts/simulations which will be done if the Crazyhouse-Pockets of both players are empty.
| playouts_filled_pockets | Number of playouts/simulations which will be done if at least one player has a piece in its pocket. The number of legal-moves is higher when drop moves are available.|
| nb_playouts_update | Number of playouts to process for updating the statistics like `current_search_depth`, `current_search_time_s`. |
| cpuct | CPUCT-value which weights the balance between the policy/action and value term. The playstyle depends strongly on this value. |
| dirichlet_epsilon | Weigh value for the dirichlet noise. If 0. -> no noise. If 1. -> complete noise. The dirichlet noise ensures that unlikely nodes can be explored |
| dirichlet_alpha | Alpha parameter of the dirichlet noise which is applied to the prior policy for the current root node: https://en.wikipedia.org/wiki/Dirichlet_process |
| max_search_time_s | Maximum number of seconds for which the network will evaluate the given position.|
| max_search_depth | Maximum search depth to reach in the current search tree. If the depth has been reached the evaluation stops. |
| temperature | The temperature parameters is an exponential scaling factor which is applied to the posterior policy. Afterwards the chosen move to play is sampled from this policy. Range: [0.,1.]: If 0. -> Deterministic policy. The move is chosen with the highest probability If 1. -> Pure random sampling policy. The move is sampled from the posterior without any scaling being applied.|
| clip_quantil | A quantil clipping parameter with range [0., 1.]. All cummulated low percentages for moves are set to 0. This makes sure that very unlikely moves (blunders) are clipped after the exponential scaling.|
| virtual_loss | An artificial loss term which is applied to each node which is currently being visited. This term make it look like that the current visit of this node led to +X losses where X is the virtual loss. This prevents that every thread will evaluate the same node.|
| threshold_time_for_raw_net_ms | Number of time left to play in milliseconds at which the MCTS will be replaced by the raw network predictions. This should ensure that CrazyAra doesn't loose on time. If the time left in ms is higher than the threshold again, the MCTS will be reactivated. |