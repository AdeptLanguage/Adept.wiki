# Scope Rules
There are four main types of scopes:
- [Global Scope](Global-Scope-v2.5)
- [Function Scope](Function-Scope-v2.5)
- [Block Scope](Block-Scope-v2.5)
- [Statement Scope](Statement-Scope-v2.5)

### Scope Termination
Scopes end when:
- They are closed (either by `}` or by implicit end of single statement block)
- They cease to exist anymore (e.g. when the program exits)
- Terminating statements cause control flow to exit the scope

Examples of terminating statements that can cause control flow to exit the scope:
- [`return`](Return-Statement-v2.5)
- [`continue`](Continue-Statement-v2.5)
- [`break`](Break-Statement-v2.5)

### Going out of Scope
When a scope ends, two things will take place:
- All unhandled [`defer`](Defer-Statement-v2.5)ed statements will be unwound in reverse order
- All calls to [`__defer__`](Intrinsic-Procedure-__defer__-v2.5) will be made
