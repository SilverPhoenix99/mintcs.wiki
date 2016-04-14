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
        ruby : <expr>, *<expr>, <label>: <expr>, <expr> => <expr>, **<expr>, &<expr>
	       Simple  Splat    Key              Key               Options   Block

    def (receiver):
        C#   : <type> <name>, <type> <name> = <value>, params <type>[] <name>, <delegate> <name>
               Req/KeyReq     Opt/KeyOpt               Rest                    Block

        ruby : <name>, <name> = <expr>, *<name>, <label>:, <label>: <expr>, **<name>, &<name>
               Req     Opt              Rest     KeyReq    KeyOpt           KeyRest   Block