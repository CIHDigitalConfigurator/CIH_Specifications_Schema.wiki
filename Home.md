
# Conditions

A condition is simply a rule. Furthermore, the condition does not specify who is to respect this rule.  

By decoupling the target of the rule from the rule itself we gain two key features. First, we maximise the modularity and reusability in the framework, including the ability to very transparently identify and reference individual rules in any specification or indeed have many rules applied to the same singular target.  

Second, we can then define who is to respect some rule by using another rule to define this target. This second point is critical to enable the specificity and control of targeted specification authoring and application necessary for use at scale on complex building projects. 
 
As an example of a very simple object specification:  

“Columns must be shorter than 3 meters” 

By decoupling the rule from the targets of the rule, we can see that this specification can be composed by two conditions: a filter condition that returns the “who” (Columns), followed by a check condition that gives the actual verification rule (shorter than). Constructing in this way we achieve the same result: 


“is a Column” “must be shorter than 3 meters” 
 
Thanks to this structuring, a specification can be applied to any heterogeneous set of objects. 
 

<img width="350" alt="image" src="https://user-images.githubusercontent.com/6352844/157032241-600d90e4-b0a1-4c49-9a76-8ad9a59ce522.png">


In conclusion, we can say that an Object Specification is defined as: 


> Object Specification = Filter Conditions + Check Conditions 

 

This effectively can be seen as a sort of “two-step” data validation process.  


## FilterConditions


A condition that filters objets and returns the objects that should be checked as part of a Specification.

It can also be a combined set of filter conditions.

### Example

For the Specification:
> “Columns must be shorter than 3 meters” 

The filter condition is a condition that returns the “who”, i.e. the objects that are Columns.


## CheckConditions

Conditions that verifies that the objects passed by the Filter Conditions respect some clause.

### Example

For the Specification:
> “Columns must be shorter than 3 meters” 

The check condition here is a process that verifies that Column objects - as passed by the FilterCondition - are "shorter than 3 meters".

