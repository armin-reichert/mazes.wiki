This project provides Java implementations of more than 35 algorithms for generating so called "perfect mazes" (which are just spanning trees of undirected graphs).

[[/images/mazedemoapp.png|Maze Demo App]]

On the web, many maze generation implementations in all possible programming languages can be found. The popularity of these algorithms probably comes from the fact that mazes and their creation processes are visually appealing and not really difficult to implement. The most popular algorithm seems to be "recursive backtracking" which is random depth-first traversal of a graph. 

On the other hand, there are only a few websites where the whole spectrum of maze creation algorithms is investigated. One prominent example is [this blog](http://weblog.jamisbuck.org/2011/2/7/maze-generation-algorithm-recap) where Jamis Buck presents the most popular maze algorithms together with Ruby/Javascript implementations. Reading his blog led myself to investigate this topic too.

Initially, I just intended to implement some of these algorithms to learn about the (then) new Java features (streams, lambda expressions). I also wanted to implement the needed data structures (graph, grid graph, union-find, ...) not just in an "ad-hoc" fashion. The maze algorithm implementations should become pure *graph algorithms* without any UI or animation related parts. The underlying algorithm, for example a minimum-spanning tree algorithm, should remain recognizable in the maze generator code. Avoiding dependencies to UI frameworks should help in making the code more reusable. For example, the animated GIF images below have been created using a grid graph observer which takes snapshots of the maze while being created. 

In the end, all the algorithms presented in Jamis Buck's blog and even some new algorithms got implemented. 

One new algorithm is a modification of Eller's algorithm that in contrast to the original doesn't generate the maze row-wise but from the center of the grid towards the outer borders. The resulting maze however is heavily biased. 

Other new algorithms are variations of [David B. Wilson's](http://dbwilson.com/) uniform spanning tree algorithm. They result from the different possibilities for selecting the random walk start cells. Because the order in which the random walk start cells are selected is arbitrary, there are lots of interesting choices: For example, one can start the random walks in the order defined by a space-filling curve like [Hilbert](https://github.com/armin-reichert/graph/tree/master/graph-grid/src/main/java/de/amr/graph/grid/curves/HilbertCurve.java), [Peano](https://github.com/armin-reichert/graph/tree/master/graph-grid/src/main/java/de/amr/graph/grid/curves/PeanoCurve.java) or [Moore](https://github.com/armin-reichert/graph/tree/master/graph-grid/src/main/java/de/amr/graph/grid/curves/MooreLCurve.java) curves. 

You can also use any other interesting pattern for filling a grid. In any case you'll get a visually appealing maze creation process.

The companion repository [graph-search](https://github.com/armin-reichert/graph-search) contains a number of path finding algorithms for "solving" the generated mazes: 

* Breadth-First Search 
* Depth-First Search
* Greedy Best-First Search
* Hill Climbing DFS
* A*
* Uniform-Cost Search (Dijkstra).
* Bidirectional BFS, Dijkstra, A*

The included [demo application](https://github.com/armin-reichert/mazes-demos/releases/) demonstrates all implemented maze generators and path finders. Using a control panel you can interactively select the generation algorithm, path finder, grid resolution and rendering style ("walls", "passages").

Maze generators are sometimes separated into "wall builders" and "passage carvers". I prefer the graph theoretic view of removing ("building walls") and adding edges ("carving a passage"). Interpreting a vertex as a "room" and a missing edge as a "wall" is just a matter of drawing the graph:

<details>
<summary>Click to show picture</summary>
[[/images/fluent-passage-width-maze.png|Fluent passage width maze]]
</details>

To achieve the mentioned goals, I implemented
- an API for [graph](https://github.com/armin-reichert/graph/tree/master/graph-core/src/main/java/de/amr/graph/core/api/Graph.java) and [2D-grid](https://github.com/armin-reichert/graph/tree/master/graph-grid/src/main/java/de/amr/graph/grid/api/GridGraph2D.java) data structures 
- a space-efficient implementation of a [2D-grid](https://github.com/armin-reichert/graph/tree/master/graph-grid/src/main/java/de/amr/graph/grid/impl/GridGraph.java) with ability to store cell and edge content
- a publish-subscribe mechanism for observing graph/grid operations and different path finding algorithms.

This is the maze generator derived from Kruskal's minimum spanning tree algorithm:

```java
public void createMaze(int x, int y) {
	var forest = new Partition<>();
	var fullGrid = fullGrid(grid.numCols(), grid.numRows(), grid.getTopology(), UNVISITED, 0);
	permute(fullGrid.edges()).forEach(edge -> {
		int u = edge.either(), v = edge.other();
		if (forest.union(u, v)) {
			grid.addEdge(u, v);
			grid.set(u, COMPLETED); // only for visualization
			grid.set(v, COMPLETED); // only for visualization
		}
	});
}
```
Anybody familiar with the Kruskal algorithm will immediately recognize it in this code. The difference is that in the maze generator the edges of a (full) grid are selected in random  order where the original MST algorithm greedily selects the minimum cost edge in each step.

Implemented maze generation algorithms:

### Graph Traversal:

#### [Random Breadth-First-Search](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/traversal/RandomBFS.java)

<details>
<summary>Click to show picture</summary>
[[/images/gen/maze_80x60_RandomBFS.gif|Random BFS]]
</details>

#### [Random Depth-First-Search, iterative](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/traversal/IterativeDFS.java)

<details>
<summary>Click to show picture</summary>
[[/images/gen/maze_80x60_IterativeDFS.gif|]]
</details>

#### [Random Depth-First-Search, recursive](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/traversal/RecursiveDFS.java)

<details>
<summary>Click to show picture</summary>
[[/images/gen/maze_40x30_RecursiveDFS.gif|]]
</details>

#### [Growing tree](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/traversal/GrowingTree.java)

[Growing tree (always first vertex selected)](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/traversal/GrowingTreeAlwaysFirst.java)

<details>
<summary>Click to show picture</summary>
[[/images/gen/maze_80x60_GrowingTreeAlwaysFirst.gif|]]
</details>

[Growing tree (always last vertex selected)](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/traversal/GrowingTreeAlwaysLast.java)

<details>
<summary>Click to show picture</summary>
[[/images/gen/maze_80x60_GrowingTreeAlwaysLast.gif|]]
</details>

[Growing tree (always random vertex selected)](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/traversal/GrowingTreeAlwaysRandom.java)

<details>
<summary>Click to show picture</summary>
[[/images/gen/maze_80x60_GrowingTreeAlwaysRandom.gif|]]
</details>

[Growing tree (last or random vertex selected)](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/traversal/GrowingTreeLastOrRandom.java)

<details>
<summary>Click to show picture</summary>
[[/images/gen/maze_80x60_GrowingTreeLastOrRandom.gif|]]
</details>

### Minimum Spanning Tree Algorithms:

#### [Boruvka](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/mst/BoruvkaMST.java)

<details>
<summary>Click to show picture</summary>
[[/images/gen/maze_80x60_BoruvkaMST.gif|]]
</details>

#### [Kruskal](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/mst/KruskalMST.java)

<details>
<summary>Click to show picture</summary>
[[/images/gen/maze_80x60_KruskalMST.gif|]]
</details>

#### [Prim](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/mst/PrimMST.java)

<details>
<summary>Click to show picture</summary>
[[/images/gen/maze_80x60_PrimMST.gif|]]
</details>

#### [Reverse-Delete, base algorithm](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/mst/ReverseDeleteMST.java)

Different variants are implemented using different path finder implementations for checking if two vertices are connected.

<details>
<summary>Click to show picture</summary>
[[/images/gen/maze_40x25_ReverseDeleteMST.gif|]]
</details>

### Uniform Spanning Tree:

#### [Aldous-Broder](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/ust/AldousBroderUST.java)

<details>
<summary>Click to show picture</summary>
[[/images/gen/maze_8x8_AldousBroderUST.gif|]]
</details>

#### [Houston](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/ust/AldousBroderWilsonUST.java) (A hybrid of Aldous-Broder and Wilson's)

#### [Wilson's algorithm](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/ust) (16 different variants)

<details>
<summary>Click to show picture</summary>
[[/images/gen/maze_80x60_WilsonUSTRandomCell.gif|]]
</details>

<details>
<summary>Click to show picture</summary>
[[/images/gen/maze_80x60_WilsonUSTCollapsingCircle.gif|]]
</details>

<details>
<summary>Click to show picture</summary>
[[/images/gen/maze_80x60_WilsonUSTRecursiveCrosses.gif|]]
</details>

### Other algorithms:

#### [Binary Tree, top-to-bottom](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/others/BinaryTree.java)

<details>
<summary>Click to show picture</summary>
[[/images/gen/maze_80x60_BinaryTree.gif|]]
</details>

#### [Binary Tree, random](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/others/BinaryTreeRandom.java)

<details>
<summary>Click to show picture</summary>
[[/images/gen/maze_80x60_BinaryTreeRandom.gif|]]
</details>

#### [Eller's algorithm](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/others/Eller.java)

<details>
<summary>Click to show picture</summary>
[[/images/gen/maze_80x60_Eller.gif|]]
</details>

#### [Armin's algorithm](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/others/Armin.java) (like Eller's but growing the maze inside-out)

<details>
<summary>Click to show picture</summary>
[[/images/gen/maze_80x60_EllerInsideOut.gif|]]
</details>

#### [Sidewinder](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/others/Sidewinder.java)

<details>
<summary>Click to show picture</summary>
[[/images/gen/maze_80x60_Sidewinder.gif|]]
</details>

#### [Hunt-And-Kill, top-to-bottom](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/others/HuntAndKill.java)

<details>
<summary>Click to show picture</summary>
[[/images/gen/maze_80x60_HuntAndKill.gif|]]
</details>

#### [Hunt-And-Kill, random](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/others/HuntAndKillRandom.java)

<details>
<summary>Click to show picture</summary>
[[/images/gen/maze_80x60_HuntAndKillRandom.gif|]]
</details>

#### [Recursive division](https://github.com/armin-reichert/mazes/blob/master/mazes-algorithms/src/main/java/de/amr/maze/alg/others/RecursiveDivision.java)

<details>
<summary>Click to show picture</summary>
[[/images/gen/maze_80x60_RecursiveDivision.gif|]]
</details>

### Path finding algorithms:
The [graph-search](https://github.com/armin-reichert/graph-search) library contains (among others) the following path finder implementations:
- [Breadth-First-Search](https://github.com/armin-reichert/graph-search/tree/master/graph-search/src/main/java/de/amr/graph/pathfinder/impl/BreadthFirstSearch.java)
- [Depth-First-Search](https://github.com/armin-reichert/graph-search/tree/master/graph-search/src/main/java/de/amr/graph/pathfinder/impl/DepthFirstSearch.java)
- [(Greedy) Best-First-Search](https://github.com/armin-reichert/graph-search/tree/master/graph-search/src/main/java/de/amr/graph/pathfinder/impl/BestFirstSearch.java)
- [Hill Climbing](https://github.com/armin-reichert/graph-search/tree/master/graph-search/src/main/java/de/amr/graph/pathfinder/impl/HillClimbingSearch.java)
- [A* Search](https://github.com/armin-reichert/graph-search/tree/master/graph-search/src/main/java/de/amr/graph/pathfinder/impl/AStarSearch.java)
- [Uniform-Cost Search (Dijkstra)](https://github.com/armin-reichert/graph-search/tree/master/graph-search/src/main/java/de/amr/graph/pathfinder/impl/DijkstraSearch.java).

The "informed" path finders can be used with arbitrary heuristics, for example Euclidean, Manhattan and Chebyshev distance to target.
