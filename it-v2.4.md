# It
[`it`](it-v2.4) is a variable created by the compiler, which is a mutable reference to the current entry within an `each-in` loop
```
each String in names {
    print("Hello " + it + "!")
}
```

The name of [`it`](it-v2.4) can be overridden by specifying a name before the element type in an `each-in` loop
```
each firstname String in names {
   print("Hello " + firstname + "!")
}
```