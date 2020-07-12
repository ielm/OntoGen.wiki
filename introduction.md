## Introduction 

OntoGen is an OntoAgent rendering service and reasoning module for generating natural language utterances. OntoGen uses knowledge-based schemata to represent language structures that the system populates to render an intended meaning. Schemata are linked with an input oTMR to inform OntoGen's reasoning precesses about which words to select to fill the schema elements and how to render those elements to generate an output utterance. 

OntoGen is built as a library for handling generation and is wrapped as an OntoAgentReasoningModule to facilitate OntoAgent integration. There are four primary steps to generation: 

1. Input Handling - The system must **handle oTMR or literal string inputs** for generation.
1. Schema Selection - The system must **choose a correct schema** from the schema repository to initiate generation. 
1. Lexicalization - The system must **choose an appropriate word for each schema element** and manage lexical features for the schema and its elements. 
1. Realization - The system must make correct calls to SimpleNLG to **generate morphologically, orthographically, and grammatically correct language**. 
