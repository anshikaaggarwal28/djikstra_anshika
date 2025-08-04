This project is a simple C program that finds the shortest path from one node to all other nodes in a graph using Dijkstra’s algorithm. It works for graphs where the distance (or weight) between nodes is not negative. The graph can be entered either through the terminal or by using a file (like a CSV spreadsheet).

The main part of the program is the dijkstra() function. It starts from the source node and finds the shortest path to every other node. It does this by always choosing the nearest unvisited node and updating the distances to its neighbors. It keeps doing this until all nodes are visited.

The program also has helpful features. It can read graph data from a file and even create a visual drawing of the graph using Graphviz, so you can see the shortest path as a picture.

Overall, the project is great for beginners who want to learn how Dijkstra’s algorithm works in C, and it’s easy to use with both manual and file inputs.
