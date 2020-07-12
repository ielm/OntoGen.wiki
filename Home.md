# OntoGen (0.0.4)

OntoGen is an OntoAgent rendering service and reasoning module for generating natural language utterances. This version rewrites OntoGen0.0.3 and provides an OntoAgentReasoningModule for OntoAgent integration. 

To begin, read the Getting Started and Introduction sections below. 

## Getting Started

To get started with OntoGen, you will need familiarity with

1. Python 3
1. [OntoAgent](https://bitbucket.org/leia-rpi/ontoagent) - OntoGen is an OntoAgent module and will require knowledge of XMRs, Modules, and Effectors. 
1. [OntoGraph](https://bitbucket.org/leia-rpi/ontograph) - OntoGen uses OntoGraph for memory management

## Introduction 

A more in depth introduction of OntoGen can be found [here](https://bitbucket.org/leia-rpi/ontogen/wiki/introduction.md). 

OntoGen is an OntoAgent rendering service and reasoning module for generating natural language utterances. OntoGen uses knowledge-based schemata to represent language structures that the system populates to render an intended meaning. Schemata are linked with an input oTMR to inform OntoGen's reasoning precesses about which words to select to fill the schema elements and how to render those elements to generate an output utterance. 

OntoGen is built as a library for handling generation and is wrapped as an OntoAgentReasoningModule to facilitate OntoAgent integration. There are four primary steps to generation: 

1. Input Handling - The system must **handle oTMR or literal string inputs** for generation.
1. Schema Selection - The system must **choose a correct schema** from the schema repository to initiate generation. 
1. Lexicalization - The system must **choose an appropriate word for each schema element** and manage lexical features for the schema and its elements. 
1. Realization - The system must make correct calls to SimpleNLG to **generate morphologically, orthographically, and grammatically correct language**. 

