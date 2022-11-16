
### Classes
Classes are [structures](Structures) which can have virtual methods defined on them.

All classes must have a [constructor](constructor).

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
    print(shape.getArea())
}
```


