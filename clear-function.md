remember: we are using only smart pointers: if no one owns the smart pointer to a node, it deletes the node.

Is it sufficient to delete a parent node to recursively delete all child node?