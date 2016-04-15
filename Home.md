#TODO
* `MonomorphicBinder` for builtins:
```ruby
    1.to_s
    ["a#@b"].inspect
```

* Configurations:
 * Compiler's default CallSiteBinder implementation.
 * PolymorphicSiteBinder maximum cache size threshold.

#Notes

* `alias` and `alias_method` create a copy of the method, instead of using the original.

#Parameters

    call (sender):
        ruby : <expr>                   # Required
               <label>: <expr>          # KeyRequired
               <expr> => <expr>         # KeyRequired
               *<expr>                  # Rest
               **<expr>                 # KeyRest
               &<expr>                  # Block

    def (receiver):
        C# :   <type> <name>           // Required/KeyRequired
               <type> <name> = <value> // Optional/KeyOptional
               params <type>[] <name>  // Rest
               <delegate> <name>       // Block (last argument or immediately before params)

        ruby : <name>                   # Required
               <name> = <expr>          # Optional
               <label>:                 # KeyRequired
               <label>: <expr>          # KeyOptional
               *<name>                  # Rest
               **<name>                 # KeyRest
               &<name>                  # Block
               (<name> {, <name>}+)     # Parallel

# KeyOpt call arguments

Example: `f(a: 1)`

They are passed as a 2 element array, since the CallSite knows that that parameter is a KeyOpt.

So, it is transformed into: `site<'f'>.Call(new Array() { new Symbol("a"), new Fixnum(1) })`