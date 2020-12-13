Welcome to the simple_graph wiki!
# Usage

## import Graph

```python
from simple_graph import Graph
```

## Create a graph
There are multiple ways to create a graph, the easiest one is to create an empty graph.

```python
G = Graph()
```

You can also create a graph from a list of edges.

```python
G = Graph([(1, 2), (2, 3), (1, 3)])
```

Another way is to create a graph from a neighbor dict. A neighor dict records the neighbors of each node.

```python
G = Graph({1: [2, 3], 2: [3]})
```

If you want to create a directed graph, you can set the undirected = False

```python
G = Graph({1: [2, 3], 2: [3]}, undirected = False)
```

## load a graph from a file

You can also load a graph from a file.

Consider there is a file test.txt
```csv
1,2
2,3
1,3
```
You can load it into a graph.

```python
G.load('test.txt')
```

## print out a graph

Sometimes you may want to print out a graph to do some debug job. Using simple_graph, you can easily print out a graph.
```python
print(G)
```
The output will be
```shell
{'V': ['1', '2', '3'], 'E': [('1', '2'), ('1', '3'), ('2', '3')]}
```
You can easily find out the vertices and edges in your graph.

## Add/remove/check a vertex

When you want to add a vertex, you can use __add_vertex__ method.

```python
G.add_vertex('4')
```
check the new graph now.

```shell
{'V': ['1', '2', '3', '4'], 'E': [('1', '2'), ('1', '3'), ('2', '3')]}
```

You can also remove a vertex by calling __remove_vertex__ method.

```python
G.remove_vertex('1')
```
Now check the graph again.

```shell
{'V': ['2', '3', '4'], 'E': [('2', '3')]}
```

You can find not just the vertex '1' is removed from the graph, but also the edges related to vertex '1'.

We can check a vertex by calling __has_vertex__ method.

```python
G.has_vertex('2')
```

It will return True.

## Add/remove/check an edge

When you want to add an edge, you can use __add_edge__ method.
```python
G.add_edge('2', '4')
```

Now check the new graph, you will find the new edge ('2', '4') has been added to the graph.
```shell
{'V': ['2', '3', '4'], 'E': [('2', '3'), ('2', '4')]}
```

When you want to remove an edge, call __remove_edge__ method.
```python
G.remove_edge('2', '4')
```
Now check the new graph

```shell
{'V': ['2', '3', '4'], 'E': [('2', '3')]}
```

We can check if an edge in the graph by calling __has_edge__ method.

```python
G.has_edge('2', '3')
```
The answer is True

## find neighbors

Sometimes, we want to find out which vertices have connection with a vertex. We can use __neighbors__ methods.

```python
G.neighbors('2')
``` 
In current situation, only '3' is the neighbor of vertex '2'.

let us add more edges.

```python
G.add_edge('2', '4')
G.add_edge('2', '5')
```
Now check it again.

```python
G.neighbors('2')
``` 

You will find ['3', '4', '5'] are the neighbors of vertex '2'. Notice that vertex '5' doesn't exist in the graph before, __add_edge__ method can automatically add a vertex if it doesn't exist.

## Find isolated vertices

We can find isolated vertices by calling __find_isolated_vertices__ method.
```python
G.find_isolated_vertices('3')
```
You can find that there are no isolated vertices.

Now let us create an isolated vertex by remove the edge ('2', '5')
```python
G.remove_edge('2', '5')
```
Now check it again.

```python
G.find_isolated_vertices()
```
You will find '5' is an isolated vertex.

## find path
It is quite common question in graph to find out a path from a vertex to another. You can do that by call __find_path__ mehtod.

```python
G = Graph({ 
   "a" : ["d", "f"],
   "b" : ["c"],
   "c" : ["b", "c", "d", "e"],
   "d" : ["a", "c"],
   "e" : ["c"],
   "f" : ["d"]
})
G.find_path('a', 'b')
```

You will get ['a', 'd', 'c', 'b'] as the result.

You can also find all the path by calling __find_all_paths__ method.
```python
G.find_all_paths('a', 'b')
```
You will get [['a', 'd', 'c', 'b'], ['a', 'f', 'd', 'c', 'b']] as result.

## degree / density / diameter

Degree, density and diameter are common statistics for a graph.

We can call __degree__, __density__ and __diameter__ methods to get those information.

```python
print(G.degree('c'))
print(G.density())
print(G.diameter())
```
The result will be 

```shell
5
0.3888888888888889
3
```