* Parameter: compile time definition that an argument must respect when passed to a method.
* Argument: the run time value of a parameter passed to a method.
* Empty double splat (`**{}`) argument is ignored (same as not being there).
 * This is different from passing an empty hash variable, which is not ignored: `h = {}; f(**h)`

```
ParameterInformation (counter/arity) - project Mint.Reflection

ParameterKind - project Mint.Reflection
        Required
        Optional
        Rest
        Block
        KeyRequired
        KeyOptional
        KeyRest
        Parallel

ParameterBinder - project Mint.VM
    depends on ArgumentBundle
    depends on ParameterInformation
        BlockParameterBinder
        KeyOptionalParameterBinder
        KeyRequiredParameterBinder
        KeyRestParameterBinder
        OptionalParameterBinder
        PrefixRequiredParameterBinder
        RestParameterBinder
        SuffixRequiredParameterBinder

ArgumentBundle - project Mint.VM
    depends on ArgumentKind

ArgumentKind - project Mint.VM
        Simple
        Rest
        Key
        KeyRest
        Block
```