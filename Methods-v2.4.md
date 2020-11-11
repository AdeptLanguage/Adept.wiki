# Methods
Methods are [functions](Functions-v2.4) whose first argument is named [`this`](this-v2.4) and is a pointer to a struct type.

```
func myMethod(this *MyStruct) {

}
```

### Calling Methods
Methods can be called using [method calls](Method-Call-v2.4)
```
subject_value.myMethod(argument1, argument2, argumentN)
```

### Struct Domains
When functions are declared inside of struct domains, they are automatically turned into methods and gain an implicit [`this`](this-v2.4) parameter.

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
See [structures](Structures-v2.4) for more information.