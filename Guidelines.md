# Feature Retrieval Techniques 
## Static Analysis Techniques

### Clustering: 

**Definition:** group features based on their dependencies.

**Variations**: 

Agglomerative Hierarchical Clustering (AHC): a "bottom up" approach where each observation starts in its own cluster, and pairs of clusters are merged as one moves up the hierarchy.

Divisive Hierarchical Clustering (DHC): a "top down" approach where all observations start in one cluster, and splits are performed recursively as one moves down the hierarchy.

**Inputs**: source code

**Outputs**: feature tree, feature clusters, dendrogram tree.

**Examples**:

**Related Techniques**: [Formal Concept Analysis](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Guidelines#formal-concept-analysis)

**Recommended situations:**

### Heuristics

**Definition:**

**Variations:**

**Inputs:**

**Outputs:**

**Examples:**

### Overlaps

**Definition:**

**Variations:**

**Inputs:**

**Outputs:**

**Examples:**


### Structural Similarity

**Definition:**

**Variations:**

**Inputs:**

**Outputs:**

**Examples:**

### Dependency Analysis

**Definition:**

**Variations:**

**Inputs:**

**Outputs:**

**Examples:**

### Rule-Based Techniques

**Definition:**

**Variations:**

**Inputs:**

**Outputs:**

**Examples:**

### Data Flow Analysis

**Definition:**

**Variations:**

**Inputs:**

**Outputs:**

**Examples:**

 

## Information Retrieval Techniques

### Formal Concept Analysis

**Definition:** a mathematical method that provides a way to identify "meaningful groupings of objects that have common 
attributes".

**Variations:**

Clarified: the context does not have duplicate rows or columns


Reduced: no context rows can be expressed as intersection of other rows. The lattice of such context is meet-reduced. No 
context columns can be expressed as intersection of other columns. The lattice of such context is join-reduced

**Inputs:** source code

**Outputs:** concept lattice.

**Examples:**

**Related Techniques:** [Clustering](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Guidelines#clustering), [Latent Semantic Indexing](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Guidelines#latent-semantic-indexing)

**Recommended situations**

### Latent Semantic Indexing

**Definition:** an indexing and retrieval method that uses a mathematical technique to identify patterns in the relationships 
between the terms and concepts contained in an unstructured collection of text. 

**Variations:**

Latent semantic analysis (LSA): different name for the same technique;

Semantic hashing:  documents are mapped to memory addresses by means of a neural network in such a way that semantically 
similar documents are located at nearby addresses.

**Inputs:** source code, requirements specifications

**Outputs:** Occurrence matrix, Rank lowering.

**Examples:**

**Related Techniques:**  [Clustering](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Guidelines#clustering), [Formal Concept Analysis](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Guidelines#formal-concept-analysis)

**Recommended situations**

### Vector Space Model

**Definition:** an algebraic model for representing text documents.

**Variations:**

 

**Inputs:** source code, design models

**Outputs:**

**Examples:**

**Related Techniques:** [[Formal Concept Analysis](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Guidelines#formal-concept-analysis)Clustering](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Guidelines#clustering), [Formal Concept Analysis](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Guidelines#formal-concept-analysis)

**Recommended situations**

