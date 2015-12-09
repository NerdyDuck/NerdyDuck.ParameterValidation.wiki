# NerdyDuck.ParameterValidation namespaces
 

The NerdyDuck.ParameterValidation library contains 2 namespaces. The *NerdyDuck.ParameterValidation* namespace contains the classes necessary to serialize and deserialize arvitrary values, and to validate the values using constraints. The *NerdyDuck.ParameterValidation.Constraints* namespace contains a set of constraint classes to validate values of a range of data types.


## Namespaces
&nbsp;<table><tr><th>Namespace</th><th>Description</th></tr><tr><td><a href="2ea43af0-5fd5-7b7d-7c5f-965bc715757b">NerdyDuck.ParameterValidation</a></td><td>
The *NerdyDuck.ParameterValidation* namespace contains the classes necessary to validate and serialize. The `ParameterValidator` class lets you apply one or more constraints derived from the `Constraint` class to an arbitrary value to determine if the value complies to the set of constraints. The supported types of values can be found in the `ParameterDataType` enumeration. The `ConstraintParser` class reads a set of constraints in a string and generates a list of objects derived from `Constraint`. The class also provides a method to serialize a list of constraints into a string. The `ParameterConvert` class provides methods to serialize and deserialize values, in most cases using the `System.Xml.XmlConvert` class.</td></tr><tr><td><a href="9a7ddbc6-f64e-ec80-8910-f703a2e77b3a">NerdyDuck.ParameterValidation.Constraints</a></td><td>
The *NerdyDuck.ParameterValidation.Constraints* namespace contains a set of classes derived from `Constraint` to validate values of one or several data types, e.g. the `MinimumValueConstraint` can assert that a value of any of the integer types or the decimal type, has at least the minimum value specified in the constraint. Consult the descriptions of the specific constraint for a list of supported data types.</td></tr></table>&nbsp;
