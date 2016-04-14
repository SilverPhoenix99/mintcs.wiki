#TODO
* `MonomorphicBinder` for builtins:
```ruby
    1.to_s
    ["a#@b"].inspect
```

#Notes

* `alias` and `alias_method` create a copy of the method, instead of using the original.

#Parameters

    call (sender):
        ruby : <expr>                   # Req
               <label>: <expr>          # KeyOpt
               <expr> => <expr>         # KeyOpt
               *<expr>                  # Rest
               **<expr>                 # KeyRest
               &<expr>                  # Block

    def (receiver):
        C# :   <type> <name>           // Req/KeyReq
               <type> <name> = <value> // Opt/KeyOpt
               params <type>[] <name>  // Rest
               <delegate> <name>       // Block (last argument or immediately before params)

        ruby : <name>                   # Req
               <name> = <expr>          # Opt
               <label>:                 # KeyReq
               <label>: <expr>          # KeyOpt
               *<name>                  # Rest
               **<name>                 # KeyRest
               &<name>                  # Block