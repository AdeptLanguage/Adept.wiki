# Break
The `break` keyword is used to jump out of a loop
```
for(i usize = 0; i < 5; i++){
    if i == 3, break
    print(i)
}
```
```
0
1
2
```

### Loop Labels
A specific loop can be specified using [loop labels](Loop-Labels-v2.4)
```
for outer_loop : (i usize = 0; i < 10; i++){
    each Animal in animal_catagories[i] {
        if it.isDead(), break outer_loop
    }
}
```