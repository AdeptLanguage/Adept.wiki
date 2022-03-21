# It
[`it`](it) is a variable created by the compiler, which is a mutable reference to the current entry within an [`each-in`](Each-in-Statement) loop
```
each String in names {
    print("Hello " + it + "!")
}
```

The name of [`it`](it) can be overridden by specifying a name before the element type in an [`each-in`](Each-in-Statement) loop
```
each firstname String in names {
   print("Hello " + firstname + "!")
}
```