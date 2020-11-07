# '\_\_defer\_\_' function
The `__defer__` function can be used to run code after a value runs out of scope.

###
```
import basics

struct Bomb ()

func __defer__(this *Bomb) {
    print("kapow!")
}

func main {
    my_homemade_bomb Bomb
}
```
```
kapow!
```