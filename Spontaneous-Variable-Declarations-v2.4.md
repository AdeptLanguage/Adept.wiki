# Spontaneous Variable Declarations
Spontaneous variable declarations allow for variables to be declared within expressions.

```
def operation_succeeded successful
undef raw_data RawData 
```

### Usage example
```
import basics

func main {
    getFavoriteColor(undef red float, undef green float, undef blue float)
    print("Red-ness of favorite color: " + red)
    print("Green-ness of favorite color: " + green)
    print("Blue-ness of favorite color: " + blue)
}

func getFavoriteColor(r, g, b *float) {
    *r = 1.0f
    *g = 0.2f
    *b = 0.6f
}
```

### `def` vs `undef`
There are two types of spontaneous variable declarations:
- `def my_variable Type`
- `undef my_variable Type`
