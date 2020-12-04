# Notes
## On Trees
* PAUP as called by the present script produces **full binary trees**.
  * A rooted (therefore directed) full binary tree has either 0 or 2 descendents for each node. The only node of degree 2 is the root.
  * An unrooted binary tree has only nodes of degree 1 (the taxa) or 3 (the internal nodes).
* By induction, a rooted full binary tree has **_2N-2_** branches, where **_N_** is the number of taxa. Although PAUP adds an extra one (of length 0) at the root.
* This means that every tree on **_N_** taxa produced by PAUP has the same number of branches.
  * Therefore, branch length sums should be comparable across trees on the same number of taxa.
* Branch length sum is proportional to the number of taxa, which in the current script is the subsample size, unless PAUP rejects any sequences.