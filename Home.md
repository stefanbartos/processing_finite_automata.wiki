##  Welcome to the Processing Finite Automata wiki!

### Automata
Finite state automaton (FSA) is a theoretical calculation model used in computer science to study formal languages. It describes a very simple machine that can be in one of several states, between which passes on the basis of symbols read from the input. A set of states is finite (hence the name), finite automaton has no additional memory, in addition to information about the current status. Finite state machine is very simple computational model can recognize only regular languages. Finite state machines are used in evaluating regular expressions, eg. As part of the lexical analyzer in compilers.

### Usage
It allows user to upload XML file of finite state automatas and afterwards save automatas to memory in State Chart XML ([SCXML](https://www.w3.org/TR/scxml/#state)) format. User can enter words to validate with optional graphical representation of calculation _(step-by-step)_. 

### Graphical representation of automata
* **Representation** -
each state of finite automata will be represented as circle. Transition from state to state will be an arrow pointing to destination with label _(input alphabet character)_. 

* **Active calculation** -
current state will be colored. Pressing next step will change current state accordingly. 

### Technical description
Project is divided to two modules, Backend and Frontend. 
* **Backend** - This section takes care of parsing, storing and calculation. Java language is used.
* **Frontend** - This sections takes care of graphical user interface, specifically input of xml file and words. As well as process of calculation over chosen words. Javascript and SVG graphics is used.

### Sources:
* [D3JS](https://d3js.org/)
* [SCXML](https://www.w3.org/TR/scxml/)

**Developers:**
* Lukáš Korenčík (433793)
* Martin Kulíšek (433504)
* Štefan Svinčiak (433288)