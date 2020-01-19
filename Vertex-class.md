# Vertex class represents a node in our directed graph,
The class implements the interface node_data.

## Vertex class field:

int _key - the identifier of each node.
Point3D _location - using Point3D object to represent the location of the node.
double _weight - the weight of the node.
String _info - for algorithms implementation.
int _tag - for algorithms implementation


 ### constructors of Vertex class:

1)  Vertex (int key) - builds a vertex with the key, rest of the parameters are empty.
2)  Vertex (int key,Point3D location) - builds a vertex with the unique int key and fixed the input Point3D location.
3)  Vertex (int key,Point3D location,double weight) - builds a vertex with the unique int key, fixed the input Point3D location and the weight (double type).
4)  Vertex (int key,Point3D location,double weight,int tag) - builds a vertex with the unique int key, fixed the input Point3D location and the weight and tag.

5) Vertex (vertex other)- it's a copy constructor for vertex.

6) Vertex (node_data other) - it's a copy constructor for node_data.
7) Vertex () - creates empty edge, default constructor.
 
### Vertex class methods:

* getKey() - returns key of the vertex.
* getLocation() - return location as Point3D object.
* setLocation(Point3D p) - sets the input location.
* getWeight() - returns the weight of the vertex.
* setWeight(double w) - sets the input weight.
* getInfo() - returns the info of the vertex.
* setInfo(String s) - sets the input info.
* getTag() - returns the tag of the vertex.
* setTag(int t) - sets the input tag.
![vertex](https://qph.fs.quoracdn.net/main-qimg-9ae58d4889caaeb809f2bfbf812b624a.webp)