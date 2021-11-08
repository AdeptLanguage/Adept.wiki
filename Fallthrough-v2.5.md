# Fallthrough
The `fallthrough` keyword is used inside switch statements to fall though into the next block
```
switch animal_kind {
case AnimalKind::CAT
    if animal_sub_kind != AnimalSubKind::TIGER {
        fallthrough
    }
    print("The animal is a tiger")
case AnimalKind::DOG
    print("The animal is a cat or dog")
}
```
See [`switch`](Switch-Statement-v2.5) for more information