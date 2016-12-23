This page summarizes the ideas, definitions and activities around the development of MOSL-GT.
MOSL-GT (**MO**flon **S**pecification **L**anguage - **G**raph **T**ransformation) is a textual, platform-independent, open source and model-driven specification language for working with programmed graph transformation.
It is the successor of [MOSL-SDM](Discussion-on-MOSL-SDM-(deprecated)). 
MOSL-GT is developed with XText.
This wiki page serves as room for discussions and for working on concrete minimal examples.

## File extension
The file extension is .mgt this stands for **M**oflon **G**raph **T**ransformation.
In this context the file is called the "MGT-File".

# Examples

## First Example "DoubleLinkList":

This example should show the basics. 

### Concrete Syntax
```
#import "platform:/resource/org.moflon.demo.doublelinkedlist/model/Doublelinkedlist.ecore"

#package "org.moflon.demo.doublelinkedlist"

#class Node{
   #operation deleteNode() : void {
      this : Node // rkluge: Maybe we can omit this local variable and provide an implicit 'this' (as in Java/C++/...)? Actually, this is not a local (and therefore initially unbound) variable - it is *always* bound.
      #invoke deleteNode(this)
      #return // rkluge: Originally I thought that we could leave this out, but sometimes we may skip out of the control flow of a void-returning function.
   }
   
   #operation insertNodeAfter(newNode : Node) : void {
      #invoke insertNodeAfter(this : Node, newNode=newNode) //rkluge: Should we really allow to mix this?
   }

   #operation insertNodeBefore(newNode : Node) : void {
      #invoke (newNode, this) // rkluge: this is bound!
   }
}

#pattern deleteNode(this : Node) {
   this : Node {
      -- - next -> next
      ++ - next -> newNode
   }

   -- next : Node {
      -- - next -> newNode
   }

   newNode : Node
}

#pattern insertNodeAfter(this : Node, newNode : Node){
   this : Node {
      -- - next-> nextNode
      ++ - next-> newNode
   }

   newNode : Node {
      ++ - next -> nextNode
   }

   nextNode : Node
}

#pattern insertNodeBefore(this : Node, newNode : Node){
   previous : Node{
      -- - next -> this
      ++ - next -> newNode
   }

   newNode : Node {
      ++ - next -> this
   } 
}

```
### Abstract Syntax

The Basic syntax is:

#### Package
to create a reference to a package
```
#import "pathToOriginalEcore"

#package "packageNameInQualifiedName"

//classes and patterns
```

#### Class
After the creating the reference to the package the reference to the class is created by
```
#class className {
  //operations
}
```

#### Operation
In the class definition the operations can be created with:
```
#operation operationName ( parameter1 : Parametertype1, parameter2 : Parametertype2, ... ) : operationType {
  // body and pattern references
}
```

#### Body and pattern references
```
variable : VariableType // to create a Variable
//refernce patterns or flow
return result; // to return the result, uneeded for void
```
The flow will be described in the second example more specific.

In the operations the pattern will be referenced by:
```
#invoke patternName (variable1, ...) 
// creating a new variable is also possible with variable : VariableType
``` 


#### Pattern creating
Can be created in same file as classes.
```
#pattern patternName (patternParameter1 : PatternParameterType1, ...){
  objectVariable : OVType //to create a free Variable

  operator objectVariable - linkName -> anotherObjectVariable //to create, destroy or match a link variable
  //operators are ++ for create, -- for destroy and ! for a NAC
}
```

### How should it work

#### Workflow for a developer
* A developer who wants to work with MOSL-GT creates with the SampleEcoreEditor from EMF an EcoreFile
* The developer creates all classes with attributes and EReferences he/she needed.
* Then he/she creates the MOSL-GT File with the reference to the EcoreFile
* Build the MOSL-GT project
* The developer gets a new EcoreFile with injected GT-EOperations

#### Ideas, Problems and Problem Solving (FAQ Style)
##### Ecore Files
Problem: If a developer creates an EcoreFile in folder model of the project, how does prevent override issues and so on?
- In MOSL-GT a new folder called "model-gen" is created whrere the enriched ecore will be created and where from the code generator will be started.

#### Pattern Parameters
Why must the pattern parmeters be assigned by the invoke
- Reason in the Second Example


## Second Example "LeisternsLearningBox":

