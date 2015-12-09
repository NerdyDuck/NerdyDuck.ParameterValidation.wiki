# LengthConstraint.SetParameters Method 
 

Sets the parameters that the <a href="40f312a6-0626-72a6-c722-3500960e3c10">Constraint</a> requires to work.

**Namespace:**&nbsp;<a href="9a7ddbc6-f64e-ec80-8910-f703a2e77b3a">NerdyDuck.ParameterValidation.Constraints</a><br />**Assembly:**&nbsp;NerdyDuck.ParameterValidation (in NerdyDuck.ParameterValidation.dll) Version: 1.0.1.0 (1.0.1.0)

## Syntax

**C#**<br />
``` C#
protected override void SetParameters(
	IReadOnlyList<string> parameters,
	ParameterDataType dataType
)
```

**VB**<br />
``` VB
Protected Overrides Sub SetParameters ( 
	parameters As IReadOnlyList(Of String),
	dataType As ParameterDataType
)
```

**C++**<br />
``` C++
protected:
virtual void SetParameters(
	IReadOnlyList<String^>^ parameters, 
	ParameterDataType dataType
) override
```


#### Parameters
&nbsp;<dl><dt>parameters</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/hh192385" target="_blank">System.Collections.Generic.IReadOnlyList</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />A enumeration of string parameters.</dd><dt>dataType</dt><dd>Type: <a href="6575758d-3df2-4465-adfd-8fed94d84b74">NerdyDuck.ParameterValidation.ParameterDataType</a><br />The data type that the constraint needs to restrict.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>CodedArgumentNullException</td><td>*parameters* is a null reference (`Nothing` in Visual Basic).</td></tr><tr><td>CodedArgumentOutOfRangeException</td><td>*dataType* is <a href="6575758d-3df2-4465-adfd-8fed94d84b74">None</a>.</td></tr><tr><td><a href="b7d35425-6fea-051c-9aa5-d2ca90349147">ConstraintConfigurationException</a></td><td>*parameters* contains no elements, or an invalid element.</td></tr></table>

## See Also


#### Reference
<a href="27730ad8-f760-43fe-24a0-9d7cd25bf051">LengthConstraint Class</a><br /><a href="9a7ddbc6-f64e-ec80-8910-f703a2e77b3a">NerdyDuck.ParameterValidation.Constraints Namespace</a><br />
