# Methods
Methods are [functions](Functions) whose first argument is named [`this`](this) and is a pointer to a struct type.

```
func myMethod(this *MyStruct) {

}
```

### Calling Methods
Methods can be called using [method calls](Method-Call)
```
subject_value.myMethod(argument1, argument2, argumentN)
```

### Struct/Class Domains
When functions are declared inside of struct domains, they are automatically turned into methods and gain an implicit [`this`](this) parameter.

```
struct Person (firstname, lastname String) {
    func greet {
        printf("Hello, my name is %S %S.\n", this.firstname, this.lastname)
    }
}
```
which is equivalent to
```
struct Person (firstname, lastname String)

func greet(this *Person) {
    printf("Hello, my name is %S %S.\n", this.firstname, this.lastname)
}
```
See [structures](Structures) for more information.

### Virtual Methods
Virtual methods are methods which are dispatched at runtime. They can be defined on classes. See [classes](Classes) for more information.
