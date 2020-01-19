# Edge class represents an edge from one vertex to another.
The class implements the interface edge_data.

* notice: Edges are automatically created while given two vertices
## Edge class field:

int _src - keeps the key of the source vertex.
int _dest - keeps the key of the destination vertex.
double _weight - keeps the weight of the edge.
String _info - keeps a string for algorithms implementation.
int _tag - keeps an int for algorithms implementation.


### constructors of Edge class:


1) Edges(int srcVertex,int destVerex,double weight) - creates edge from int Source to int destination and input weight.
2) Edges(int srcVertex,int destVerex,double weight,int tag) - creates edge from int source to int destination and input weight and tag.
3) Edges(edges other) - it's a copy constructor for other edges.
4) Edges() - creates empty edge, default constructor.

	
### Edge class methods :

* getSrc() - returns the key of source vertex.
* getDest() - returns the key of destination vertex.
* getWeight() - returns the Weight of the edge.
* getInfo() - returns the info of the edge.
* setInfo(String s) - sets the input string in the info.
* getTag() - returns the tag of the edge.
* setTag(int t) - sets the input tag.

![edge](https://media.geeksforgeeks.org/wp-content/uploads/kargest-subset-of-graph-vertices-with-edges-of-2-or-more-colors-2.png)