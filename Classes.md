
### Classes
Classes are [structures](Structures) which can have virtual methods defined on them.

```
import basics

class Shape () {
    constructor {}

    virtual func getArea() float = 0.0
}

class Rectangle extends Shape (w, h float) {
    constructor(w, h float){
        this.w = w
        this.h = h
    }

    override func getArea() float = this.w * this.h
}

func main {
    shape *Shape = new Rectangle(5, 10)
    defer delete shape
    print(shape.getArea())
}
```

All classes require a [constructor](constructor) and must be constructed in order to use dynamic dispatch / virtual methods

Virtual methods can even be used alongside many additional features including regular polymorphism, default values, and more.

Classes also come with an implicit `__vtable__` field
