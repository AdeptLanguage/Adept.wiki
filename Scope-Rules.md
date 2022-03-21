# Scope Rules
There are four main types of scopes:
- [Global Scope](Global-Scope)
- [Function Scope](Function-Scope)
- [Block Scope](Block-Scope)
- [Statement Scope](Statement-Scope)

### Scope Termination
Scopes end when:
- They are closed (either by `}` or by implicit end of single statement block)
- They cease to exist anymore (e.g. when the program exits)
- Terminating statements cause control flow to exit the scope

Examples of terminating statements that can cause control flow to exit the scope:
- [`return`](Return-Statement)
- [`continue`](Continue-Statement)
- [`break`](Break-Statement)

### Going out of Scope
When a scope ends, two things will take place:
- All unhandled [`defer`](Defer-Statement)ed statements will be unwound in reverse order
- All calls to [`__defer__`](Intrinsic-Procedure-__defer__) will be made
