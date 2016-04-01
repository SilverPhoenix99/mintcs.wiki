### Objective 1

```csharp
// imt> a = 1

var binding = new Dictionary();

var SYMBOL_A_CONSTANT = new Symbol("a");

(self) => {
    var $a;
    if(!binding.TryGetValue(SYMBOL_A_CONSTANT, out $a))
    {
        $a = new NilClass();
    }
    
    var $result = {
        $a = new Fixnum(1);
    };
    
    binding[SYMBOL_A_CONSTANT] = $a;
    
    return $result;
};
```

### Objective 2

```csharp
// imt> a = 1

var closure = new Closure();

var SYMBOL_A_CONSTANT = new Symbol("a");
var INDEX_SYMBOL_A = closure.IndexOf(SYMBOL_A_CONSTANT);

(self) => {
    var $a = closure[INDEX_SYMBOL_A]; // closure[int index] return new NilClass() by default
    
    var $result = {
        $a = new Fixnum(1);
    };
    
    closure[INDEX_SYMBOL_A] = $a;
    
    return $result;
};
```

### Objective 3

```csharp
// imt> a = 1

var closure = new Closure(self); // index of 'self' is always 0

var SYMBOL_A_CONSTANT = new Symbol("a");
var INDEX_SYMBOL_A = closure.IndexOf(SYMBOL_A_CONSTANT);

() => {
    return closure[INDEX_SYMBOL_A] = new Fixnum(1);
};
```

