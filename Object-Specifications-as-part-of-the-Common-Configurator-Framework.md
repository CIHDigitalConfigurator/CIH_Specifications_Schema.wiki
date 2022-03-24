# Object Specifications

An object specification defines a set of allowable values and constraints for the object’s properties. This enables verification of object instances to be performed against the encoded predefined checks – determining if the instance of the object meets the specification and is valid or not. A programmatic definition of a **Specification** compatible with the **Common Configurator Framework** (CCF) can be described as follows: 

**A Specification is given by _“some conditions that some objects must respect”_.** 

From this generic definition, it follows that there has to be a way for the **Specification** to distinguish between the objects that _must comply_ with the given **Conditions** (rules) and other objects that _do not need to comply_ with those **Conditions**. In other words, there has to be a way for the Specification to **filter** the objects that must be verified.  

Once we have identified the objects that must be verified, the _Filtered Objects_, a Condition can be applied to them, and they can be _**checked**_ against this condition.  

Key to both operations, the _**filtering**_ of relevant objects and the _**checking**_ of these latter against some rules, are what we call [**Conditions**](#Conditions), explained in detail below.

## Specification schema

The Common Object Schema is developed to be language-agnostic. To achieve this, the schema for the Specifications, as well as the schema for the Conditions, is developed under the [Json-schema.org](Json-schema.org) standard. 

This means that it is possible to author CCF-compatible Specifications and objects from any programming language (not limited to C#), as long as they can be serialised to JSON compatible with the schema.

A specification needs the properties described in [its schema](https://github.com/CIHDigitalConfigurator/CIH_Specifications_Schema/blob/df6b089d0d3501a68f0fc6ea8e455279d52f552f/1_Schemas/Specification.json), which are:
- A name for the Specification
- An identifier for the Specification
- The [FilterConditions](#filterConditions)
- The [CheckConditions](#checkConditions)


### Schema compatibility verification
Any Json-schema verification tool can be used to check if JSON data is compatible with the CCF schemas. See [some examples here](https://github.com/CIHDigitalConfigurator/CIH_Specifications_Schema/wiki/Example-jsons).



## Conditions

A condition is simply a rule. Furthermore, the condition does not specify who is to respect this rule.  

By decoupling the target of the rule from the rule itself we gain two key features. First, we maximise the modularity and reusability in the framework, including the ability to very transparently identify and reference individual rules in any specification or indeed have many rules applied to the same singular target.  

Second, we can then define who is to respect some rule by using another rule to define this target. This second point is critical to enable the specificity and control of targeted specification authoring and application necessary for use at scale on complex building projects. 
 
As an example of a very simple object specification:  

_'Columns must be shorter than 3 meters'_

By decoupling the rule from the targets of the rule, we can see that this specification can be composed by two conditions: a filter condition that returns the “who” (Columns), followed by a check condition that gives the actual verification rule (shorter than). Constructing in this way we achieve the same result: 


_'is a Column' 'must be shorter than 3 meters'_
 
Thanks to this structuring, a specification can be applied to any heterogeneous set of objects. 
 

<img width="500" alt="image" src="https://user-images.githubusercontent.com/6352844/157032241-600d90e4-b0a1-4c49-9a76-8ad9a59ce522.png">


In conclusion, we can say that an Object Specification is defined as: 


> _**Object Specification = Filter Conditions + Check Conditions**_

 

This effectively can be seen as a sort of “two-step” data validation process.  


### FilterConditions


A condition that filters objects and returns the objects that should be checked as part of a Specification.

It can also be a combined set of filter conditions.

#### Example

For the Specification:
> “Columns must be shorter than 3 meters” 

The filter condition is a condition that returns the “who”, i.e. the objects that are Columns.


### CheckConditions

Conditions that verifies that the objects passed by the Filter Conditions respect some clause.

#### Example

For the Specification:
> “Columns must be shorter than 3 meters” 

The check condition here is a process that verifies that Column objects - as passed by the FilterCondition - are "shorter than 3 meters".

## Pre-defined conditions

The repository includes some schemas for specific Conditions that can be used with the CCF.

### ValueCondition
This Condition checks the value associated with a certain property of an object, which can be found under a certain property name.

See [its Json-schema](https://github.com/CIHDigitalConfigurator/CIH_Specifications_Schema/blob/df6b089d0d3501a68f0fc6ea8e455279d52f552f/1_Schemas/Conditions/ValueCondition.json).

See [the corresponding BHoM's C# implementation](https://github.com/CIHDigitalConfigurator/CIH_Toolkit/blob/41e372786004df332cf7aa7ab23463f638ade966/CIH_oM/Conditions/_Generic%20Conditions/ValueCondition.cs).

### LogicalCondition
Condition that is made by the combination of several conditions. Each condition is combined to the others using a Boolean Operator (AND/OR/NOT/etc). E.g. If AND is used, then the LogicalCondition will be considering a pass only if the an object satisfies all the given Conditions.

See [its Json-schema](https://github.com/CIHDigitalConfigurator/CIH_Specifications_Schema/blob/df6b089d0d3501a68f0fc6ea8e455279d52f552f/1_Schemas/Conditions/LogicalCondition.json).

See [the corresponding BHoM's C# implementation](https://github.com/CIHDigitalConfigurator/CIH_Toolkit/blob/41e372786004df332cf7aa7ab23463f638ade966/CIH_oM/Conditions/_Generic%20Conditions/LogicalCondition.cs).


### DomainCondition
Condition that verifies if the value of a Property of the object is within a certain domain (range).

See [its Json-schema](https://github.com/CIHDigitalConfigurator/CIH_Specifications_Schema/blob/df6b089d0d3501a68f0fc6ea8e455279d52f552f/1_Schemas/Conditions/IsInDomain.json).

See [the corresponding BHoM's C# implementation](https://github.com/CIHDigitalConfigurator/CIH_Toolkit/blob/41e372786004df332cf7aa7ab23463f638ade966/CIH_oM/Conditions/IsInDomain.cs).