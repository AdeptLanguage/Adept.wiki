# Structures
Structures allow for multiple data types to be combined together

### Declaration
Structures are declared by using the `struct` keyword followed by a list of fields.
```
struct Employee (name String, age int, productivity float)
```

### Usage Example
```
import basics

struct Tree (age int, height int)

func main {
    tree Tree
    tree.age = 12
    tree.height = 43
    
    print("tree.age  =>  " + tree.age)
    print("tree.height  =>  " + tree.height)
}
```
```
tree.age  =>  12
tree.height  =>  43
```

### Reducing Redundancy
Sometimes when declaring structures, multiple fields in a row will have the same type repeated for each of them.
```
struct Person (firstname String, lastname String, occupation String)
```
When this is the case, you can omit all of the repeated types expect the final one in order to simplify the definition.
```
struct Person (firstname, lastname, occupation String)
```

### Embedded Structures
Sometimes it's desired to share the same fields as another struct. In order to make this easier, you can include fields of an already defined structure into a new one using the `struct` keyword followed by the name of the structure.
```
struct Human (age int)
struct Citizen (struct Human, name String)
struct Doctor (struct Citizen, experience int, salary ulong)
```
If the included structure comes first in the field list, then the newly created structure will also be valid as the included structure when taken as a pointer and casted.
```
import basics

struct Point2D (x, y float)
struct Point3D (struct Point2D, z float)

func distanceToOrigin(p Point2D) float {
    return sqrtf(p.x * p.x + p.y * p.y)
}

func main {
    point Point3D
    point.x = 3.0f
    point.y = 4.0f
    point.z = 2.0f
    
    xy_distance float = distanceToOrigin(*cast *Point2D &point)
    
    print("2D distance to origin  =>  " + xy_distance)
}
```
```
2D distance to origin  =>  5.0
```

### Structure Domains
Structure definitions can optionally be followed by a structure domain, in which all function declarations inside will be made into [methods](Methods-v2.4)
```
import basics

struct Person (firstname, lastname String) {
    func getFullname String {
        return this.firstname + " " + this.lastname
    }
}

func main {
    person Person
    person.firstname = "Isaac"
    person.lastname = "Shelton"
    
    print("Person's name is: " + person.getFullname())
}
```
```
Person's name is: Isaac Shelton
```

### Packed Structures
By default, structures contain padding in order to improve access performance. This can be disabled using the [`packed`](packed-v2.4) keyword.
```
packed struct MyFileHeader (magic ushort, version uint, offset1, offset2 usize)
```
Packed structures will not have padding in-between fields. This is good for values that will be stored on disk or sent over the network.
