Proposed API for Di/Multi/Graph
 
Mutating Methods:
-----------------

- add_node/add_nodes_from
- add_edge/add_edges_from
- add_weighted_edges
- remove_node/remove_nodes_from
- remove_edge/remove_edges_from
- clear

Reporting Objects:
------------------

- ```G.graph``` : dict of graph attribute key/values
- ```G.node``` : dict of node attribute dicts pointed to by node  
- ```G.adj``` : dict of neighbor dicts of edge data dicts. Only the inner edge datadicts are mutable.
- ```G.succ``` : same as ```adj``` but successors for DiGraph
- ```G.pred``` : same as ```adj``` but predecessors for DiGraph

Reporting Views:
----------------

- ```G.name```  : property linked to G.graph['name']
- ```G.nodes``` : NodeView [set-like and dict-like interface to node information]
    - ```__iter__``` over nodes, 
    - ```__contains__```, 
    - ```__len__```, 
    - Set operations ```&, ^, |, -```, 
    - ```__getitem__``` provides nodedatadict, 
    - ```.keys(), .values(), .items(), .data(), .get()```, ```data``` is like ```__call__``` 
    - ```__call__``` returns **NodeDataView** : Data controlled by arguments ```data``` and ```default```. 
        If ```data``` is True, full datadict; if ```data``` is string-like, data is the indicated attribute's value or 
        ```default``` if not present.
        - ```__len__```
        - ```__iter__``` over node-data pairs
        - ```__contains__``` node membership **OR** (node, data) 2-tuple membership check
        - ```__getitem__``` get data for node
        - ```__call__``` returns another NodeDataView

- ```G.degree``` : DegreeView [Iterable lookup view of Degree Info. Weighted Degree using Edge Attribute prescribed by  ```weight``` argument as a string. If ```nbunch``` argument present limit iteration to nodes in ```nbunch```]
    - ```__iter__``` over ```(node, degree)``` pairs for nodes in ```nbunch```
    - ```__len__``` number of nodes
    - ```__getitem__``` degree for given node

- ```G.edges``` : EdgeView [set-like and dict-like interface for Edge Info]
    - ```__iter__``` over edge tuples. 2-tuples for graph/digraph; 3-tuples ```(u, v, key)``` for multigraphs
    - ```__contains__``` check 2-tuples/3-tuples for membership
    - Set operations ```&, ^, |, -```
    - ```__getitem__``` return edge datadict for given 2-tuple/3-tuple
    - ```__len__``` number of edges
    - ```__call__``` returns **EdgeDataView** : Data controlled by arguments ```data``` and ```default```. 
        If ```data is True```, full datadict; if ```data is False```, no data; if ```data``` is string-like, data is the indicated attribute's value or 
        ```default``` if not present.  Argument ```nbunch``` limits edges to those incident to nodes in nbunch.
        - ```__iter__``` over edge data tuples: possibly ```(u, v, key, data)```. ```key``` only for multigraph when 
            argument ```keys is True```, ```data``` controlled by the ```data``` argument as described above.
        - ```__contains__``` checks tuples ```(u, v, key, data)``` (or shorter see above) for membership.

Reporting Methods:
------------------

- ```G.neighbors(n)``` iterator over neighbors. Largely deprecated via ```G.adj[n]```. ```successors/predecessors``` are similar for DiGraph
- ```G.get_edge_data(u,v)``` Return the edge datadict for an edge tuple. Largely deprecated by ```G.edges[u, v]``` and ```G.adj[u][v]```.
- ```G.adjacency_iter()``` iterator over (node, neighbors-dict) pairs. Largely deprecated by ```G.adj.items()```
- ```G.has_node(n)``` membership check for Nodes. Largely deprecated by ```node in G```, or ```node in G.nodes```
- ```G.has_edge(u, v)``` membership check for edge tuples. Largely deprecated by ```(u, v) in G.edges```
- ```G.number_of_nodes/order()``` Largely deprecated by ```len(G.nodes)```
- ```G.number of edges()``` with no arguments same as ```len(G.edges)```, with arguments ```u, v``` return how many edges between those two nodes.
- G.copy
- G.to_(un)directed
- G.subgraph
- G.nodes_with_selfloops
- G.selfloop_edges
- G.number_of_selfloops

Helper Functions/Filters:

- ```G.nbunch_iter``` return an iterator over nodes in both ```nbunch``` and ```G```.

For Directed Graphs we also have in/out_neighbors, in/out_edges, in/out_degree.
Neighbors and edges are out_neighbors and out_edges. Degree is the sum of in_degree and out_degree.
