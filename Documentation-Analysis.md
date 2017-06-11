![Documentation Analysis Sub-process](https://raw.githubusercontent.com/HestiaProject/abstract-spl-reengineering/master/process/Process/3%20-%20Documentation%20Analysis.png)


During this sub-process the re-engineering documentation is collected and compiled. All the activities of this subprocess are optional and they can be performed at the same time of any activity from Detection.

# Collect Domain Information

This is an optional activity and will or will not be performed based on the need of its outputs artifacts. During this activity, domain information is collected and registered. This information can be used as an input for some extraction techniques. According to [1], domain artifacts may contain information such as products description, user comments, documentation of systems in specific domain, and domain analysis. 

## Actor

Domain Engineering

## Alternative Inputs

* High level descriptions
* Abstract Class Diagrams
* Reference Architecture
* Reference Requirements

## Outputs

* Domain Artifacts

# Create Vocabulary

This is an optional activity and will or will not be performed based on the need of its outputs artifacts. During this activity a domain glossary is created. This domain glossary will contain names, terms, synonyms and any kind of terminology specific for the system domain.  

## Actor

Domain Engineering

## Alternative Inputs

* High level descriptions
* Abstract Class Diagrams
* Reference Architecture
* Reference Requirements

## Outputs

* Domain Glossary

# Register Domain Constraints

This is an optional activity and will or will not be performed based on the need of its outputs artifacts. During this activity a list of constraints related to the system domain. This constraints can be collected in the system business rules or even non-functional requirements.

## Actor

 Domain Engineering

## Alternative Inputs

* High level descriptions
* Abstract Class Diagrams
* Reference Architecture
* Reference Requirements

## Outputs

* Domain Constraints List
* Requirements Specification

# Collect Requirements Information

This is an optional activity and will or will not be performed based on the need of its outputs artifacts. During this activity the requirement information is collected and registered. Requirements artifacts may be Requirements List, Use Cases, User Stories or any kind of requirements specification.

## Actor

Analyst

## Alternative Inputs

* Requirements List
* Use Cases
* Business Rules

## Outputs

* Requirements Specification

# Register Architectural Information

This is an optional activity and will or will not be performed based on the need of its outputs artifacts. During this activity architectural information is collected and registered. This information may include: design patterns, architectural patterns. The artifacts used to register these can be class diagrams, state machine diagrams or even activity diagrams.

## Actor

Architect 

## Alternative Inputs

* Class Diagram
* State Machines Diagrams
* Feature Models
* Activity diagrams

## Outputs

* Development Information

# Collect Artifact Information

This is an optional activity and will or will not be performed based on the need of its outputs artifacts. During this activity the information about artifacts types (extensions, formats, structures, etc) is collected and registered. This information can be used to decide which extraction techniques can be used.

## Actor

Architect 

## Alternative Inputs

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

## Outputs

* Artifact Type Specification

# Register Development Information

This is an optional activity and will or will not be performed based on the need of its outputs artifacts. During this activity the information about the developed products will be collected and registered. This information may include programming patterns, programming and development paradigms

## Actor

Developer

## Mandatory Inputs

* Source Code

## Optional Inputs

* Class Diagram
* State Machines Diagrams
* Activity diagrams

## Outputs

* Artifact Type Specification
* Development Information

# Register Technological Information

This is an optional activity and will or will not be performed based on the need of its outputs artifacts. During this activity information about technologies used in each product are collected and registered. This information can be used to decide which is the best extraction technique or exclude the use of some techniques as well.

## Actor

Developer

## Optional Inputs

* Source Code
* Outputs
* Development Information

 
## Outputs 

* Development Information




