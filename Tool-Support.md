According to [(Assunção et al. 2017)](https://github.com/HestiaProject/PAxSPL/wiki/Bibliography#assunc%C3%83o-w-k-g-lopez-herrejon-r-e-linsbauer-l-vergilio-s-r--egyed-a-reengineering-legacy-applications-into-software-product-lines-a-systematic-mapping-in-empirical-software-engineering-2017-s-1--45) there are many tools/algorithms developed to give support to SPL re-engineering. These tools may be used to execute some feature retrieval techniques during PAxSPL execution. The figure below shows a summary of the tools that may give support during PAxSPL execution. 
![SPL re-engineering tools](https://raw.githubusercontent.com/HestiaProject/PAxSPL/master/process/img/tools2.PNG)

Sections below describe each tool.

# List of supporting tools

## FeatureMapper

A tool that allows defining mappings of features to model elements, specifying feature realisations. Access [repository](https://github.com/ioam/featuremapper). Used in [(Seidl et al. 2012)](https://github.com/HestiaProject/PAxSPL/wiki/Bibliography#seidl-c-heidenreich-f--a%C3%9Fsmann-u-co-evolution-of-models-and-feature-mapping-in-software-product-lines-in---proceedings-of-the-16th-international-software-product-line-conference-volume-1-2012-s-76--85)

### Phases Supported
* Detection
* Analysis

### Strategies Supported

* [Static Analysis](https://github.com/HestiaProject/PAxSPL/wiki/Guidelines#static-analysis)
* [Expert Driven](https://github.com/HestiaProject/PAxSPL/wiki/Expert-Driven)

### Artifacts

* Input: [Design Models](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#design-models), [Source Code](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#source-code)
* Output: [Features Mapped](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#feature-artifacts)


## CoDEx Tool

Creates and maintains direct traceability links between functional concerns and their respective implementations in code. Used in [(Trifu 2010)](https://github.com/HestiaProject/PAxSPL/wiki/Bibliography#trifu-mircea-tool-supported-identification-of-functional-concerns-in-object-oriented-code-kit-scientific-publishing-2010)

### Phases Supported
* Detection
* Analysis

### Strategies Supported

* [Static Analysis](https://github.com/HestiaProject/PAxSPL/wiki/Guidelines#static-analysis) 

### Artifacts

* Input: [Requirements](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#requirements), [Source Code](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#source-code)
* Output: [Features Mapped](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#feature-artifacts)

## ThreeVaMar

This algorithm accepts as input a model with duplications that represent systems and produces the model of a product line. Used in [(Rubin and Chechik 2010)](https://github.com/HestiaProject/PAxSPL/wiki/Bibliography#rubin-j--chechik-m-from-products-to-product-lines-using-model-matching-and-refactoring-in---splc-workshops-2010-s-155--162)

### Phases Supported
* Detection
* Analysis
* Transformation

### Strategies Supported

* [Static Analysis](https://github.com/HestiaProject/PAxSPL/wiki/Guidelines#static-analysis) 

### Artifacts

* Input: [Design Models](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#design-models)
* Output: [Features Discovered](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#feature-artifacts)

## RecFeat

A history-sensitive heuristic for recovering features in code of degenerate program families. Used in [(Nunes et al. 2012)](https://github.com/HestiaProject/PAxSPL/wiki/Bibliography#nunes-camila-et-al-history-sensitive-heuristics-for-recovery-of-features-in-code-of-evolving-program-families-in-proceedings-of-the-16th-international-software-product-line-conference-volume-1-acm-2012-p-136-145)

### Phases Supported
* Detection
* Analysis
* Transformation

### Strategies Supported

* [Static Analysis](https://github.com/HestiaProject/PAxSPL/wiki/Guidelines#static-analysis) 

### Artifacts

* Input: [Requirements](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#requirements), [Source Code](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#source-code)
* Output: [Source Code Refactored](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#modified-product-artifacts)


## Clone-Differentiator Tool

Automatically characterizes clones returned by a clone detector by differentiating Program Dependence Graphs (PDGs) of clones. It is able to provide a precise characterization of semantic differences of clones.

### Phases Supported
* Detection
* Analysis
* Transformation

### Strategies Supported

* [Information Retrieval](https://github.com/HestiaProject/PAxSPL/wiki/Guidelines#information-retrieval) 

### Artifacts

* Input: [Requirements](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#requirements), [Design Models](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#design-models), [Source Code](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#source-code)
* Output: [Source Code Refactored](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#modified-product-artifacts)


## MapHist Tool

MapHist tool applies heuristics to explore the evolution history of the family members in order to expand feature mappings in evolving program families.

### Phases Supported
* Detection
* Analysis 

### Strategies Supported

* [Static Analysis](https://github.com/HestiaProject/PAxSPL/wiki/Guidelines#static-analysis) 

### Artifacts

* Input: [Requirements](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#requirements)  
* Output: [Features Mapped](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#feature-artifacts)


## SPLevo tools

SPLevo is a software development tool supporting the consolidation of customized product copies into a Software Product Line. Access the [repository](https://github.com/kopl/SPLevo).

### Phases Supported
* Detection
* Analysis 
* Transformation

### Strategies Supported

* [Static Analysis](https://github.com/HestiaProject/PAxSPL/wiki/Guidelines#static-analysis) 

### Artifacts

* Input: [Source Code](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#source-code)
* Output: [Source Code Refactored](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#modified-product-artifacts)

## BUT4Reuse

BUT4Reuse provides a unified framework for mining software artefact variants. Access the [repository](https://but4reuse.github.io/).

### Phases Supported
* Detection
* Analysis 
* Transformation

### Strategies Supported

* [Static Analysis](https://github.com/HestiaProject/PAxSPL/wiki/Guidelines#static-analysis) 
* [Expert Driven](https://github.com/HestiaProject/PAxSPL/wiki/Expert-Driven)

### Artifacts

* Input: [Requirements](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#requirements), [Design Models](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#design-models), [Source Code](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#source-code)
* Output: [Features Mapped](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#feature-artifacts), [Features Discovered](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#feature-artifacts), [Reports](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#reports), [Source Code Refactored](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#modified-product-artifacts)

## ExtractorPL

A language-independent approach which provides a quick automatic front-end to refactor a set of systems into an SPL. Access the [repository](https://pages.lip6.fr/Tewfik.Ziadi/sac14/).

### Phases Supported
* Detection
* Analysis 

### Strategies Supported

* [Information Retrieval](https://github.com/HestiaProject/PAxSPL/wiki/Guidelines#information-retrieval) 

### Artifacts

* Input: [Source Code](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#source-code)
* Output: [Features Mapped](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#feature-artifacts) 

## JfeTkit

It is designed for analyzing java source statically, providing lexical analysis, grammar analysis, call chain graph, control flow graph and feature location analysis in a GUI panel. Access the [repository](https://code.google.com/archive/p/jfetkit/).

### Phases Supported
* Detection
* Analysis 
* Transformation


### Strategies Supported

* [Static Analysis](https://github.com/HestiaProject/PAxSPL/wiki/Guidelines#static-analysis) 

### Artifacts

* Input: [Source Code](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#source-code)
* Output: [Source Code Refactored](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#modified-product-artifacts)


## FMr-T

FMr-T (Feature Model recovery Tool) is a feature model extraction tool that identifies code variability.

### Phases Supported
* Detection
* Analysis 


### Strategies Supported

* [Information Retrieval](https://github.com/HestiaProject/PAxSPL/wiki/Guidelines#information-retrieval) 

### Artifacts

* Input: [Source Code](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#source-code) 
* Output: [Features Discovered](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#feature-artifacts)

## ArborCraft

This tool suite automatically processes natural-language requirements documents into a candidate feature model.

### Phases Supported
* Detection
* Analysis 


### Strategies Supported

* [Static Analysis](https://github.com/HestiaProject/PAxSPL/wiki/Guidelines#static-analysis) 
* [Expert Driven](https://github.com/HestiaProject/PAxSPL/wiki/Expert-Driven)

### Artifacts

* Input: [Requirements](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#requirements)
* Output: [Features Discovered](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#feature-artifacts)

