# Maximum Weight of Input Tree Edges Displayed
 
 
 [This iteb_support_theorem](https://github.com/OpenTreeOfLife/treemachine/blob/nonsense-1/nonsense/iteb_support_theorem.md) describes an ITEB score that is calculated for any **edge** in an output supertree given a set of input trees.

Here we describe a score for the entire supertree given a set of inputs.

## Notation
(same as that used on the [iteb_support_theorem](https://github.com/OpenTreeOfLife/treemachine/blob/nonsense-1/nonsense/iteb_support_theorem.md) page. Although here we'll try to use `n` and `N` for nodes in input and the supertree respectively. `v` and `V` look too similar).
 
  * `t` will be a input tree.
  * `L(t)` is the label set of the tree `t`
  * `L(t, n)` for a node `n` will be the label set of the subtree of `t` that descends from `n`
  * `L(N)` for a node `N` in the TAG will be the labels under this node in the TAG - the union of labels sets
      for all of the child nodes of `n` (each leaf node of the TAG is assigned single label)
  * `out(t, v)` is defined to be `L(t) - L(t, n)` . This the outgroup of node `n` with respect to the label set of `t`

## CSITED
