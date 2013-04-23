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
* **mrca**:
* **nested_mrca**:
If the node has taxonomy associated with it, it will have the properties
* **name**: 
* **uniqname**: 
* **tax_rank**: 
* **tax_source**: 
* **tax_sourceid**: 
* **tax_parent_uid**: 
* **tax_uid**: 
* **tax_sourcepid**: 


## Relationship types and properties of relationships
* **MRCACHILDOF**: the standard relationship in the graph that is used for traversing. There will only be one of these between two nodes. They have no relationship to the source trees that are input and are just used for easy traversing. The start node is the child and the end node is the parent. There are no properties for these relationships currently.
* **TAXCHILDOF**: the standard relationship for connecting nodes with names. The start node is the child and the end node is the parent. Has the properties
    * **source**: the name of the taxonomy source (usually "ottol")
    * **childid**: the uid of the original child as ingest from the source
    * **parentid**: the uid of the original parent as ingest from the source
* **SYNONYMOF**: the relationship for connecting synonyms (if there are any) of a node to the node.
* **STREECHILDOF**: the relationship connecting nodes that are the result of source tree ingest. There can be many of these connecting two nodes if there are nodes that are seen in many source trees. The start node is the child and the end node is the parent. These have the properties
    * **branch_length**: branch lengths as read from the original source trees.
    * **licas**: the reference to the least inclusive common ancestor nodes. There can be at least 1 and as many as there are ambiguous mappings.
    * **exclusive_mrca**: the list of the mrcas that are exclusive to this node
    * **root_exclusive_mrca**: the list of the taxa (with the list being the original mapping to the Long ids of the nodes in the graph) **NOTE** this is currently the same as the metadata node original_taxa_map and can be deleted once the references are corrected in the code
    * **source**: the name of the source from which this relationship came
    * **inclusive_relids**: the list of streechildof relationships that are involved with this mapping.  
* **SYNTHCHILDOF**: the relationship created from synthesis analysis. The start node is the child and the end node is the parent.
    * **name**: name for the synthesis stored tree
* **METADATAFOR**: the relationship pointing from metadata node to the root node(s). It currently has no additional properties.

## Indices
### Node indices
* **sourceMetaNodes**:
* **graphNamedNodes**:
* **synTaxUIDNodes**:
* **sourceRootNodes**:
* **graphTaxNewNodes**:
* **graphNamedNodesSyns**:
* **graphTaxUIDNodes**:

### Relationship indices
* **sourceRels**: 

# Jade objects
There are objects that are present in the jade package. 