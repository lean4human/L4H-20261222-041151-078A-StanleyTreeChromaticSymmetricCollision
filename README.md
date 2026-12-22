# Can two nonisomorphic trees have the same chromatic symmetric function?

## Original statement

Do there exist two nonisomorphic finite unrooted trees with the same chromatic symmetric function? Equivalently, for every positive integer k and every k-tuple of nonnegative integers, the two trees must have equally many proper vertex colorings with labeled colors 1 through k in which each color occurs the prescribed number of times. Here a tree is a nonempty connected acyclic simple graph.

## Source or original work

Richard P. Stanley asked this question in 1995. The Garden note asks for a pair of trees.

## Definitions and assumptions

All graphs are finite, simple and undirected. Trees are nonempty, connected, acyclic and unrooted. A proper coloring gives adjacent vertices different labels. For a palette of k labels, a vector of k nonnegative integers specifies the sizes of the color classes in order. Equality of chromatic symmetric functions means equality of the counts for every such vector and every positive k.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Does the chromatic symmetric function distinguish between trees?

https://www.openproblemgarden.org/op/does_the_symmetric_chromatic_function_distinguish_trees

Paper 6b29b272c2d5ca259e1da2a2 / 3 / root

SHA-256: e5f55c6065636eb391d88208424bdb0baed5d0a12e8f6e055ea06f9bd1f745de

Open Problem Garden 36880, opening problem and the definition in discussion paragraph 1

Do there exist non-isomorphic trees which have the same chromatic symmetric function?

Stanley [S] introduced the following symmetric function associated with a graph.  Let $ x_1,x_2,\ldots $ be commuting indeterminates, and for every graph $ G=(V,E) $ let $ {\mathcal C}_G $ be the set of all proper colorings $ f: V \rightarrow {\mathbb N} $.  Then the chromatic symmetric function is defined to be  \[ X_G = \sum_{f \in {\mathcal C}_G} \prod_{v \in V} x_{f(v)}. \] So, the coefficient of a term $ x_1^{d_1} x_2^{d_2} \ldots $ in $ X_G $ is precisely the number of proper colorings of $ G $ where color $ i $ appears exactly $ d_i $ times.  It is immediate that $ X_G $ is homogeneous of degree $ |V| $ and is symmetric.
