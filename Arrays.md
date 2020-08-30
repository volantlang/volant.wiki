 An array is a collection of data items, all of the same types, accessed using a common name.
`[size] type` represents an array of size `size` and element type `type`.

## Usage

```
import "mem.vo" // https://github.com/volantlang/volant/blob/main/lib/mem.vo

func main() i32 {
    array: [5]i32; // allocate 10*sizeof(i32) on stack, allocated memory is not initialized

    for i: size_t = 0; i < 5; ++i {
        $printf("array[%i] = %i.\n", i, array[i]);
    }
    $printf("\n");

    // initialize with mem.set
    mem.set(cast(*void)array, 0, sizeof(array));

    for i: size_t = 0; i < 5; ++i {
        $printf("array[%zu] = %i\n", i, array[i]);
    }
    $printf("\n");

    // initialize with array initializers
    array2: [5]i32 = {0, 1, 2, 3, 4};

    for i: size_t = 0; i < 5; ++i {
        $printf("array[%zu] = %i\n", i, array2[i]);
    }
    $printf("\n");

    // allocate and initialize with compound literals
    array3 := ([5]i32){4, 3, 2, 1, 0};

    for i: size_t = 0; i < 5; ++i {
        $printf("array3[%zu] = %i\n", i, array3[i]);
    }
    $printf("\n");

    return 0;
}
```
Variables of any arbitrary number of dimensions and length are allowed in Volant, but variable-length arrays, i.e, arrays whose length cannot be determined during compile-time, are not allowed. However, you can use the heap to create arrays of variable length. Functions are also not allowed to return arrays.

> Note: The `$` syntax for using c APIs is going to be depreciated soon (see https://github.com/volantlang/volant/issues/1), it's highly recommended to not depend on it.