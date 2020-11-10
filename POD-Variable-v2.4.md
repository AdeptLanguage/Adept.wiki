# POD (variables)
Variables that are marked as [`POD`](POD-v2.4) (plain-old-data), are immune to [`__defer__`](Intrinsic-Procedure-__defer__-v2.4) management procedures.


### Usage Example
```
import basics

struct Bomb ()

func __defer__(this *Bomb) {
    printf("Boooooom!!!\n")
}

func main {
    test1()
    test2()
}

func test1 {
    bomb_dot_com Bomb
    
    print("Running test1...")
    
    // __defer__(Bomb) will be called
}

func test2 {
    bomb_dot_com POD Bomb
    
    print("Running test2...")
    
    // __defer__(Bomb) will NOT be called
}
```
```
Running test1...
Boooooom!!!
Running test2...
```