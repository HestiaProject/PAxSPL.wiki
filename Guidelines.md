# To suggest the addition of new techniques please fill up our [form](https://forms.gle/Br2BjR56QhEpm2g4A).

# Introduction

The main goal of this section is to describe each technique which we recommended to apply during the [Feature Search](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Feature-Search) sub-process. Furthermore, we intend to help whoever is applying this process to choose the best combination of techniques for their needs. 

# SPL Concepts

* [What is a software product line (SPL)? ](https://github.com/HestiaProject/PAxSPL/wiki/SPL-Main-Concepts#what-is-a-software-product-line-spl)
* [Benefits for adopting SPLs](https://github.com/HestiaProject/PAxSPL/wiki/SPL-Main-Concepts#benefits-for-adopting-spls)
* [SPL development strategies](https://github.com/HestiaProject/PAxSPL/wiki/SPL-Main-Concepts#spl-development-strategies)
* [The SPL re-engineering process](https://github.com/HestiaProject/PAxSPL/wiki/SPL-Main-Concepts#the-spl-re-engineering-process)
* [ Variability Management](https://github.com/HestiaProject/PAxSPL/wiki/SPL-Main-Concepts#variability-management)


# How to choose a strategy?

According to [(Assunção et al. 2017)](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Bibliography#assunc%C3%83o-w-k-g-lopez-herrejon-r-e-linsbauer-l-vergilio-s-r--egyed-a-reengineering-legacy-applications-into-software-product-lines-a-systematic-mapping-in-empirical-software-engineering-2017-s-1--45), the most used strategies when performing a re-engineering process for SPL are: [Expert Driven](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Expert-Driven), [Static Analysis](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Guidelines#expert-driven), [Information Retrieval](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Guidelines#information-retrieval), Dynamic Analysis and Search-based. However, we decided to not include search-based and dynamic analysis because not many works make use of these techniques, also they are generally used as a supporting technique. 

Based on the information analysed from the SMS performed by (Assunção et al. 2017), we have categorized a set of recommended techniques and created a feature model to represent them:

![Feature Model of Techniques](https://github.com/HestiaProject/PAxSPL/blob/master/process/img/fm.png)

## Static Analysis
Static analysis is done by analyzing a program without its execution. Information analyzed may include structure, static artifacts and so on.

### Recommended Situations 
Static analysis techniques are recommended when analyzing [source code](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Artifacts-Description#source-code). Furthermore, is recommended that the used code possesses low coupling and high cohesion. We also recommend to use static analysis techniques along side at least one [information retrieval](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Guidelines#information-retrieval-techniques) technique such as [formal concept analysis](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Formal-Concept-Analysis).

## Information Retrieval
This strategy collects and analyzes information in artifacts considering text structure, similarity,etc. Information retrieval techniques commonly use documents written in natural language.

### Recommended Situations 
Information retrieval techniques are generally used in [requirements](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Artifacts-Description#requirements) artifacts. However, they can also be used in [source code](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Artifacts-Description#source-code), but to do that the both the code and the requirements must have meaningful names. We also recommend to use information retrieval techniques along side at least one [static analysis](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Guidelines#static-analysis-techniques) technique such as [clustering](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Clustering).

## Support Techniques
These techniques are used along side information retrieval or static analysis techniques. Their goal is to improve the results of some techniques.

### Recommended Situations 
Support techniques may never be performed alone. Their use is recommended according to the other techniques selected, such as [Formal Concept Analysis](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Formal-Concept-Analysis).


# Feature Retrieval Techniques 
## Static Analysis Techniques

* [Clustering](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Clustering) 
* [Dependency Analysis](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Dependency-Analysis)
* [Data Flow Analysis](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Data-Flow-Analysis)

## Information Retrieval Techniques

* [Formal Concept Analysis](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Formal-Concept-Analysis)
* [Latent Semantic Indexing](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Latent-Semantic-Indexing)
* [Vector Space Model](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Vector-Space-Model)

## Support Techniques
* [Expert Driven](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Expert-Driven)
* [Heuristics](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Heuristics)
* [Rule-Based](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Rule-Based)


# SPL Scoping Concepts

SPL scoping concepts are applicable when analyzing the SPL viability and planning its development. Such concepts may also be applied to the re engineering strategy. As showed below concepts may be divided in Scoping Types (Domain, Asset and Product) and Supporting concepts.
![SPL Scoping Concepts](https://raw.githubusercontent.com/HestiaProject/PAxSPL/master/process/img/fmsco.png)



## [Domain Scoping](https://github.com/HestiaProject/PAxSPL/wiki/Domain-Scoping)

* [Market Analysis](https://github.com/HestiaProject/PAxSPL/wiki/Domain-Scoping#market-analysis) 
* [Cost-Benefit Analysis](https://github.com/HestiaProject/PAxSPL/wiki/Domain-Scoping#cost-benefit-analysis)
* [Product RoadMap](https://github.com/HestiaProject/PAxSPL/wiki/Domain-Scoping#product-roadmap)

## [Asset Scoping](https://github.com/HestiaProject/PAxSPL/wiki/Asset-Scoping)

* [Prioritize Products](https://github.com/HestiaProject/PAxSPL/wiki/Asset-Scoping#prioritize-products) 
* [Architecture Definition](https://github.com/HestiaProject/PAxSPL/wiki/Asset-Scoping#architecture-definition)
* [Variability Analysis](https://github.com/HestiaProject/PAxSPL/wiki/Asset-Scoping#variability-analysis)

## [Product Scoping](https://github.com/HestiaProject/PAxSPL/wiki/Product-Scoping)

* [Candidate Analysis](https://github.com/HestiaProject/PAxSPL/wiki/Product-Scoping#candidate-analysis) 
* [Feature Definition](https://github.com/HestiaProject/PAxSPL/wiki/Product-Scoping#feature-definition)

## [Supporting Concepts](https://github.com/HestiaProject/PAxSPL/wiki/Scoping-Support-Concepts)

* [Metrics Definition](https://github.com/HestiaProject/PAxSPL/wiki/Scoping-Support-Concepts#metrics-definition) 
* [Scoping Meta-model](https://github.com/HestiaProject/PAxSPL/wiki/Scoping-Support-Concepts#scoping-meta-model)
* [Evolution Planning](https://github.com/HestiaProject/PAxSPL/wiki/Scoping-Support-Concepts#evolution-planning)

## Generic Scoping Process
This concepts should be assembled into a generic process, divided according to the scoping types. Support concepts may be used in parallel to the scoping types concepts.

![Generic Scoping Process](https://raw.githubusercontent.com/HestiaProject/PAxSPL/master/process/img/scope.png)

# Support Checklist

We created a checklist to help the execution of PAxSPL. The checklist contains items for every activity of the process. The checklist is available [here](https://github.com/HestiaProject/PAxSPL/wiki/Support-Checklist).

# Tool Support

There is also additional SPL re-engineering tools found in the literature. A summary of these tools can be accessed [here](https://github.com/HestiaProject/PAxSPL/wiki/Tool-Support).