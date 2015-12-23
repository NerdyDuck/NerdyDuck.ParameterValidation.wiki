# FileNameConstraint Constructor (SerializationInfo, StreamingContext)
 

Initializes a new instance of the <a href="b0686b1c-6e69-4914-7489-224d0e05e9dc">FileNameConstraint</a> class with serialized data.

**Namespace:**&nbsp;<a href="9a7ddbc6-f64e-ec80-8910-f703a2e77b3a">NerdyDuck.ParameterValidation.Constraints</a><br />**Assembly:**&nbsp;NerdyDuck.ParameterValidation (in NerdyDuck.ParameterValidation.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
protected FileNameConstraint(
	SerializationInfo info,
	StreamingContext context
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	info As SerializationInfo,
	context As StreamingContext
)
```

**C++**<br />
``` C++
protected:
FileNameConstraint(
	SerializationInfo^ info, 
	StreamingContext context
)
```


#### Parameters
&nbsp;<dl><dt>info</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">System.Runtime.Serialization.SerializationInfo</a><br />The object that holds the serialized object data.</dd><dt>context</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/t16abws5" target="_blank">System.Runtime.Serialization.StreamingContext</a><br />The contextual information about the source or destination.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>The *info* argument is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/akw26cdk" target="_blank">SerializationException</a></td><td>The constraint could not be deserialized correctly.</td></tr></table>

## See Also


#### Reference
<a href="b0686b1c-6e69-4914-7489-224d0e05e9dc">FileNameConstraint Class</a><br /><a href="76705491-700b-a30c-4b7c-fabbde557b98">FileNameConstraint Overload</a><br /><a href="9a7ddbc6-f64e-ec80-8910-f703a2e77b3a">NerdyDuck.ParameterValidation.Constraints Namespace</a><br />
