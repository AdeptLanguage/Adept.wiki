# Transcendent Variable
Transcendent variables are compile-time variables used to hold [transcendent values](Transcendent-Values)
```
#define include_fps_monitor false
```

### Creation
Transcendent variables can be created in any of the following ways:
- `#define` - Sets the value and implies first mention of transcendent variable
```
#define product_name "Cool New Product"
```
- `#default` - Sets the value if the transcendent variable is [`undef`](transcendent-value-undef)
```
#default start_fullscreen true
```
- `#set` - Sets the value
```
#set max_customers max_child_customers + max_adult_customers
```
See [meta directives](Meta-Directives) for more information

### Mutation
Transcendent variables can be changed by using the `#set` meta directive
```
#set name "Isaac"
#print "Hi " + name

#set name "Andy"
#print "Hello " + name
```
```
Hi Isaac
Hello Andy
```

### Usage
Transcendent variables can be accessed by using their name inside of a meta expression
```
#print "Building with assets path: " + assets_path
```