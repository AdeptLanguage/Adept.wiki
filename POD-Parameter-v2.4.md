# POD (parameters)
Arguments that are marked as [`POD`](POD-v2.4) (plain-old-data), are immune to [`__pass__`](Intrinsic-Procedure-__pass__-v2.4) and [`__defer__`](Intrinsic-Procedure-__defer__-v2.4) management procedures.


### Usage Example
```
import basics

struct Grenade ()

func __pass__(grenade POD Grenade) Grenade {
    printf("boom!\n")
    return grenade
}

func __defer__(this *Grenade) {
    printf("kaboom!\n")
}

func main {
    grenade Grenade
    test1(grenade)
    test2(grenade)
    
    // __defer__(Grenade) will be called
}

func test1(_grenade Grenade) {
    // __pass__(Grenade) will be called before this
    // __defer__(Grenade) will be called when this function returns
}

func test2(_grenade POD Grenade) {
    // __pass__(Grenade) will NOT be called before this
    // __defer__(Grenade) will NOT be called when this function returns
}
```
```
boom!
kaboom!
kaboom!
```