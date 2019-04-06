This project provides Java implementations of more than 35 algorithms for generating so called "perfect mazes" (which are just spanning trees of undirected graphs).

[[/images/mazedemoapp.png|Maze Demo App]]

On the web, many maze generation implementations in all possible programming languages can be found. The popularity of these algorithms probably comes from the fact that mazes and their creation processes are visually appealing and not really difficult to implement. The most popular algorithm seems to be "recursive backtracking" which is random depth-first traversal of a graph. 

On the other hand, there are only a few websites where the whole spectrum of maze creation algorithms is investigated. One prominent example is [this blog](http://weblog.jamisbuck.org/2011/2/7/maze-generation-algorithm-recap) where Jamis Buck presents the most popular maze algorithms together with Ruby/Javascript implementations. Reading his blog led myself to investigate this topic too.

Initially, I just intended to implement some of these algorithms to learn about the (then) new Java features (streams, lambda expressions). I also wanted to implement the needed data structures (graph, grid graph, union-find, ...) not just in an "ad-hoc" fashion. The maze algorithm implementations should become pure *graph algorithms* without any UI or animation related parts. The underlying algorithm, for example a minimum-spanning tree algorithm, should remain recognizable in the maze generator code. Avoiding dependencies to UI frameworks should help in making the code more reusable. For example, the animated GIF images below have been created using a grid graph observer which takes snapshots of the maze while being created. 

In the end, all the algorithms presented in Jamis Buck's blog and even some new algorithms got implemented. 

One new algorithm is a modification of Eller's algorithm that in contrast to the original doesn't generate the maze row-wise but from the center of the grid towards the outer borders. The resulting maze however is heavily biased. 

Other new algorithms are variations of [David B. Wilson's](http://dbwilson.com/) uniform spanning tree algorithm. They result from the different possibilities for selecting the random walk start cells. Because the order in which the random walk start cells are selected is arbitrary, there are lots of interesting choices: For example, one can start the random walks in the order defined by a space-filling curves like [Hilbert](https://github.com/armin-reichert/graph/tree/master/graph-core/src/main/java/de/amr/graph/grid/curves/HilbertCurve.java), [Peano](https://github.com/armin-reichert/graph/tree/master/graph-core/src/main/java/de/amr/graph/grid/curves/PeanoCurve.java) or [Moore](https://github.com/armin-reichert/graph/tree/master/graph-core/src/main/java/de/amr/graph/grid/curves/MooreLCurve.java) curves. 

You can also use any other interesting pattern for filling a grid. In any case you'll get a visually appealing maze creation process.

The companion repository [graph](https://github.com/armin-reichert/graph) contains a number of path finding algorithms for "solving" the generated mazes: 

* Breadth-First Search 
* Depth-First Search
* Greedy Best-First Search
* Hill Climbing
* A*
* Uniform-Cost Search (Dijkstra).

The included [demo application](https://github.com/armin-reichert/mazes-demos/releases/) demonstrates all implemented maze generators and path finders. Using a control panel you can interactively select the generation algorithm, path finder, grid resolution and rendering style ("walls", "passages").

In many implementations of maze generators a sharp differentiation is made between "wall builders" and "passage carvers" which I find slightly misleading. Interpreting a grid vertex as a "room" and a missing edge between two grid neighbors as a "wall" between them is just a matter of rendering the grid:

[[/images/fluent-passage-width-maze.png|Fluent passage width maze]]

To achieve the mentioned goals, I implemented
- an API for [graph](https://github.com/armin-reichert/graph/tree/master/graph-core/src/main/java/de/amr/graph/core/api/Graph.java) and [2D-grid](https://github.com/armin-reichert/graph/tree/master/graph-core/src/main/java/de/amr/graph/grid/api/GridGraph2D.java) data structures 
- a space-efficient implementation of a [2D-grid](https://github.com/armin-reichert/graph/tree/master/graph-core/src/main/java/de/amr/graph/grid/impl/GridGraph.java) with ability to store cell and edge content
- a publish-subscribe mechanism for observing graph/grid operations and different path finding algorithms.

This is the maze generator derived from Kruskal's minimum spanning tree algorithm:

```java
public class KruskalMST implements MazeGenerator {

	private GridGraph2D<TraversalState, Integer> grid;
	private MazeGridFactory factory;

	public KruskalMST(MazeGridFactory factory, int numCols, int numRows) {
		this.factory = factory;
		grid = factory.emptyGrid(numCols, numRows, UNVISITED);
	}

	@Override
	public GridGraph2D<TraversalState, Integer> getGrid() {
		return grid;
	}

	@Override
	public GridGraph2D<TraversalState, Integer> createMaze(int x, int y) {
		Partition<Integer> forest = new Partition<>();
		permute(factory.fullGrid(grid.numCols(), grid.numRows(), UNVISITED).edges()).forEach(edge -> {
			int u = edge.either(), v = edge.other();
			if (forest.find(u) != forest.find(v)) {
				grid.addEdge(u, v);
				grid.set(u, COMPLETED);
				grid.set(v, COMPLETED);
				forest.union(u, v);
			}
		});
		return grid;
	}
}
```
Anybody familiar with the Kruskal algorithm will immediately recognize it in this code. The difference is that in the maze generator the edges of a (full) grid are selected in random  order where the original MST algorithm greedily selects the minimum cost edge in each step.

Implemented maze generation algorithms:

### Graph Traversal:

#### [Random Breadth-First-Search](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/traversal/RandomBFS.java)

[[/images/gen/maze_80x60_RandomBFS.gif|Random BFS]]
#### [Random Depth-First-Search, iterative](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/traversal/IterativeDFS.java)

[[/images/gen/maze_80x60_IterativeDFS.gif|]]

#### [Random Depth-First-Search, recursive](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/traversal/RecursiveDFS.java)

[[/images/gen/maze_40x30_RecursiveDFS.gif|]]

### [Growing tree](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/traversal/GrowingTree.java)

- [Growing tree (always first vertex selected)](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/traversal/GrowingTreeAlwaysFirst.java)

[[/images/gen/maze_80x60_GrowingTreeAlwaysFirst.gif|]]

- [Growing tree (always last vertex selected)](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/traversal/GrowingTreeAlwaysLast.java)

[[/images/gen/maze_80x60_GrowingTreeAlwaysLast.gif|]]

- [Growing tree (always random vertex selected)](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/traversal/GrowingTreeAlwaysRandom.java)

[[/images/gen/maze_80x60_GrowingTreeAlwaysRandom.gif|]]

- [Growing tree (last or random vertex selected)](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/traversal/GrowingTreeLastOrRandom.java)

[[/images/gen/maze_80x60_GrowingTreeLastOrRandom.gif|]]

### Minimum Spanning Tree:

#### [Boruvka](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/mst/BoruvkaMST.java)

[[/images/gen/maze_80x60_BoruvkaMST.gif|]]

#### [Kruskal](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/mst/KruskalMST.java)

[[/images/gen/maze_80x60_KruskalMST.gif|]]

#### [Prim](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/mst/PrimMST.java)

[[/images/gen/maze_80x60_PrimMST.gif|]]

#### [Reverse-Delete, base algorithm](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/mst/ReverseDeleteMST.java)

  - [Reverse-Delete, DFS variant](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/mst/ReverseDeleteMST_DFS.java)

  - [Reverse-Delete, BFS variant](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/mst/ReverseDeleteMST_BFS.java)

  - [Reverse-Delete, Best FS variant](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/mst/ReverseDeleteMST_BestFS.java)

  - [Reverse-Delete, Hill Climbing variant](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/mst/ReverseDeleteMST_HillClimbing.java)

[[/images/gen/maze_40x25_ReverseDeleteMST.gif|]]

### Uniform Spanning Tree:

#### [Aldous-Broder](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/ust/AldousBroderUST.java)

[[/images/gen/maze_8x8_AldousBroderUST.gif|]]

#### [Houston](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/ust/AldousBroderWilsonUST.java)

#### [Wilson's algorithm](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/ust) (16 different variants)

[[/images/gen/maze_80x60_WilsonUSTRandomCell.gif|]]

[[/images/gen/maze_80x60_WilsonUSTCollapsingCircle.gif|]]

[[/images/gen/maze_80x60_WilsonUSTRecursiveCrosses.gif|]]

### Other algorithms:

#### [Binary Tree, top-to-bottom](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/BinaryTree.java)

[[/images/gen/maze_80x60_BinaryTree.gif|]]

#### [Binary Tree, random](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/BinaryTreeRandom.java)

[[/images/gen/maze_80x60_BinaryTreeRandom.gif|]]

#### [Eller's algorithm](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/Eller.java)

[[/images/gen/maze_80x60_Eller.gif|]]

#### [Armin's algorithm](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/Armin.java) (like Eller's but growing the maze inside-out)

[[/images/gen/maze_80x60_EllerInsideOut.gif|]]

#### [Sidewinder](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/Sidewinder.java)

[[/images/gen/maze_80x60_Sidewinder.gif|]]

#### [Hunt-And-Kill, top-to-bottom](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/HuntAndKill.java)

[[/images/gen/maze_80x60_HuntAndKill.gif|]]

#### [Hunt-And-Kill, random](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/HuntAndKillRandom.java)

[[/images/gen/maze_80x60_HuntAndKillRandom.gif|]]

#### [Recursive division](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/RecursiveDivision.java)

[[/images/gen/maze_80x60_RecursiveDivision.gif|]]

### Path finding algorithms:
The [graph](https://github.com/armin-reichert/graph) library contains the following path finder implementations:
- [Breadth-First-Search](https://github.com/armin-reichert/graph/tree/master/graph-search/src/main/java/de/amr/graph/pathfinder/impl/BreadthFirstSearch.java)
- [Depth-First-Search](https://github.com/armin-reichert/graph/tree/master/graph-search/src/main/java/de/amr/graph/pathfinder/impl/DepthFirstSearch.java)
- [(Greedy) Best-First-Search](https://github.com/armin-reichert/graph/tree/master/graph-search/src/main/java/de/amr/graph/pathfinder/impl/BestFirstSearch.java)
- [Hill Climbing](https://github.com/armin-reichert/graph/tree/master/graph-search/src/main/java/de/amr/graph/pathfinder/impl/HillClimbingSearch.java)
- [A* Search](https://github.com/armin-reichert/graph/tree/master/graph-search/src/main/java/de/amr/graph/pathfinder/impl/AStarSearch.java)
- [Uniform-Cost Search (Dijkstra)](https://github.com/armin-reichert/graph/tree/master/graph-search/src/main/java/de/amr/graph/pathfinder/impl/DijkstraSearch.java).

The "informed" path finders can be used with arbitrary heuristics, for example Euclidean, Manhattan and Chebyshev distance to target.
