# ParameterValidator.Validate Method (Object, ParameterDataType, IReadOnlyList(Constraint), String, String)
 

Validates a value according to the specified constraints, and throws an exception, if a validation error was found.

**Namespace:**&nbsp;<a href="2ea43af0-5fd5-7b7d-7c5f-965bc715757b">NerdyDuck.ParameterValidation</a><br />**Assembly:**&nbsp;NerdyDuck.ParameterValidation (in NerdyDuck.ParameterValidation.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public void Validate(
	Object value,
	ParameterDataType dataType,
	IReadOnlyList<Constraint> constraints,
	string memberName,
	string displayName
)
```

**VB**<br />
``` VB
Public Sub Validate ( 
	value As Object,
	dataType As ParameterDataType,
	constraints As IReadOnlyList(Of Constraint),
	memberName As String,
	displayName As String
)
```

**C++**<br />
``` C++
public:
void Validate(
	Object^ value, 
	ParameterDataType dataType, 
	IReadOnlyList<Constraint^>^ constraints, 
	String^ memberName, 
	String^ displayName
)
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />The value to validate.</dd><dt>dataType</dt><dd>Type: <a href="6575758d-3df2-4465-adfd-8fed94d84b74">NerdyDuck.ParameterValidation.ParameterDataType</a><br />The data type of *value*.</dd><dt>constraints</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/hh192385" target="_blank">System.Collections.Generic.IReadOnlyList</a>(<a href="40f312a6-0626-72a6-c722-3500960e3c10">Constraint</a>)<br />A list of <a href="40f312a6-0626-72a6-c722-3500960e3c10">Constraint</a>s to validate *value* against.</dd><dt>memberName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the property or control containing the *value* to validate.</dd><dt>displayName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The display name of the control that contains or displays the *value* to validate. May be a null reference (`Nothing` in Visual Basic).</dd></dl>

## See Also


#### Reference
<a href="18fd4276-b41a-a9a0-d17b-d2f3dbe8e24c">ParameterValidator Class</a><br /><a href="7c6ba7af-a05a-af90-db6f-b78873855d86">Validate Overload</a><br /><a href="2ea43af0-5fd5-7b7d-7c5f-965bc715757b">NerdyDuck.ParameterValidation Namespace</a><br />
