### CallSiteBinder stub
```c#
(instance, args[]) =>
{
    switch(instance.CalculatedClass.Id)
    {
        case <$ClassId>:
        {
            if($condition.Valid)
            {
                return $MethodBinderStub(instance, args[]);
            }
        }

        // ...
    }

    $site.Call = $callBinder.Compile($site);
    return $site.Call(instance, args);
}
```

### ClrMethodBinder stub
#### Example with 1 parameter
```c#
string Bar(int i);
    // arity = 1..1
string Bar(string s, int i = 0);
    // arity = 1..2

(instance, args[]) =>
{
    return
        switch(true)
        {
            case args[0] is Fixnum:
            {
                instance.Bar((int) (Fixnum) args[0]);
            }
            case args[0] is String:
            {
                instance.Bar((string) (String) args[0]);
            }
            default:
            {
                var msg = ClrMethodBinder.InvalidConversionMessage(args, $infos);
                //msg = "argument {index}: no implicit conversion of {type} to {string.Join(" or ", types)}";
                throw new TypeError(msg);
            }
        }
    ;
}
```

#### Example with 3 parameters
```c#
void Foo(int i, int j, string v = null);
    // arity = 2..3
void Foo(string s, int t, int u);
    // arity = 3..3
void Foo(string m, string n, int o);
    // arity = 3..3

(instance, args[]) =>
{
    return
        switch(true)
        {
            case args[0] is Fixnum && args[1] is Fixnum && arg[2] is String:
            {
                instance.Foo((int) (Fixnum) args[0], (int) (Fixnum) args[1], (string) (String) args[2]);
            }
            case args[0] is String && args[1] is Fixnum && args[2] is Fixnum:
            {
                instance.Foo((string) (String) args[0], (int) (Fixnum) args[1], (int) (Fixnum) args[2]);
            }
            case args[0] is String && args[1] is String && args[2] is Fixnum:
            {
                instance.Foo((string) (String) args[0], (string) (String) args[1], (int) (Fixnum) args[2]);
            }
            default:
            {
                var msg = BaseMethodBinder.InvalidConversionMessage(args, $infos);
                //msg = "argument {index}: no implicit conversion of {type} to {string.Join(" or ", types)}";
                throw new TypeError(msg);
            }
        }
    ;
}
```