![CF](http://i.imgur.com/7v5ASc8.png) 401 Advanced Javascript  
=============================================================  
Written 5/3/2018  
  
## Graph terms
* Vertex - Node with  0 or more adjacent vertices
* edge - Connection between 2 nodes
* neighbor - adjacent nodes
* degree - number of edges connected to the vertex
## Directed vs undirectiod
* undirected
  * doesn't move in a direction
  * ex
  * Vertices/Nodes = {a,b,c,d,e,f}
  * Edges = {(a,c),(a,d),(b,c),(b,f),(c,e),(d,e),(e,f)}
a-----c------b  
|     |      |  
|     |      |  
d-----e------f  
  
* Directed Graph
  * doesn't move in a direction
  * ex
  * Vertices/Nodes = {a,b,c,d,e,f}
  * Edges = {(a,c),(b,c),(b,f),(c,e),(d,a),(d,e)(e,c)(e,f)}
a---->c<------b  
^   /\ ||    ||  
|   || \/    \/  
d-----e------ f  
  
* Complete graph - every node is connected to each other
* connected - every node has at least one edge
* disconnected - vertecies might not have edges
* acyclic - nodes can be visited more than once when traversed & not circular
* cyclic - begins and ends at the same node
* agency matrix maps connections - 0 with arrays that arent connected and 1 with those that are
* agency list - linked list that has for each node a linked list with its connections
* weighted graph - edges have numbers assigned to it