### Concrete Syntax
First MGT-File : Box.mgt
```
#import "platform:/resource/LearningBoxLanguage/model/LearningBoxLanguage.ecore"

#package "LearningBoxLanguage"

#class Box {
  #operation addToStringRep(card : Card) : void
  
  #operation determineNextSize() : EInt

  #operation grow() : EBoolean {
    #if(addNewPartitionBox(this)){
      #return true
    }
    #else {
      this.initializeBox()
      #return false
    }
  }

  #operation initializeBox() : EBoolean{
    #if(buildPartitions(this)){
       #return true 
    }
    #else {
       #return false
    }  
  }

  #operation toString() : EString {
    #foreach((box : Box, partition : Partition){       
       box - containedPartition -> partition
    }(this, partition : Partition)){
      #foreach(
        (partition : Partition, card : Card){
           partition : Partition{
             - card -> Card
           }
      }(partition, card : Card)){
        this.addToStringRep(card)
      }
    }
    #return this.stringRep
  }
}

#pattern addNewPartitionBox(this:Box){
  this : Box {
    - containedPartition -> firstPartitionInBox
    - containedPartition -> lastPartitionInBox
    ++ - containedPartition -> newPartition

  }

  firstPartitionInBox : Partition{
    - previous -> previousPartition
    ++ - next -> newPartition
  }

  lastPartitionInBox : Partition{
    - next -> nextPartition
    ++ - previous -> newPartition
  }

  ! nextPartition : Partition

  ! previousPartition : Partition

  ++ newPartition : Partition {
    partitionSize := this.determineNextSize()
  }
}

#pattern buildPartitions(this : Box){
  this : Box {
    - containedPartition -> onePartition
    ++ - containedPartition -> firstPartition
    ++ - containedPartition -> lastPartition
  }

  ++ firstPartition : Partition{
    ++ - next -> lastPartition
  }

  ++ lastPartition : Partition{
    ++ - previous -> firstPartition
  }  

  ! onePartition : Partition    
}
```

Second MGT-File: Partition.mgt
```
#import "platform:/resource/LearningBoxLanguage/model/LearningBoxLanguage.ecore"

#using "PartititionPatterns.mgt"

#package "LearningBoxLanguage"

#class Partition{
  #operation check(card : Card, guess : EString) : EBoolean{
    #if(checkCard(card, guess)){
      #if(penalizeCard(this:Partition, card)){
        #return false
      } 
      #else {
        #return false
      }
    }
    #else{
      #if(isFastCard(fastCard : FastCard, card)){
        #if(promoteFastCard(this,card)){
          #return true
        }
        #else{
          #return true
        }
      }
      #else{
        #if(promoteCard(this, card)){
          #return true
        }
        #else{
          #return true
        }
      }
    }
  }

  #operation empty() : void {
    #foreach(deleteCardInPartition(this : Partition))
  }

  #operation removeCard(card : Card) : Card{
    #invoke removeCardFromPartition(this : Partition, card)
    #return card
  }
}
```

Third MGT-File : PartitionPatterns.mgt
```
#import "platform:/resource/LearningBoxLanguage/model/LearningBoxLanguage.ecore"

#package "LearningBoxLanguage"

#pattern checkCard (card : Card, guess : EString){
 ... // normal Pattern stuff
}

... //other Patterns
```

# Discussion (and wishes) for Features

## Consensus
* Namespaces:
 * #package statements define the namespace of an MGT file (similar to #schemar in TGG files)
 * #using FileName can be used to include the patterns of a file that is within the same #package
 * #using fully.qualified.name.* can be used to include all patterns from a foreign #package
* Pattern invocation vs. operation invocation
 * pattern invocation always appears without a dot (if (myPattern(x))
 * operation invocation always appears with object variable (e.g., if(this.operation(x)))

## Feature requests

### Syntax
* Keep syntax minimal
  * implicit this
  * no semi-colons
* Allow for commenting
  * // single-line comment
  * /* multi-line comment */
  * /** javadoc-style comment */

## Future features

### Generate code comments: 
  * Use javadoc-style comment to generate comments into the generated code

### Additional important(!) language features:
  * abstract opertations
  * complex attribute constraints
  * complex negative application conditions ```#neg (b:Box){b-partitions->p1; p1-next->p2}(this)```
  * binding expressions: ```x = this.foo()```
  * casting/rebinding -> this : SpecialNode or card : FastCard (see handbook)
  * pure specification classes ({specification} in EA)

### Match set operations: 
  * filtering:
```
#pattern buildPartitions(this : Box){
    #invoke (this : Box, partition : Partition){       
       this - containedPartition -> partition
    }(this : Box, partition : Partition) 
      #where #count(partition.cards) > 5

    #invoke (this : Box, partition : Partition){       
       this - containedPartition -> partition
    }(this : Box, partition : Partition) 
      #where this.myMethod(partition) > 5
}
```

## Development notes on the new build process

* Compared to the SDM-based build process, we have to modify *(2) Validate metamodel* in the *MoflonCodeGenerator* class
* The invoked *DemoclesValidationTask* class attaches to each EOperation that has a root Activity an adapter with extension *.cf* (for the control flow).
* Our task is now to extract the control flow from our *mgt* files instead of validating an SD.
* During the code generation phase (*(6) Generate code* in MoflonCodeGenerator), the *DemoclesClassGeneratorAdapter* is invoked for translating the control flow and pattern matching code into Java code.
* We still have to find out, how exactly the different types of patterns are constructed.