This could be a larger issue to fix.

Something on tree balancing: https://appliedgo.net/balancedtree/  (ok, it's Go, but it's well explained)

We should add a  "balance" integer to every node, calculated when inserting children, and eventually leading to rotations and better balance.

There are different approaches:

* self balancing tree: https://en.wikipedia.org/wiki/Self-balancing_binary_search_tree
* red-black tree: https://en.wikipedia.org/wiki/Red%E2%80%93black_tree

