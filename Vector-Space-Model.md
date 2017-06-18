# **Definition:** 
An algebraic model for representing text documents in a way where the objects retrieved are modeled as elements of a vector space.

# **Variations:**
N/A
 

# **Inputs:** 
* [Source Code](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Artifacts-Description#source-code)
* [Requirements](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Artifacts-Description#requirements) 
* [Design Models](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Artifacts-Description#design-models)

# **Outputs:**
* Vectors representing the objects retrieved;

# **Examples:**

# **Related Techniques:** 
* [Clustering](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Clustering)
* [Formal Concept Analysis](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Formal-Concept-Analysis)

# **Recommended situations**
Vector Space Model is recommended when program elements (such as classes, methods, etc.) have meaningful names ("attribute" instead of "atr" or "home" instead of "hm"). Besides that, is highly recommended to use this technique in products well documented.

# **Not Recommended situations**

A Information Retrieval Technique cannot achieve quality results when applied to products with no documentation and no meaningful identifiers names. For that reason we don't recommend the use of Vector Space Model (VSM) or any other Information Retrieval Technique in those situations. Furthermore, the use of VSM has some limitations which may be considering when selecting this technique:

* Long documents are poorly represented because they have poor similarity values;
* Search keywords must precisely match document terms; word sub-strings might result in a "false positive match";
* Semantic sensitivity; documents with similar context but different term vocabulary won't be associated, resulting in a "false negative match";
* The order in which the terms appear in the document is lost in the vector space representation;


