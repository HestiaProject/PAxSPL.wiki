# **Definition:**
Group features based on their dependencies.

# **Variations**: 

## Agglomerative Hierarchical Clustering (AHC):
A "bottom up" approach where each observation starts in its own cluster, and pairs of clusters are merged as one moves up the hierarchy.

## Divisive Hierarchical Clustering (DHC): 
A "top down" approach where all observations start in one cluster, and splits are performed recursively as one moves down the hierarchy.

# **Inputs**: 
* [Source Code](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Artifacts-Description#source-code)

# **Outputs**: 
* Feature tree 
* Feature clusters
* Dendrogram tree.

# **Examples**:

# **Related Techniques**:
* [Formal Concept Analysis](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Formal-Concept-Analysis)

# **Recommended situations:**
Clustering is highly recommended in products that possesses high level of dependencies between feature implementations. Besides that, a good documentation is not required when applying this technique.

# **Not Recommended situations:**
As an dependency analysis technique, clustering may be unable to find all elements related to the same feature when applied in source code where the implementation of a feature is spread across several modules.