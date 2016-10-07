This page summarizes the ideas, definitions and activities around the development of MOSL-GT.

# Preamble
MOSL-GT is a graph transformation language and stand for **MO**flon **S**yntactical **L**anguage - **G**raph **T**ransformation. It is the successor of [MOSL-SDM](Discussion-on-MOSL-SDM-(deprecated)). It aims to be a textual language which is platform independent, open source and model-driven. The tool to develop MOSL-GT is XText.

# Examples

## First Example "DoubleLinkList":

This example should show the basics. 

### Concrete Syntax
```
#import "platform:/resource/org.moflon.demo.doublelinkedlist/model/Doublelinkedlist.ecore"

#package "org.moflon.demo.doublelinkedlist"

#class Node{
   #operation deleteNode() : void {
      this : Node
      #invoke deleteNode(this=this)
      return; //optional for void
   }
   
   #operation insertNodeAfter(newNode : Node) : void {
      #invoke insertNodeAfter(this=this : Node, newNode=newNode)
   }

   #operation insertNodeBefore(newNode : Node) : void {
      #invoke insertNodeBefore(newNode=newNode, this=this : Node)
   }
}

#pattern deleteNode(this : Node) {
  -- next : Node
  newNode : Node

  -- this - next -> next
  -- next - next -> newNode
}

#pattern insertNodeAfter(this : Node, newNode : Node){
  nextNode : Node

  -- this - next -> nextNode
  ++ this - next -> newNode
  ++ newNode - next -> nextNode
}

#pattern insertNodeBefore(this : Node, newNode : Node){
  previous : Node

  -- previous - next -> this
  ++ previous - next -> newNode
  ++ newNode - next -> this 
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
#invoke patternName (patternParameter1 = variable1, ...) 
// creating a new variable is also possible with patternParameter = variable : VariableType
``` 


#### Pattern creating
Can be created in same file as classes.
```
#pattern patternName (patternParameter1 : PatternParameterType1, ...){
  objectVariable : OVType //to create a free Variable

  operator objectVariable - linkName -> anotherObjectVariable //to create, destroy or match a link variable
}
```

### How should it work

 
