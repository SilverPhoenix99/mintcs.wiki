```csharp
// imt> a = 1

var closure = new Closure();

var SYMBOL_A_CONSTANT = new Symbol("a");
var INDEX_SYMBOL_A = closure.IndexOf(SYMBOL_A_CONSTANT);

(self) => {
    return closure[INDEX_SYMBOL_A] = new Fixnum(1);
};
```

