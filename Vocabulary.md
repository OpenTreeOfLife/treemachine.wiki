# Neo4j objects
There are objects that are specific to the neo4j implementation.

## Node "types" and properties
While there aren't node type specifications in neo4j, in our implementation we use nodes in a number of ways.
### Database root node
There is a node with id 0 that contains metadata about the graph as a whole. It contains the properties
* newTaxUIDCurIter : it will only contain this property if names have been added to the taxonomy in the graph

### Metadata node
For each of the source trees loaded in the graph there will be a metadata node. This node stores information about the source tree and points to the root(s) of the source tree in the graph. They have the properties
* **newick**: the newick string that was originally imported for the file
* **source**: the name of the source that was added
* **original_taxa_map**: the list of the taxa (with the list being the original mapping to the Long ids of the nodes in the graph)
* and study specific nexson fields (see this [reference](https://docs.google.com/spreadsheet/ccc?key=0ArYBkaCSQjOwdDE0MXlKMktvRFR1dllrTXQxQTY5V0E#gid=0) for that information)

### Default node
These are the typical nodes in the graph. They have the properties

## Relationship types and properties of relationships

## Indices

# Jade objects
There are objects that are present in the jade package. 