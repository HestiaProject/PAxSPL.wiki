# PAxSPL tool

We are currently developing a [tool](https://github.com/HestiaProject/PAxSPL/tree/master/Tool/paxspl-tool) to support the PAxSPL process. 

# Tools to Support Retrieval Techniques

According to [(Assunção et al. 2017)](https://github.com/HestiaProject/PAxSPL/wiki/Bibliography#assunc%C3%83o-w-k-g-lopez-herrejon-r-e-linsbauer-l-vergilio-s-r--egyed-a-reengineering-legacy-applications-into-software-product-lines-a-systematic-mapping-in-empirical-software-engineering-2017-s-1--45) there are many tools/algorithms developed to give support to SPL re-engineering. These tools may be used to execute some feature retrieval techniques during PAxSPL execution. The figure below shows a summary of the tools that may give support during PAxSPL execution. 
![SPL re-engineering tools](https://raw.githubusercontent.com/HestiaProject/PAxSPL/master/process/img/tools1.PNG)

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

Automatically characterizes clones returned by a clone detector by differentiating Program Dependence Graphs (PDGs) of clones. It is able to provide a precise characterization of semantic differences of clones. Used in [(Eyal-Salman et al. 2014)](https://github.com/HestiaProject/PAxSPL/wiki/Bibliography#eyal-salman-h-seriai-a-d--dony-c-feature-location-in-a-collection-of-product-variants-combining-information-retrieval-and-hierarchical-clustering-in---seke-software-engineering-and-knowledge-engineering-2014-s-426--430) and [(Xue et al. 2010)](https://github.com/HestiaProject/PAxSPL/wiki/Bibliography#xue-y-xing-z--jarzabek-s-understanding-feature-evolution-in-a-family-of-product-variants-in---reverse-engineering-wcre-2010-17th-working-conference-on-2010-s-109--118)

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

MapHist tool applies heuristics to explore the evolution history of the family members in order to expand feature mappings in evolving program families. Used in [(Nunes et al. 2014b)](https://github.com/HestiaProject/PAxSPL/wiki/Bibliography#nunes-c-garcia-a-lucena-c--lee-j-heuristic-expansion-of-feature-mappings-in-evolving-program-families-in-software-practice-and-experience-44-2014-nr-11-s-1315--1349)

### Phases Supported
* Detection
* Analysis 

### Strategies Supported

* [Static Analysis](https://github.com/HestiaProject/PAxSPL/wiki/Guidelines#static-analysis) 

### Artifacts

* Input: [Requirements](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#requirements)  
* Output: [Features Mapped](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#feature-artifacts)


## SPLevo tools

SPLevo is a software development tool supporting the consolidation of customized product copies into a Software Product Line. Access the [repository](https://github.com/kopl/SPLevo). Used in [(Klatt et al. 2013)](https://github.com/HestiaProject/PAxSPL/wiki/Bibliography#klatt-b-k%C3%9Cster-m--krogmann-k-a-graph-based-analysis-concept-to-derive-a-variation-point-design-from-product-copies-in-proc-of-reve-13-2013)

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

BUT4Reuse provides a unified framework for mining software artefact variants. Access the [repository](https://but4reuse.github.io/). Used in [(Martinez 2014)](https://github.com/HestiaProject/PAxSPL/wiki/Bibliography#martinez-jabier-et-al-identifying-and-visualising-commonality-and-variability-in-model-variants-in-european-conference-on-modelling-foundations-and-applications-springer-cham-2014-p-117-131)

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

A language-independent approach which provides a quick automatic front-end to refactor a set of systems into an SPL. Access the [repository](https://pages.lip6.fr/Tewfik.Ziadi/sac14/). Used in [(Ziadi et al. 2014)](https://github.com/HestiaProject/PAxSPL/wiki/Bibliography#ziadi-t-henard-c-papadakis-m-ziane-m--le-traon-y-towards-a-language-independent-approach-for-reverse-engineering-of-software-product-lines-in---proceedings-of-the-29th-annual-acm-symposium-on-applied-computing-2014-s-1064--1071)

### Phases Supported
* Detection
* Analysis 

### Strategies Supported

* [Information Retrieval](https://github.com/HestiaProject/PAxSPL/wiki/Guidelines#information-retrieval) 

### Artifacts

* Input: [Source Code](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#source-code)
* Output: [Features Mapped](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#feature-artifacts) 

## JfeTkit

It is designed for analyzing java source statically, providing lexical analysis, grammar analysis, call chain graph, control flow graph and feature location analysis in a GUI panel. Access the [repository](https://code.google.com/archive/p/jfetkit/). Used in [(Tang et al. 2015)](https://github.com/HestiaProject/PAxSPL/wiki/Bibliography#tang-yutian-leung-hareton-top-down-feature-mining-framework-for-software-product-line-in-iceis-2-2015-p-71-81)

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

FMr-T (Feature Model recovery Tool) is a feature model extraction tool that identifies code variability. Used in [(Maâzoun et al. 2014)](https://github.com/HestiaProject/PAxSPL/wiki/Bibliography#ma%C3%82zoun-j-bouassida-n--ben-abdallah-h-feature-model-recovery-from-product-variants-based-on-a-cloning-technique-in---seke-2014-s-431--436)

### Phases Supported
* Detection
* Analysis 


### Strategies Supported

* [Information Retrieval](https://github.com/HestiaProject/PAxSPL/wiki/Guidelines#information-retrieval) 

### Artifacts

* Input: [Source Code](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#source-code) 
* Output: [Features Discovered](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#feature-artifacts)

## ArborCraft

This tool suite automatically processes natural-language requirements documents into a candidate feature model. Used in [(Weston et al. 2009)](https://github.com/HestiaProject/PAxSPL/wiki/Bibliography#weston-n-chitchyan-r--rashid-a-a-framework-for-constructing-semantically-composable-feature-models-from-natural-language-requirements-in---proceedings-of-the-13th-international-software-product-line-conference-2009-s-211--220)

### Phases Supported
* Detection
* Analysis 


### Strategies Supported

* [Static Analysis](https://github.com/HestiaProject/PAxSPL/wiki/Guidelines#static-analysis) 
* [Expert Driven](https://github.com/HestiaProject/PAxSPL/wiki/Expert-Driven)

### Artifacts

* Input: [Requirements](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#requirements)
* Output: [Features Discovered](https://github.com/HestiaProject/PAxSPL/wiki/Artifacts-Description#feature-artifacts)

