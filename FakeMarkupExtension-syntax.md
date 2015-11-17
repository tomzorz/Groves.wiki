## Usage

1. Initialize it in App constructor
2. Use anywhere "{CustomResource ProviderId $Token1 $Token2 ... $TokenN}"

Easiest way to understand it is to check out the demo project included :)

## Invalid characters

* equals sign
* colon
* comma

Instead of these, use $ and `.

## Tokens (parameters for providers)

These are parsed by checking the $ signs, therefore you can use strings with whitespace in them. (This also means if have two string tokens next to each other, you'll need to separate them by a $ sign.)

Built-in types (as of 2015.11.17.) are the following:

*type | example*

* string | Something. OR $Something else
* int | $(int:42)
* float | $(float:8.15)
* double | $(double:3.1415)
* byte | $(byte:255)
* bool | $(bool:true)
* brush | $(brush:Red) OR $(brush:#ff0000) OR $(brush:#ffff0000)
* visibility | $(visibility:Collapsed)

## Built-In providers

### Static

Access any static field, method or property. The provider currently won't check if the value is inaccessible.

Syntax is the following:

`{CustomResource Static $GrovesDemos.Demos.FakeMarkupExtensions.TestStaticClass $GrovesDemos $1.0.0.0 $neutral $null $TestMethod}`

Basically the AssemblyQualifiedName and the Method/Property/Field name.

### Alternator

Alternate between the values provided by the tokens.

Syntax is the following:

`{CustomResource Alternate $(brush:Red) $(brush:#00ff00) $(brush:#ff0000ff)}`

### Debug

Get information about the debug state. There are two parameters, IsInDebugMode and IsDebuggerAttached. (These can be prefaced by *!* to get inverted results.)

Syntax is the following:

`{CustomResource Debug $IsInDebugMode}`

The provider will automatically convert the results from the default *bool* to *Visibility* and *string*.

### Null

This provider will simply return *null* for any request / tokens.

Syntax is the following:

`{CustomResource Null}`

### ResourceLoader

Load any resource anywhere in XAML code.

Syntax is the following:

`{CustomResource ResourceLoader $TestResource}`

If you want to specify the assembly:

`{CustomResource ResourceLoader $TestResource $Assembly}`