This page summarizes all activities around the development of MOSL-SDM, the new MOSL for SDMs.

## Questions

* Is MOSL-SDM really correct?
  * **RK:** In the best case, we will *not* have textual SDMs but a more structured representation with scopes, loops, if-else, etc.

* What are general lessons learnt from MOSL-TGG?

* Can the project structure of MOSL-TGG be ported directly to MOSL-SDM?

* What is the most suitable target meta-model?
  * **RK**: Result of a discussion with GV during the Hacker Days in April: The control flow and pattern meta-model are suitable as target meta-model.

* Is MOSL-SDM really appropriate even though the resulting syntax will not represent SDMs?
  * Yes, we keep the name (discussed by mail)

* Which file extension?
  * *.sdm (In a first run, everything should be in one file (meta-model, operations, pattern definitions)

## Action Items
1. Collect examples
  * Demo example as a starting point
  * Handbook example
  * RK: kTC example (contains complex attribute constraints)
1. Create **project structure**
  * Same structure as for TGG MOSL
  * *Planned during Hacker Days*
1. Define **MOSL syntax for static modeling**, i.e., Ecore
  * We should start with a very simple language supporting just the basics of Ecore, which we need for a bootstrap (to eventually convert all our visual SDMs to MOSL)
  * Although there already exists XCore, a textual syntax for Ecore, I do not think we should spend time trying to integrate our concept of SDMs into it.  We could, however, consider making our syntax at least similar to XCore's where possible (and if we like it)
    * Another existing textual syntax in Umple: http://cruise.eecs.uottawa.ca/umpleonline/
  * The textual syntax for Ecore should have methods (eOperations), which can be left empty (for injection), or can be implemented as SDMs.    
1. Define **MOSL syntax for patterns**
  * It might make sense to clearly separate the concept of "patterns" from how they are used (e.g., embedded in story nodes).  This should pave the way for future features such as modularity features and general re-use of patterns.  
  * Clarify (1) how GV's control flow metamodel integrates patterns in the control flow, (2) which features to include in patterns (e.g., binding information, binding expressions, attribute value expressions, ...?)
1. Define **MOSL syntax for control flow**
  * Simple, but well-structured imperative control flow:  if/else/loops
  * How should patterns be integrated?  This must involve some mapping of local variables (in the story diagram) to "interface" variables of the integrated pattern?  Again we have to look carefully at GV's cf metamodel (all this might already be taken into account in the abstract syntax).
1. Create **transformation from syntax meta-model to selected semantic meta-model**
  * GV's control flow meta-model == semantic meta-model
  * via a TGG such as for MOSL TGG
  * start small and try out both directions at an early stage!
1. Work on **supporting workflow**, validation, etc. with IDE features (scoping, auto-complete, wizards)
1. Try **conversion on existing SDMs**

## The ControlFlow metamodel
( [link to PDF](https://github.com/eMoflon/emoflon/raw/master/images/ControlFlow_metamodel_2016-04-11.pdf) )

![](https://raw.githubusercontent.com/eMoflon/emoflon/master/images/ControlFlow_metamodel_2016-04-11.png)

## Example: DoubleLinkedList

```
package org.moflon.demo.doublelinkedlist;

// import x.y.z.MyClass; //<-- RK: Do we want something like this?

// Some one-line comment
/*
 * Some multi-line comment
 */ 

// RK: I guess we may assume that 'class', 'package', ... can be treated as reserved words
class List
{
    -elements-> 0..* : Node
    
    name : EString
}

class Node
{
    -next-> 0..1 : Node [opposite = prev]
    -prev-> 0..1 : Node [opposite = next]
    
    -container-<> : List
    
    label : EString
    
    void deleteNode()
    {
        // (1) Option 1: 'Anonymous' patterns
        // RK: It might be challenging to handle variables and variable scopes properly.
        #invoke {
            this : Node
            next : Node
            newNext : Node
            
            #remove this -next-> next
            #remove next -next-> newNext
            
            #add this -next-> next
            
        }
        // Option (2): Explicit invocation with parameter binding
        #invoke deleteNodePattern(this)

        return; // optional
    }
    
    #pattern deleteNodePattern (this : Node) {
        this : Node
        next : Node
        newNext : Node
        
        #del this -next-> next
        #del next -next-> newNext
        
        #add this -next-> next
    }
    
    /**
     * Inserts a node after this node
     * 
     * @param newNode the to to be inserted after this node
     * @return 'newNode'. Allows to chain invocations.
     */
    Node insertNodeAfter (newNode : Node)
    {
        #invoke {
            this : Node
            next : Node
            
            #del this -next-> next
            #add this -next-> newNode
            #add newNode -next-> next
        }
        return newNode; 
    }
    
    Node insertNodeBefore (newNode : Node)
    {
        #invoke {
            this : Node
            prev : Node
            
            #del this -prev-> prev
            #add this -prev-> newNode
            #add newNode -prev-> prev
        }
        return newNode; //Could be used to chain calls of insertNodeAfter and insertNodeBefore
    }
    
}
```