### NerdyDuck.ParameterValidation Wiki
# Constraints and data types

This document explains the logic of the constraints contained in the library, and the available data types that can be validated using constraints.

In this document:
- [Data types](#DataTypes)
  - [Boolean](#DataTypeBoolean)
  - [Byte arrays](#DataTypeBytes)
  - [DateTimeOffset](#DataTypeDateTimeOffset)
  - [Decimal](#DataTypeDecimal)
  - [Enumerations](#DataTypeEnum)
  - [Guid](#DataTypeGuid)
  - [Integer types](#DataTypeInt)
  - [String](#SataTypeString)
  - [TimeSpan](#DataTypeTimeSpan)
  - [Uri](#DataTypeTimeUri)
  - [Version](#DataTypeVersion)
  - [XML data](#DataTypeXml)
- [Constraints](#Constraints)
  - [[Null]](#NullConstraint)
  - [[AllowedScheme]](#AllowedSchemeConstraint)
  - [[CharSet]](#CharacterSetConstraint)
  - [[Database]](#DatabaseConstraint)
  - [[DecimalPlaces]](#DecimalPlacesConstraint)
  - [[Encrypted]](#EncryptedConstraint)
  - [[Endpoint]](#EndpointConstraint)
  - [[FileName]](#FileNameConstraint)
  - [[Host]](#HostNameConstraint)
  - [[Length]](#LengthConstraint)
  - [[Lowercase]](#LowercaseConstraint)
  - [[MaxLength]](#MaximumLengthConstraint)
  - [[MaxValue]](#MaximumValueConstraint)
  - [[MinLength]](#MinimumLengthConstraint)
  - [[MinValue]](#MinimumValueConstraint)
  - [[Password]](#PasswordConstraint)
  - [[Path]](#PathConstraint)
  - [[Regex]](#RegexConstraint)
  - [[Step]](#StepConstraint)
  - [[Type]](#TypeConstraint)
  - [[Uppercase]](#UppercaseConstraint)
  - [[Values]](#EnumValuesConstraint)

### <a href="#DataTypes"></a>Data types
The *NerdyDuck.ParameterValidation* library supports the validation and serialization of all primitive data types, and a number of very common structures and classes. All supported types are listed in the [`ParameterDataType`](6575758d-3df2-4465-adfd-8fed94d84b74) enumeration in the *NerdyDuck.ParameterValidation** namespace.

#### <a href="#DataTypeBoolean"></a>Boolean

The usual Boolean value (bool in C#).

**Enumeration:** ParameterDataType.Boolean
**.Net Type:** [System.Boolean](http://msdn2.microsoft.com/en-us/library/a28wyd50)
**Serialization:** Values are serialized as 'true' or 'false', using [`System.Xml.XmlConvert`](https://msdn.microsoft.com/en-us/library/system.xml.xmlconvert).
**Supported constraints:**
- [[Null]](#NullConstraint)
- [[Database]](#DatabaseConstraint)
- [[Encrypted]](#EncryptedConstraint)

#### <a href="#DataTypeBytes"></a>Bye arrays

An array of bytes with arbitrary length. Empty arrays are supported.

**Enumeration:** ParameterDataType.Bytes
**.Net Type:** [System.Byte[]](http://msdn2.microsoft.com/en-us/library/yyb1w04y)
**Serialization:** Values are serialized as a base-64 string, using [`System.Convert`](https://msdn.microsoft.com/en-us/library/system.convert).
**Supported constraints:**
- [[Null]](#NullConstraint)
- [[Database]](#DatabaseConstraint)
- [[Encrypted]](#EncryptedConstraint)
- [[Length]](#LengthConstraint)
- [[MinLength]](#MinimumLengthConstraint)
- [[MaxLength]](#MaximumLengthConstraint)

#### <a href="#DataTypeDateTimeOffset"></a>DateTimeOffset

A date and time, relative to Coordinated Universal Time (UTC).

**Enumeration:** ParameterDataType.DateTimeOffset
**.Net Type:** [System.DateTimeOffset](http://msdn2.microsoft.com/en-us/library/bb341783)
**Serialization:** Values are serialized as a ISO 8601 conform string, using [`System.Xml.XmlConvert`](https://msdn.microsoft.com/en-us/library/system.xml.xmlconvert).
**Supported constraints:**
- [[Null]](#NullConstraint)
- [[Database]](#DatabaseConstraint)
- [[Encrypted]](#EncryptedConstraint)
- [[MinValue]](#MinimumValueConstraint)
- [[MaxValue]](#MaximumValueConstraint)

#### <a href="#DataTypeDecimal"></a>Decimal

A high-precision floating-point data type.

**Enumeration:** ParameterDataType.Decimal
**.Net Type:** [System.Decimal](http://msdn2.microsoft.com/en-us/library/1k2e8atx)
**Serialization:** Values are serialized to a culture invariant string, using [`System.Xml.XmlConvert`](https://msdn.microsoft.com/en-us/library/system.xml.xmlconvert).
**Supported constraints:**
- [[Null]](#NullConstraint)
- [[Database]](#DatabaseConstraint)
- [[DecimalPlaces]](#DecimalPlacesConstraint)
- [[Encrypted]](#EncryptedConstraint)
- [[MinValue]](#MinimumValueConstraint)
- [[MaxValue]](#MaximumValueConstraint)
- [[Step]](#StepConstraint)

#### <a href="#DataTypeEnum"></a>Enumerations

All enumerations based on integer types are supported, including enumeration with the [`Flags`](https://msdn.microsoft.com/en-US/LIBRARY/system.flagsattribute) attribute.

**Enumeration:** ParameterDataType.Enum
**Serialization:** Values are serialized into the string representations of their integer values, using [`System.Xml.XmlConvert`](https://msdn.microsoft.com/en-us/library/system.xml.xmlconvert). The advantage of this representation instead of the enumeration value names is a smaller requirement to storage space, even with many flag values (e.g. a maximum of 11 characters for the usual Int32-based enumerations).
**Supported constraints:**
- [[Null]](#NullConstraint)
- [[Database]](#DatabaseConstraint)
- [[Encrypted]](#EncryptedConstraint)
- [[Type]](#TypeConstraint)
- [[Values]](#EnumValuesConstraint)

#### <a href="#DataTypeGuid"></a>Guid

A 16-byte globally unique identifier.

**Enumeration:** ParameterDataType.Guid
**.Net Type:** [System.Guid](http://msdn2.microsoft.com/en-us/library/cey1zx63)
**Serialization:** Values are serialized as a standard GUID string without surrounding braces, using [`System.Xml.XmlConvert`](https://msdn.microsoft.com/en-us/library/system.xml.xmlconvert).
**Supported constraints:**
- [[Null]](#NullConstraint)
- [[Database]](#DatabaseConstraint)
- [[Encrypted]](#EncryptedConstraint)


#### <a href="#DataTypeInt"></a>Integer types

All signed and unsigned integer data types available in .Net.

**Enumeration & .Net type:**
- ParameterDataType.Byte - [System.Byte](http://msdn2.microsoft.com/en-us/library/yyb1w04y)
- ParameterDataType.Int16 - [System.Int16](http://msdn2.microsoft.com/en-us/library/yyb1w04y)
- ParameterDataType.Int32 - [System.Int32](http://msdn2.microsoft.com/en-us/library/yyb1w04y)
- ParameterDataType.Int64 - [System.Int64](http://msdn2.microsoft.com/en-us/library/yyb1w04y)
- ParameterDataType.SignedByte - [System.SByte](http://msdn2.microsoft.com/en-us/library/yyb1w04y)
- ParameterDataType.UInt16 - [System.UInt16](http://msdn2.microsoft.com/en-us/library/yyb1w04y)
- ParameterDataType.UInt32 - [System.UInt32](http://msdn2.microsoft.com/en-us/library/yyb1w04y)
- ParameterDataType.UInt64 - [System.UInt64](http://msdn2.microsoft.com/en-us/library/yyb1w04y)

**Serialization:** Values are serialized as a standard integer string using [`System.Xml.XmlConvert`](https://msdn.microsoft.com/en-us/library/system.xml.xmlconvert).
**Supported constraints:**
- [[Null]](#NullConstraint)
- [[Database]](#DatabaseConstraint)
- [[Encrypted]](#EncryptedConstraint)
- [[MinValue]](#MinimumValueConstraint)
- [[MaxValue]](#MaximumValueConstraint)
- [[Step]](#StepConstraint)

#### <a href="#DataTypeString"></a>String

A unicode string.

**Enumeration:** ParameterDataType.String
**.Net Type:** [System.String](https://msdn.microsoft.com/en-us/library/system.string)
**Serialization:** No serialization necessary. It is assumed that the data store that persists the values is either supports Unicode directly, or has a method of converting Unicode (e.g. UTF-8).
**Supported constraints:**
- [[Null]](#NullConstraint)
- [[CharSet]](#CharacterSetConstraint)
- [[Database]](#DatabaseConstraint)
- [[Encrypted]](#EncryptedConstraint)
- [[EndPoint]](#EndPointConstraint)
- [[FileName]](#FileNameConstraint)
- [[HostName]](#HostNameConstraint)
- [[Length]](#LengthConstraint)
- [[Lowercase]](#LowercaseConstraint)
- [[MaxLength]](#MaximumLengthConstraint)
- [[MinLength]](#MinimumLengthConstraint)
- [[Password]](#PasswordConstraint)
- [[Path]](#PathConstraint)
- [[Regex]](#RegexConstraint)
- [[Uppercase]](#UppercaseConstraint)

#### <a href="#DataTypeTimeSpan"></a>TimeSpan

A time span structure.

**Enumeration:** ParameterDataType.TimeSpan
**.Net Type:** [System.TimeSpan](http://msdn2.microsoft.com/en-us/library/269ew577)
**Serialization:** Values are serialized as XML-conform time span, using [`System.Xml.XmlConvert`](https://msdn.microsoft.com/en-us/library/system.xml.xmlconvert).
**Supported constraints:**
- [[Null]](#NullConstraint)
- [[Database]](#DatabaseConstraint)
- [[Encrypted]](#EncryptedConstraint)
- [[MinValue]](#MinimumValueConstraint)
- [[MaxValue]](#MaximumValueConstraint)

#### <a href="#DataTypeTimeUri"></a>Uri

A URI (Uniform Resource Identifier)

**Enumeration:** ParameterDataType.Uri
**.Net Type:** [System.Uri](http://msdn2.microsoft.com/en-us/library/txt7706a)
**Serialization:** Values are serialized as standard URI strings.
**Supported constraints:**
- [[Null]](#NullConstraint)
- [[AllowedScheme]](#AllowedSchemeConstraint)
- [[Database]](#DatabaseConstraint)
- [[Encrypted]](#EncryptedConstraint)
- [[MaxLength]](#MaximumLengthConstraint)
- [[MinLength]](#MinimumLengthConstraint)

#### <a href="#DataTypeTimeVersion"></a>Version

A version structure.

**Enumeration:** ParameterDataType.Version
**.Net Type:** [System.Uri](http://msdn2.microsoft.com/en-us/library/hdxyt63s)
**Serialization:** Values are serialized as normal version strings with 2 to 4 components, depending on number of components set in the Version structure.
**Supported constraints:**
- [[Null]](#NullConstraint)
- [[Database]](#DatabaseConstraint)
- [[Encrypted]](#EncryptedConstraint)
- [[MinValue]](#MinimumValueConstraint)
- [[MaxValue]](#MaximumValueConstraint)

#### <a href="#DataTypeTimeXml"></a>XML data

The XML data type is quite different to all other data types. It can represent any object that can be serialized into XML data. If you try to serialize an object using either [`ParameterConvert.ToXml`](9616daf8-dd19-a388-bbd0-c2e167610318) or [`ParameterConvert.ToString(Object, ParameterDataType, IList&ltConstraint&gt;)`](c571d2e1-7ccb-a25f-6936-613476cde2d2), a [`XmlSerializer`](https://msdn.microsoft.com/en-us/library/system.xml.serialization.xmlserializer) is used to create an XML string. Likewise, if you use either [`ParameterConvert.FromXml`](1f6168cc-cacd-7584-8a02-460d96e9f79f), or [`ParameterConvert.ToDataType`](4b242047-5017-498c-2161-28f426df88dd) with a [`TypeConstraint`](#TypeConstraint] describing the type of the object, a [`XmlSerializer`](https://msdn.microsoft.com/en-us/library/system.xml.serialization.xmlserializer) is used to deserialize the object.

**Enumeration:** ParameterDataType.Xml
**Supported constraints:**
- [[Null]](#NullConstraint)
- [[Encrypted]](#EncryptedConstraint)
- [[Type]](#TypeConstraint)

### <a href="#Constraints"></a>Constraints
The constraint classes in the *NerdyDuck.ParameterValidation.Constraints* namespace are the core of the library. They are used for three purposes:

#### Validation
As all constraints are derived from the [`Constraint`](40f312a6-0626-72a6-c722-3500960e3c10) class, they expose the [`Validate`](149d43c1-d05d-c49d-b0e5-23bf67db4051) method, that takes a value appropriate to the constraint and validates it, returning one or more [`ParameterValidationResult`s](6a578de9-9c23-8856-1485-49693286745d), if the constraint's rules were violated. This method can be used on its own, but it is better suited to be used by the [`ParameterValidator`](18fd4276-b41a-a9a0-d17b-d2f3dbe8e24c) class. The validator's [`GetValidationResult`](161fb2f3-9cfa-0cec-0593-27bc439e339c), [`IsValid`](33f42e4e-3dcb-0500-bb7c-2cd0f7cd407a) and [`Validate`](a8e13dac-0f68-e26c-b70d-8cecaa6eddb6) methods take a list of constraints that are used to validate the specified value. That way you can easily check a value with a complex set of constraints, and get either a Boolean value, an exception, or a list of validation results, depending on the method you use.

#### Serialization
Some constraints like the [[Encrypted]](#EncryptedConstraint) and [[Type]](#TypeConstraint) constraint are not used during validation; instead, they modify the behavior during serialization and deserialization, if you use the [`ParameterConvert.ToDataType`](4b242047-5017-498c-2161-28f426df88dd) and [`ParameterConvert.ToString(Object, ParameterDataType, IList&lt;Constraint&gt;)`](c571d2e1-7ccb-a25f-6936-613476cde2d2) methods. For example, if the [[Encrypted]](#EncryptedConstraint) constraint is a part of the specified constraints, the value is encrypted during serialization, and decrypted again during deserialization.

#### Visualization
A number of constraints like the [[Database]](#DatabaseConstraint), [[Password]](#PasswordConstraint) or [[Step]](#StepConstraint) constraint have no functionality of its own. They are thought as a hint for a user interface displaying a value that is related to the constraint. The constraints could be stored alongside the values and then be read by a user interface application, or a data model used in a MVVM scenario may decorate its properties using the [`ConstraintAttribute`](2478dda7-c4ec-6d4c-8824-44c8a9830091) class. So, if a value has the [[Password]](#PasswordConstraint) property attached to it, a user interface may display the value in a password box (hiding the actual text).

#### <a href="#NullConstraint"></a>[Null]
**Class:** [NullConstraint](ccb182d9-e862-0ba9-4190-a93ac498d888)
**Textual representation:** [Null]
**Supported data types:** All

The [Null] constraint allows a value to be `null`. If the [Null] constraint is not specified, the [`ParameterValidator`](18fd4276-b41a-a9a0-d17b-d2f3dbe8e24c) considers a `null` value as an error.

This constraint is handled a bit different by the `ParameterValidator` than other constraints. If the `ParameterValidator` encounters a `null` value, if checks the provided constraints for a [Null] constraint. If the constraint is not present, a `ParameterValidationResult` created and returned. In any case, the validation is finished without validating any other constraints.

#### <a href="#AllowedSchemeConstraint"></a>[AllowedScheme]
**Class:** [AllowedSchemeConstraint](81ead899-b96f-98f6-6d44-e930b9a24496)
**Textual representation:** [AllowedScheme(scheme [, scheme ...])]
**Supported data types:** Uri

This constraint checks the `Scheme` property of a [`Uri`](http://msdn2.microsoft.com/en-us/library/txt7706a) against a list of allowed schemes (that usually specifies a protocol). So, [AllowedScheme(https)] would only allow an URL specifying the HTTPS protocol, but not HTTP or FTP, while [AllowedScheme(http, https)] would allow any HTTP protocol (secure or not), but not FTP or anything else. Any string may be used as a scheme, no restrictions are applied.

#### <a href="#CharacterSetConstraint"></a>[CharSet]
**Class:** [CharacterSetConstraint](92514048-aecc-58b4-98d9-c3e09cd6e6f9)
**Textual representation:** [CharSet(characterset)]
**Supported data types:** String

This constraint checks that a string only contains characters that are part of the specified character set. The supported character sets are specified in the [`CharacterSetConstraint.CharSet`](9552fc66-5c71-257c-b048-a0d731a80f33) enumeration. For example, a [CharSet(Ascii)] constraint would accept the string "Hello World!", but not "Hej v&auml;rlden", due to the umlaut.

#### <a href="#DatabaseConstraint"></a>[Database]
**Class:** [DatabaseConstraint](a8aa4a6b-a2fc-8048-f9b0-2b52393344e5)
**Textual representation:** [Database(entity [,keyproperty;, [displayproperty]])]
**Supported data types:** All

The [Database] constraint has no validating capabilities, but is thought as a hint for user interfaces. It specifies the source of possible data values, that may be displayed in e.g. a combo box or list box. The first parameter specifies the source entity, e.g. a database table or view, or a data model class. The second parameter contains the name of the property (or column) that contains the actual value to store, usually a key, while the third parameter may contain the name of the property that contains the value to display instead of the key value. Only the first parameter is mandatory. So the constraint [Database(Countries,CountryId,Name)] gives a hint to show the property as a combo box with all values from the table 'Countries', storing the value of column 'CountryId', but displaying column 'Name' in the combo box.

#### <a href="#DecimalPlacesConstraint"></a>[DecimalPlaces]
**Class:** [DecimalPlacesConstraint](587da9a0-6168-e306-1a32-07bfe0f2796f)
**Textual representation:** [DecimalPlaces(places)]
**Supported data types:** Decimal

The [Database] constraint has no validating capabilities, but is thought as a hint for user interfaces. It specifies the number of decimal places to show when displaying a floating-point value. So, [DecimalPlaces(1)] would display the value of 123.456 as "123.5" (if it is rounded correctly). If you specify no number of places (just [DecimalPlaces]), the default number of places is 2.

#### <a href="#EncryptedConstraint"></a>[Encrypted]
**Class:** [EncryptedConstraint](10fa051d-7350-07da-9842-9159aa98bdbb)
**Textual representation:** [Encrypted]
**Supported data types:** All

The [Encrypted] constraint has no validating capabilities, but is used during serialization (if you use the [`ParameterConvert.ToDataType`](4b242047-5017-498c-2161-28f426df88dd) and [`ParameterConvert.ToString(Object, ParameterDataType, IList&lt;Constraint&gt;)`](c571d2e1-7ccb-a25f-6936-613476cde2d2) methods). A value with this constraint is encrypted during serialization using the [`ParameterConvert.Encrypt`](dc99dd1b-4ee9-b047-89f7-709413d44563) method, which returns base-64 encoded data. When deserializing, the corresponding [`ParameterConvert.Decrypt`](e9ab16b6-036c-2f0e-e1b8-a419657d81c1) method is used.
:exclamation: **Note:** This is only a simple symmetric encryption using a static key. It is meant as an additional hurdle to read sensitive data from a settings file or similar. By no means does this method provide high or 'total' security.

#### <a href="#EndpointConstraint"></a>[Endpoint]
**Class:** [EndpointConstraint](60d1d668-a3fc-9304-5db6-dbfc53010fcd)
**Textual representation:** [Endpoint]
**Supported data types:** String

This constraint checks if a string is a valid IP endpoint, that is an IPv4 or IPv6 address, a DNS name or a machine name, optionally accompanied by a port number, e.g. "www.contoso.com:80" or "localhost" or "192.168.0.42:2710". The host name is checked using the [`Uri.CheckHostName`](https://msdn.microsoft.com/en-us/library/system.uri.checkhostname) method.

#### <a href="#FileNameConstraint"></a>[FileName]
**Class:** [FileNameConstraint](b0686b1c-6e69-4914-7489-224d0e05e9dc)
**Textual representation:** [FileName]
**Supported data types:** String

This constraint checks if a string contains characters not suitable for a file name. The list of invalid characters is retrieved from [`Path.GetInvalidFileNameChars`](https://msdn.microsoft.com/en-us/library/system.io.path.getinvalidfilenamechars). The file name may have an extension, but does not have to.

#### <a href="#HostNameConstraint"></a>[Host]
**Class:** [HostNameConstraint](7b593f05-6aaf-d7e9-8596-e99aadb3a364)
**Textual representation:** [Host]
**Supported data types:** String

This constraint checks if a string is a valid host name, that is an IPv4 or IPv6 address, a DNS name or a machine name, e.g. "www.contoso.com" or "localhost" or "192.168.0.42". A port number is not allowed. The host name is checked using the [`Uri.CheckHostName`](https://msdn.microsoft.com/en-us/library/system.uri.checkhostname) method.

#### <a href="#LengthConstraint"></a>[Length]
**Class:** [LengthConstraint](587da9a0-6168-e306-1a32-07bfe0f2796f)
**Textual representation:** [Length(length)]
**Supported data types:** Bytes, String

The [Length] constraint checks if a byte array or string has exactly the specified length. So, a string tested against [Length(20)] needs a length of exactly 20 characters. Leading or trailing white-space (for strings) or 0-bytes (for byte arrays) do count into the length of the string or byte array.

#### <a href="#LowercaseConstraint"></a>[Lowercase]
**Class:** [LowercaseConstraint](d5da10db-f1ed-1b28-3364-0a216ae8bcec)
**Textual representation:** [Lowercase]
**Supported data types:** String

The [Lowercase] constraint checks if a string contains only lower-case characters. The check is done by comparing the original value against the result of [`String.ToLower`](https://msdn.microsoft.com/en-us/library/system.string.tolower) with culture-invariant casing rules. So, "hello world!" is valid, "Hello World!" is not.

#### <a href="#MaximumLengthConstraint"></a>[MaxLength]
**Class:** [MaximumLengthConstraint](2b740c3b-1466-092d-7a05-fcdf8b11b336)
**Textual representation:** [MaxLength(length)]
**Supported data types:** Bytes, String

The [MaxLength] constraint checks if a byte array or string is no longer than the specified length. So, a string tested against [MaxLength(20)] needs a length of 20 characters or less. An empty string or array would be valid. Leading or trailing white-space (for strings) or 0-bytes (for byte arrays) do count into the length of the string or byte array.

#### <a href="#MaximumValueConstraint"></a>[MaxValue]
**Class:** [MaximumValueConstraint](2b740c3b-1466-092d-7a05-fcdf8b11b336)
**Textual representation:** [MaxValue(value)]
**Supported data types:** Byte, DateTimeOffset, Decimal, Int16, Int32, Int64, SignedByte, TimeSpan, UInt16, UInt32, UInt64, Version

The [MaxValue] constraint checks if a value is smaller than or equal to the specified value. A [`MaximumValueConstraint`](25f9b36e-d7e8-867d-c55b-c372a3536837) that is set to validate one of the integer data types may also validate values that are actually of another integer type (e.g. even if the constraint is set to UInt16, it may validate a Int32 value), but the range of [`MaximumValue`](d80ab679-e88f-d0e8-dbb3-6b984a197710) is bound to the data type.

#### <a href="#MinimumLengthConstraint"></a>[MinLength]
**Class:** [MinimumLengthConstraint](00a3edd7-6450-dbc9-2e68-310560bb3f1b)
**Textual representation:** [MinLength(length)]
**Supported data types:** Bytes, String

The [MinLength] constraint checks if a byte array or string is at least as long as the specified length. So, a string tested against [MinLength(20)] needs a length of 20 characters or more. Leading or trailing white-space (for strings) or 0-bytes (for byte arrays) do count into the length of the string or byte array.

#### <a href="#MinimumValueConstraint"></a>[MinValue]
**Class:** [MinimumValueConstraint](a1f28703-e02c-65a9-ac78-0604f334da3e)
**Textual representation:** [MinValue(value)]
**Supported data types:** Byte, DateTimeOffset, Decimal, Int16, Int32, Int64, SignedByte, TimeSpan, UInt16, UInt32, UInt64, Version

The [MinValue] constraint checks if a value is larger than or equal to the specified value. A [`MinimumValueConstraint`](a1f28703-e02c-65a9-ac78-0604f334da3e) that is set to validate one of the integer data types may also validate values that are actually of another integer type (e.g. even if the constraint is set to UInt16, it may validate a Int32 value), but the range of [`MinimumValue`](74d0940e-c547-007a-e7f7-f8df6a1cc66c) is bound to the data type.

#### <a href="#PasswordConstraint"></a>[Password]
**Class:** [PasswordConstraint](510f932a-c53d-b7ea-faeb-0748233ebd80)
**Textual representation:** [Password]
**Supported data types:** String

The [Password] constraint has no validating capabilities, but is thought as a hint for user interfaces. It specifies that the value is sensitive and should not be displayed in plain text, at least not initially. In most cases, an application might display it in a classic password box, with or without a possibility to switch the view to plain text.

#### <a href="#PathConstraint"></a>[Path]
**Class:** [PathConstraint](9fee46a4-2b0e-12b4-1bc7-3ecb4111c3ba)
**Textual representation:** [Path]
**Supported data types:** String

This constraint checks if a string contains characters not suitable for a file or directory path. The list of invalid characters is retrieved from [`Path.GetInvalidPathChars`](https://msdn.microsoft.com/en-us/library/system.io.path.getinvalidpathchars).

#### <a href="#RegexConstraint"></a>[Regex]
**Class:** [RegexConstraint](5b3f4a50-4bf8-353a-8e58-8422bd51d4ba)
**Textual representation:** [Regex(expr [,option,option...])]
**Supported data types:** String

This constraint checks if a string matches a specified regular expression. The first parameter of the constraint must be a valid regular expression. This may be followed by one or more values from the [`RegexOptions`](https://msdn.microsoft.com/library/system.text.regularexpressions.regexoptions) enumeration, separated by comma, to modify the behavior of the regular expression. The value is evaluated using the [`Regex.IsMatch`](https://msdn.microsoft.com/en-us/library/ktzf2d23) method. 

#### <a href="#StepConstraint"></a>[Step]
**Class:** [StepConstraint](fcc2190e-ce5a-3baa-251e-d1d4f441d72e)
**Textual representation:** [Step(value)]
**Supported data types:** Byte, Decimal, Int16, Int32, Int64, SignedByte, TimeSpan, UInt16, UInt32, UInt64

The [Step] constraint has no validating capabilities, but is thought as a hint for user interfaces. When displaying the integer or decimal value with a control that has the capability to increase or decrease the value by a set amount, like a slider or a NumericUpDown control, the parameter of this constraint specifies the step of this increase or decrease.

#### <a href="#TypeConstraint"></a>[Type]
**Class:** [EnumTypeConstraint](f10e8d12-0848-b1d6-ea99-869b97a75ca0), [TypeConstraint](14f9e1cc-545d-d9fe-8795-f9a16796c724)
**Textual representation:** [Type(type)]
**Supported data types:** Enum, Xml

This constraint specifies the actual type of an enumeration or XML-serializable type. The constraint is represented by two classes. The [`EnumTypeConstraint`](f10e8d12-0848-b1d6-ea99-869b97a75ca0) is used for enumerations, and validates the value of either the actual enumeration type or the underlying integer type, and only allows values that are defined as members in the enumeration. If the enumeration is decorated with the [`Flags`](https://msdn.microsoft.com/en-us/library/system.flagsattribute) attribute, that attribute is also honored during validation. If the type string specified in the constraint cannot be resolved into the enumeration type, the validation still succeeds. That way, you can easily combine the [Type] constraint with the [[Values]](#EnumValuesConstraint) constraint to provide type safety and/or correct values in a distributed environment where not all machines evaluating the constraints have access to the assembly declaring the enumeration.
TODO  

#### <a href="#UppercaseConstraint"></a>[Uppercase]
**Class:** [UppercaseConstraint](86db6760-46ad-c1e6-7ebd-72f70e117e8e)
**Textual representation:** [Uppercase]
**Supported data types:** String

The [Uppercase] constraint checks if a string contains only upper-case characters. The check is done by comparing the original value against the result of [`String.ToUpper`](https://msdn.microsoft.com/en-us/library/system.string.toupper) with culture-invariant casing rules. So, "HELLO WORLD!" is valid, "Hello World!" is not.

#### <a href="#EnumValuesConstraint"></a>[Values]
**Class:** [EnumValuesConstraint](5b3f4a50-4bf8-353a-8e58-8422bd51d4ba)
**Textual representation:** [Values([underlyingType,][Flags,]enum1=value1[,enum2=value2,...)]
**Supported data types:** Enum

This constraint specifies the values of an enumeration that are valid for the value to be evaluated. This constraint can be used in two scenarios. In the case that the actual type of the enumeration is available in the evaluating application, and the [[Type]](#TypeConstraint) constraint is used in conjunction with the [Values] constraint, the [Values] constraint can exclude values that are defined in the enumeration, but not valid  for the specific value evaluated. In case the enumeration type is not available, e.g. in a distributed system where the user interface runs on a different machine without access to the assembly defining the enumeration, the [Values] constraint enables the interface to still display valid values.
The optional *underlyingType* parameter specifies the integer type the original enumeration is based on (usually Int32). Use one of the [`ParameterDataType`](6575758d-3df2-4465-adfd-8fed94d84b74) values. If the enumeration has the [`Flags`](https://msdn.microsoft.com/en-us/library/system.flagsattribute) attribute, use the optional parameter "Flags" to specify that the enumeration values may be combined. All other values define the enumeration values, consisting of the enumeration value name (or display name) and its numerical value, separated by an equal sign. As an example, this is the complete definition of the [`System.ConsoleModifiers`](https://msdn.microsoft.com/en-us/library/system.consolemodifiers) enumeration: `[Values(Int32,Flags,Alt=1,Shift=2,Control=4)]`
