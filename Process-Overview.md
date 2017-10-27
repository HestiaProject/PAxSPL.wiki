![Process Overview](https://raw.githubusercontent.com/HestiaProject/Generic-SPL-Re-engineering-Process/master/process/Process/Processo_Art.png)

# Description

This is a software product line re-engineering process. The main goal of this process is to assemble and execute a feature retrieval process taking a set/family of individual products as input. 

 
# Authors
Luciano Marchezan, Elder de Macedo Rodrigues, Marcelo Laser, Maicon Bernardino da Silveira

# Actors/Roles

These are only recommended roles, other roles may be added if the team decides to.

**Domain Engineer:** possesses valid knowledge related to an area of human endeavour, an autonomous computer activity, or other specialized discipline.
 
**Architect:** has valid knowledge related to software architecture, design and architectural patterns 
 
**Analyst:** requirements specialist. Must know functional and nonfunctional requirements.
 
**Developer:** possesses programming languages and technologies knowledge.
 
**Feature Tester:** must know domain glossary, domain constraints, and requirements information.
 
**Feature Retriever:** must have knowledge about feature retrieval strategies and techniques.
 
# I/O Artifacts

For each activity/sub-process the inputs are classified as: mandatory (required), optional (can be used or not) or alternative (at least one must be used). Outputs are always mandatory. Another artifacts may be added as needed, but they have to be categorized as well.

* ## [Input Artifacts](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Artifacts-Description#input-artifacts):

  * [Source Code](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Artifacts-Description#source-code)
  * [Requirements](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Artifacts-Description#requirements)
    * [Requirements List](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Artifacts-Description#requirements-list)
    * [Use Cases](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Artifacts-Description#use-cases)
    * [Business Rules](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Artifacts-Description#business-rules)
  * [Design Models](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Artifacts-Description#design-models)
    * [Class Diagrams](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Artifacts-Description#class-diagram)
    * [State Machine Diagrams](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Artifacts-Description#state-machines-diagrams)
    * [Feature Models](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Artifacts-Description#feature-models)
    * [Activity Diagrams](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Artifacts-Description#activity-diagrams)
  * [Domain Information](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Artifacts-Description#domain-information)
    * [Reference Architecture](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Artifacts-Description#reference-architecture)
    * [Reference Requirements](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Artifacts-Description#reference-requirements)

* ## [Output Artifacts](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Artifacts-Description#output-artifacts):
  * [Feature Artifacts](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Artifacts-Description#feature-artifacts)
  * [Reports](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Artifacts-Description#reports)
  * [Modified Product Artifacts](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Artifacts-Description#modified-product-artifacts)
  * [Team Information Reports](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Artifacts-Description#team-information-report)
  * [Domain Artifacts](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Artifacts-Description#domain-artifacts)
    * [Domain Glossary](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Artifacts-Description#domain-glossary)
    * [Domain Constraints List](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Artifacts-Description#domain-constraints-list)
  * [Requirements Specification](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Artifacts-Description#requirements-specification)
  * [Artifacts Type Specification](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Artifacts-Description#artifacts-type-specification)
  * [Development Information](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Artifacts-Description#development-information)  

## [Documentation Set](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Documentation-Set)

The documentation set is the main artifact generated by [Assemble](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Assemble). It is composed by a set of different i/o artifacts and its fulled detailed [here](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Documentation-Set).

## [Assembled Process](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Assembled-Process)

The assembled process is the main output of the Assemble phase. It is the result of the feature retrieval process tailoring performed by the team. More information can be found [here](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Assembled-Process)

## [Guidelines](https://github.com/HestiaProject/Generic-SPL-Re-engineering-Process/wiki/Guidelines)
### Techniques
 * Static Analysis Techniques 

    * [Clustering](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Clustering)
    * [Dependency Analysis](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Dependency-Analysis)
    * [Data Flow Analysis](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Data-Flow-Analysis)

  * Information Retrieval Techniques

    * [Formal Concept Analysis](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Formal-Concept-Analysis)
    * [Latent Semantic Indexing](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Latent-Semantic-Indexing)
    * [Vector Space Model](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Vector-Space-Model)
  * Support Techniques
    * [Expert Driven](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Expert-Driven)
    * [Heuristics](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Heuristics)
    * [Rule-Based](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Rule-Based)

# Generic Process
![Generic Process](https://raw.githubusercontent.com/HestiaProject/Generic-SPL-Re-engineering-Process/master/process/Process/genericProcess.png)

The generic process is used as base to assemble techniques and create the assembled process. Each technique contains a priority order that indicates in which activity of the generic process they most fit in.

* **Extract**: Features are identified and extracted from the product artifacts.
* **Categorize**: Features are categorized as mandatory, alternative or optional.
* **Group**: Features are grouped according to their similarity and dependencies.
* **Create Feature Model**: The feature model of the SPL is created.

After the execution of each activity, a check is made. This check goal is to verify the generated artifact with a artifact from the product looking for problems or errors. If none of those problems are found, the next activity is performed.

