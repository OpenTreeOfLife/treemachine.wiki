Here in lies a description of a simple algorithm for constructing synthetic trees based on ranks using bipartitions. 

##Extractions of bipartitions
For each rooted tree for analysis, extract bipartitions.

For the trees 
((a,b),c);
((a,d),c);
((a,c),d);
((a,c),b);

We get (ignore the first part, that is just output from my scripts). The second column is the biparition id. I will use that below
test.tre 0  a,b c
test.tre 1  a,d c
test.tre 2  a,c d
test.tre 3  a,c b

##Bipartition comparisons
For each of the bipartitions, conduct an all by all comparison recording the conflicts between each bipartition.

For the above set, we get these conflicts (they are symmetrical)
a,b c conflicts with  a,c b
a,d c conflicts with  a,d c

##Resolve conflicts
Start with a set of all biparitions. We will remove conflicting biparitions in order of rank. Assume we have a ranking of the sources and we have a hash of the bipartition (id) and the set of bipartitions to which this conflicts. 
While this hash has members, proceed to the next conflicting set in order of rank. Remove from the treeset all of the conflicting biparitions. Remove from the hash the conflicting set (both the focal bipartition and those that were found in conflict). When no more sets remain, all bipartitions in the treeset will be compatible and can construct a tree. 

##Complete aside
In the output, I abbreviate consider the bipartitions with 0,1,and 2s. So 1100 would be a bipartition with the first two taxa as part of a clade. So for example, with name order a,b,c,d, 1100 would be created from any of these trees (((a,b),c),d) or ((a,b),(c,d)) or ((a,b),c,d) and 1010 would be with (a,c) in a clade together. I will use 2 to mean that the taxon was not present in the tree. So 1210 would be ((a,c),d) and the taxon b was not present in that tree.