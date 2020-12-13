# Function Scope
The function scope is a [scope](Scope-Rules-v2.4) that exists for the duration of a function call

A common example of a function scope having an impact on the program, is in the destruction of values that have a [`__defer__`](Intrinsic-Procedure-__defer__-v2.4) method, such as [`String`](String-v2.4).
```
import basics

func main {
    name String = "Isaac Shelton".clone()
    
    // 'name' is implicitly destroyed at the end of the scope
}
```