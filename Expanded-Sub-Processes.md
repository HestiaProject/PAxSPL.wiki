In this section the sub-processes and activities will be full detailed. 

 
# Planning
([figure 1](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Diagrams#planning))

During this sub-process team information is gathered. This information will be used during Documentation Analysis to make choices about artifacts collection. 
  
## Collect Team Information

Information about the team which will execute the process is collected. This information includes experiences, skills, knowledge and preferences of each member. The information is registered in a document, and stored in a database. This document must have one section for each interviewed member and must contain identification information such as: Name, email, company role, etc.  

### Actor
Any

### Optional  Inputs

* Project Plan
* Business organization chart

### Outputs

* Team Information Report


## Define Roles and Tasks

Roles and Tasks are defined based on the information collected on the previous activity. The possible roles are: Domain Engineer, Architect, Analyst, Developer, Feature Tester and Feature Retriever; All those roles must be assigned to at least one team members and a team member can have more than one role. However, a person cannot be Feature Retriever and Feature Tester. Also, a role can be performed by more than one person.  

### Actor
All

### Mandatory Inputs

* Team Information Report

### Optional Inputs

* Project Plan
* Business organization chart

### Outputs

* Team Information Report Updated

 
# Detection
([figure 2](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Diagrams#detection))

During this sub-process the features are extracted, categorized and grouped. The extraction is made based on the techniques which are also chosen during this sub-process. 

## Feature Search

During this sub-process, techniques and strategies are applied to extract features. This sub-process will be more explained [below](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Expanded-Sub-Processes#featuresearch).

### Actor

Feature Retriever

### Alternative Inputs

* Source Code
* Requirements List
* Use Cases
* Business Rules
* Class Diagram
* State Machines Diagrams
* Feature Models
* Activity diagrams
* High level descriptions
* Abstract Class Diagrams
* Reference Architecture
* Reference Requirements

### Outputs

* Feature Artifacts
* Modified Product Artifacts
* Variability Reports


## Categorize Features

Once the features were retrieve, they must be categorize. The categories can be:mandatory or optional. Optional can also be divided in: alternative (XOR) and alternative (OR). However the use of alternative (OR) is optional.

### Actor

Feature Retriever

### Mandatory Inputs

* Feature Artifacts
* Modified Product Artifacts

### Optional Inputs

* Source Code
* Requirements List
* Use Cases
* Business Rules
* Class Diagram
* State Machines Diagrams
* Feature Models
* Activity diagrams
* High level descriptions
* Abstract Class Diagrams
* Reference Architecture
* Reference Requirements

### Outputs

* Feature Artifacts Updated

## Group Features

Feature are grouped based on their dependencies in product artifacts. Feature model is not created yet, but similar artifacts will be. The artifacts type will depend on techniques selected during Feature Search.

### Actor

Feature Retriever

### Mandatory Inputs

* Feature Artifacts
* Modified Product Artifacts

### Optional Inputs

* Source Code
* Requirements List
* Use Cases
* Business Rules
* Class Diagram
* State Machines Diagrams
* Feature Models
* Activity diagrams
* High level descriptions
* Abstract Class Diagrams
* Reference Architecture
* Reference Requirements

### Outputs

Feature Artifacts Updated

## Check Feature Artifacts

Feature artifacts are checked to find missing features or problems with some features. This problems may include: feature names, wrong categories, wrong grouping choices. After the end of this step two results are possible: no problems found or problems are found. If problems are found, they can have two different types:features missing or problem with features. If no problems are found, this sub-process is finished.

### Actor

Feature Checker

### Mandatory Inputs

* Feature Artifacts

### Alternative Inputs

* Source Code
* Requirements List
* Use Cases
* Business Rules
* Class Diagram
* State Machines Diagrams
* Feature Models
* Activity diagrams
* High level descriptions
* Abstract Class Diagrams
* Reference Architecture
* Reference Requirements

### Outputs

Feature Artifacts Updated

## Edit Features

This activity is performed if problems are found and they are related with features names, categories or grouping choices. Here, features are edited to fix those problems. After the end of this phase [Check Feature Artifacts](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Expanded-Sub-Processes#check-feature-artifacts) is performed again.

### Actor

Feature Retriever

### Mandatory Inputs

* Feature Artifacts

### Optional Inputs

* Source Code
* Requirements List
* Use Cases
* Business Rules
* Class Diagram
* State Machines Diagrams
* Feature Models
* Activity diagrams
* High level descriptions
* Abstract Class Diagrams
* Reference Architecture
* Reference Requirements

### Outputs

* Feature Artifacts updated

## Create Features

This activity is performed  if problems are found and they are related with missing features. New features will be created manually. This new features will be categorized and grouped. After the end of this phase [Check Feature Artifacts](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Expanded-Sub-Processes#check-feature-artifacts) is performed again.

### Actor

Feature Retriever

### Mandatory Inputs

* Feature Artifacts 

### Optional Inputs

* Source Code
* Requirements List
* Use Cases
* Business Rules
* Class Diagram
* State Machines Diagrams
* Feature Models
* Activity diagrams
* High level descriptions
* Abstract Class Diagrams
* Reference Architecture
* Reference Requirements

### Outputs

* Feature Artifacts updated

 
# Feature Search
[(figure 3)](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Diagrams#feature-search)

This is a sub-process of [Detection](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Expanded-Sub-Processes#detection).
During this subprocess strategies and techniques are chosen and applied in product artifacts to find and extract features.
 
## Apply Static Analysis Techniques (Apply Feature Retrieval Techniques Group)

This activity is chosen or not based on Artifacts from Documentation Analysis and Planning. Here static analysis techniques are selected. The selection is based on team member experiences, product and domain artifacts. According to [1], possible techniques are: Clustering, Heuristics, Overlaps, Structural Similarity, Model Transformation, Dependency Analysis, Rule-Based Techniques and Data Flow Analysis. At least one technique must be selected. The applying process will depend on techniques selected. More information can be seen in [Guidelines](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Guidelines).

### Actor

Feature Retriever

### Alternative Inputs

Team Information Report
Domain Artifacts
Domain Glossary
Domain Constraints List
Requirements Specification
Artifact Type Specification
Development Information

### Outputs

Feature Artifacts
Variability Reports
Modified Product Artifacts

## Use Expert Driven Strategy (Apply Feature Retrieval Techniques Group)

This activity is chosen or not based on Artifacts from Documentation Analysis, team experience and domain knowledge. Here, the domain experts are selected. Later, they will analysed product artifacts to identify and extract features. This particular strategy is used along other techniques. 

### Actor

Feature Retriever

### Alternative Inputs Artifacts

Domain Artifacts
Domain Glossary
Domain Constraints List
Requirements Specification
Artifact Type Specification
Development Information

### Outputs

Feature Artifacts
Variability Reports
Modified Product Artifacts

## Apply Information Retrieval Techniques (Apply Feature Retrieval Techniques Group)

This activity is chosen or not based on Artifacts from Documentation Analysis. Here, information retrieval techniques are selected. The selection is based on team member experiences, product artifacts and domain artifacts. According to [1], possible techniques are: Formal Concept Analysis, Latent Semantic Indexing and Vector Space Model. At least one technique must be selected. The applying process will depend on techniques selected. More information can be seen in [Guidelines](https://github.com/HestiaProject/abstract-spl-reengineering/wiki/Guidelines).

### Actor

Feature Retriever

### Alternative Inputs

Domain Artifacts
Domain Glossary
Domain Constraints List
Requirements Specification
Artifact Type Specification
Development Information

### Outputs

Feature Artifacts
Variability Reports
Modified Product Artifacts


