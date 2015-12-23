# ParameterValidationException Constructor (String)
 

Initializes a new instance of the <a href="0d84d4e3-91df-3a47-c234-ea5141382631">ParameterValidationException</a> class with a specified error message.

**Namespace:**&nbsp;<a href="2ea43af0-5fd5-7b7d-7c5f-965bc715757b">NerdyDuck.ParameterValidation</a><br />**Assembly:**&nbsp;NerdyDuck.ParameterValidation (in NerdyDuck.ParameterValidation.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public ParameterValidationException(
	string message
)
```

**VB**<br />
``` VB
Public Sub New ( 
	message As String
)
```

**C++**<br />
``` C++
public:
ParameterValidationException(
	String^ message
)
```


#### Parameters
&nbsp;<dl><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The message that describes the error.</dd></dl>

## Remarks
This constructor initializes the <a href="http://msdn2.microsoft.com/en-us/library/9btwf6wk" target="_blank">Message</a> property of the new instance using the value of the *message* parameter. The content of the message parameter is intended to be understood by humans. The caller of this constructor is required to ensure that this string has been localized for the current system culture.

## See Also


#### Reference
<a href="0d84d4e3-91df-3a47-c234-ea5141382631">ParameterValidationException Class</a><br /><a href="7ec76021-d248-74ae-cc27-7a54712a0de0">ParameterValidationException Overload</a><br /><a href="2ea43af0-5fd5-7b7d-7c5f-965bc715757b">NerdyDuck.ParameterValidation Namespace</a><br />
