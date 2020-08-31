A closure gives users access to an outer function’s scope from an inner function.

```volant
func test(function: func() i32) i32 {
    return function();
}

func main() i32 {
    x := 0;
    y := test(func() i32 { return x; });
    return y; // 0
}
```

## Accessing scope variables after the function has returned

```volant
import "callback.vo";

func test() func() i32 {
    x := 0; 
    function := func() i32  {
        return x;
    };
    return callback.copy(function);
}

func main() i32 {
    return test()(); // 0
}
```

Volant functions can capture variables from their outer scope. However, for making them as fast as possible, captures are stored on the stack by default. `callback.copy` copies all the captured variables to the heap so that they can be used even after the function goes out of the stack.

## Mutability of outer scope's variables

The captured variables are not mutable inside the inner scope. For example, the following example will throw a compile-time error.
```volant
import "callback.vo";

func test() func() i32 {
    x := 0; 
    function := func() i32  {
        return x++; // error: x is not assignable
    };
    return callback.copy(function);
}

func main() i32 {
    return test()(); // 0
}
```

### Mutating the outer scope's variables
Variables of the outer scope can be made mutable by using the `capture` flag with the variable type.
```volant
import "callback.vo";

func test() func() i32 {
    x: capture i32 = 0; 
    function := func() i32  {
        return x++; // no errors
    };
    return callback.copy(function);
}

func main() i32 {
    return test()(); // 0
}
```
Variables created using the `capture` flag are allocated on the heap and therefore the `capture` flag should only be used when necessary.

***
You can use `callback.free` to free functions that were allocated on the heap using the `callback.copy` function.

```volant
import "callback.vo";

func test() func() i32 {
    x: capture i32 = 0; 
    function := func() i32  {
        return x++; // no errors
    };
    return callback.copy(function);
}

func main() i32 {
    function := test();
    val := function();
    callback.free(function);
    return val;
}
```
Freeing functions is optional because Volant also has garbage collection.