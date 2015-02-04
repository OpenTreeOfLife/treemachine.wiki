# Maximum Weight of Input Tree Nodes Displayed
 
 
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
  * `E(t)` is the set of edges in tree `t`
  * `I` is the set of input trees

## CSITED
### definition of "display"
We say a rooted supertree `T`, to displays and `n → n'` from an input tree `t` if and only if there exists an edge `N → N'` in the supertree for which:
   * iteb1: `L(N) ∩ L(t) = L(t, n)`

*Note* this is only the first condition required for the statement that tree `t` supports edge `N → N'` *sensu* ITEB support.
It is possible for a supertree to display an edge `n → n'`, while that edge does not support any edge in the supertree.
This occurs there is a case of a node, `N`, and its parent, `N'` in the supertree both having the property that `L(N) ∩ L(t) = L(N') ∩ L(t) = L(t, n)`.
From the perspective of the source tree the edge `N→ N'` is redundant with the edge one step closer to the root, so `t` does not support the existence of this edge.
The supertree would still display `n → n'` even if ` N → N'` were collapsed.

### SITED
The set of input tree edges displayed by supretree `T` is `SITED(T)`

The cardinality of this set is the cardinality of set of input tree edges displayed:

    CSITED(T) = | SITED(T) |
  
## WSITED
If each edge, `e`, in the input trees is assigned a weight `w(e)` then a supertree's weight of the set of input tree edges displayed is simply the sum of the weights for every edge in `SITED(T)`:

    WSITED(T) = \sum_{e \in SITED(t)} w(e)

  
# TAG resolution in terms of strict prefernce for tree ranking.


  
  
  
  
  
  
  
  
  
  
  
  
  
  
  