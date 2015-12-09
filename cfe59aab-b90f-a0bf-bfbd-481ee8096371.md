# TypeConstraint Methods
 

The <a href="14f9e1cc-545d-d9fe-8795-f9a16796c724">TypeConstraint</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](protmethod.gif "Protected method")</td><td><a href="d1148e1c-68fa-b840-48de-4b506e549fe0">AssertDataType(ParameterDataType, ParameterDataType)</a></td><td>
Checks if the specified data type is supported by the <a href="40f312a6-0626-72a6-c722-3500960e3c10">Constraint</a>.
 (Inherited from <a href="40f312a6-0626-72a6-c722-3500960e3c10">Constraint</a>.)</td></tr><tr><td>![Protected method](protmethod.gif "Protected method")</td><td><a href="295796d9-42c4-9e01-f6be-e4db03e4df7b">AssertDataType(ParameterDataType, ParameterDataType[])</a></td><td>
Checks if the specified data type is supported by the <a href="40f312a6-0626-72a6-c722-3500960e3c10">Constraint</a>.
 (Inherited from <a href="40f312a6-0626-72a6-c722-3500960e3c10">Constraint</a>.)</td></tr><tr><td>![Public method](pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](pubmethod.gif "Public method")</td><td><a href="828de80f-1c60-3988-f82b-49aeec36e5c8">GetObjectData</a></td><td>
Sets the <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> with information about the <a href="40f312a6-0626-72a6-c722-3500960e3c10">Constraint</a>.
 (Overrides <a href="7872267f-71ab-b216-6e6e-f8b6f2c58412">Constraint.GetObjectData(SerializationInfo, StreamingContext)</a>.)</td></tr><tr><td>![Protected method](protmethod.gif "Protected method")</td><td><a href="4446ba20-f278-975f-62c8-033f176d9faf">GetParameters</a></td><td>
Adds the parameters of the constraint to a list of strings.
 (Overrides <a href="8256da8b-95c4-ef44-dc54-2b08b590419b">Constraint.GetParameters(IList(String))</a>.)</td></tr><tr><td>![Public method](pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](protmethod.gif "Protected method")</td><td><a href="d4fa9784-2893-8a5f-add0-f033f762c395">OnValidation</a></td><td>
When implemented by a deriving class, checks that the provided value is within the bounds of the constraint.
 (Overrides <a href="1446264b-f492-c881-b23a-4aa53517d5dc">Constraint.OnValidation(IList(ParameterValidationResult), Object, ParameterDataType, String, String)</a>.)</td></tr><tr><td>![Protected method](protmethod.gif "Protected method")</td><td><a href="0f5ad55b-ab78-bf97-4bcf-eada331b5b87">SetParameters</a></td><td>
Sets the parameters that the <a href="40f312a6-0626-72a6-c722-3500960e3c10">Constraint</a> requires to work.
 (Overrides <a href="17f5d4c4-b269-dd26-7ff1-ca4652466e17">Constraint.SetParameters(IReadOnlyList(String), ParameterDataType)</a>.)</td></tr><tr><td>![Public method](pubmethod.gif "Public method")</td><td><a href="320f94a1-9bbc-9bee-35da-7a6080ddfe06">ToString</a></td><td>
Returns a string that represents the current <a href="40f312a6-0626-72a6-c722-3500960e3c10">Constraint</a>.
 (Inherited from <a href="40f312a6-0626-72a6-c722-3500960e3c10">Constraint</a>.)</td></tr><tr><td>![Public method](pubmethod.gif "Public method")</td><td><a href="ed0696be-d07a-ca89-11e5-9099ee9b7f54">Validate(Object, ParameterDataType, String)</a></td><td>
Checks that the provided value is within the bounds of the constraint.
 (Inherited from <a href="40f312a6-0626-72a6-c722-3500960e3c10">Constraint</a>.)</td></tr><tr><td>![Public method](pubmethod.gif "Public method")</td><td><a href="149d43c1-d05d-c49d-b0e5-23bf67db4051">Validate(Object, ParameterDataType, String, String)</a></td><td>
Checks that the provided value is within the bounds of the constraint.
 (Inherited from <a href="40f312a6-0626-72a6-c722-3500960e3c10">Constraint</a>.)</td></tr></table>&nbsp;
<a href="#typeconstraint-methods">Back to Top</a>

## See Also


#### Reference
<a href="14f9e1cc-545d-d9fe-8795-f9a16796c724">TypeConstraint Class</a><br /><a href="9a7ddbc6-f64e-ec80-8910-f703a2e77b3a">NerdyDuck.ParameterValidation.Constraints Namespace</a><br />
