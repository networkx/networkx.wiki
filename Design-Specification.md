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

- graph
- node
- adj
- succ
- pred

Reporting Views:
----------------

- name  : property linked to G.graph['name']
- nodes : NodeView [set-like and dict-like interface to node information]
    - ```__iter__``` over nodes, 
    - ```__contains__```, 
    - ```__len__```, 
    - Set operations ```&, ^, |, -```, 
    - ```__getitem__``` provides nodedatadict, 
    - ```.keys(), .values(), .items(), .get()```, 
    - ```__call__``` returns **NodeDataView** : Data controlled by arguments ```data``` and ```default```. 
        If ```data``` is True, full datadict; if ```data``` is string-like, data is the indicated attribute's value or 
        ```default``` if not present.
        - ```__len__```
        - ```__iter__``` over node-data pairs
        - ```__contains__``` node membership **OR** (node, data) 2-tuple membership check
        - ```__getitem__``` get data for node
        - ```__call__``` returns another NodeDataView

- degree : DegreeView [Iterable lookup view of Degree Info. Weighted Degree using Edge Attribute prescribed by  ```weight``` argument as a string. If ```nbunch``` argument present limit iteration to nodes in ```nbunch```]
    - ```__iter__``` over ```(node, degree)``` pairs for nodes in ```nbunch```
    - ```__len__``` number of nodes
    - ```__getitem__``` degree for given node

- edges : EdgeView [set-like and dict-like interface for Edge Info]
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

- ```neighbors(n)``` iterator over neighbors. Largely deprecated via ```G.adj[n]```. ```successors/predecessors``` are similar for DiGraph
- ```get_edge_data``` Return the edge data for an edge tuple. Largely deprecated by ```G.edges[u, v].get(data, default)``` 
- ```adjacency_iter``` iterator over (node, neighbors-dict) pairs. Largely deprecated by ```G.adj.items()```
- ```has_node``` membership check for Nodes. Largely deprecated by ```node in G```, or ```node in G.nodes```
- ```has_edge``` membership check for edge tuples. Largely deprecated by ```(u, v) in G.edges```
- ```number_of_nodes/order``` Largely deprecated by ```len(G.nodes)```
- ```number of edges``` with no arguments same as ```len(G.edges)```, with arguments ```u, v``` return how many edges between those two nodes.
- copy
- to_(un)directed
- subgraph
- nodes_with_selfloops
- selfloop_edges
- number_of_selfloops

Helper Functions/Filters:

- nbunch_iter


- nodes() - iterator over nodes
 - neighbors(n, data=False, default=None, combine_multiedges=None) - iterator over neighbors of n.
    - If data is True: iterator over (nbr, eattr_dict)
    - if data not in (False,True): iterator over (nbr, eattr_dict[data])
    - MultiGraph
        - If data is True: combine all edges between neighbors using 
          combine_multiedges(keydict.values())
        - If data is not in (False,True): combine all edges between neighbors using 
          combine_multiedges(dd[data] for dd in keydict.values()) 
 - degree(nbunch=None, weight=None) - iterator over (n, deg(n))
    - if nbunch is not None: only iterate over nodes in nbunch… single node->single value
    - if weight is not None: deg(n) is sum of weights on edges instead of number of edges
 - edges(nbunch=None, data=False, keys=None, default=None) - iterator of 2-tuples (undirected only once)
    - if nbunch is not None: iterator of edges from nodes in nbunch (undirected only once)
    - if data is True: iterator of edge info (n,nbr,eattr_dict)
    - if data not in (False,True): 3-tuple (n,nbr,eattr_dict.get(data,default))
    - MultiGraph
      - if data/key is True/None: iterator of edge info (n,nbr,keydict)
      - if data/key is False/True: iterator of 3-tuple edge (n,nbr,key)
      - if data/key is True/True: iterator of 4-tuple edge (n,nbr,key,eattr_dict)
      - if data not in (True,None): 4-tuple (n,nbr,key,eattr[data])
 - get_edge_data(u, v, data=None, key=None) eattr_dict for edge between u,v
    - if data is not None: eattr[data] for edge between u,v
    - MultiGraph 
      - if key is None, return eattr_keydict, otherwise look at edge u,v,key
 - adjacency_iter(data=None) - iterator of (n, {nbr:eattr, ...})
    - if data is not None: eattr replaced by eattr[data]
For Directed Graphs we also have in/out_neighbors, in/out_edges, in/out_degree.
Neighbors and edges are out_neighbors and out_edges. Degree is the sum of in_degree and out_degree.
