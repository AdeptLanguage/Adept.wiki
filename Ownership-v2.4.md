# Ownership

### Specifications
| Type | Size | Memory Management Model | File |
|----|----|----|----|
| `Ownership` | 8 bytes | None | [`2.4/Ownership.adept`](https://github.com/AdeptLanguage/AdeptImport/blob/47335850c63dd6397d85f1789565718de0218673/2.4/Ownership.adept) |

#### Definition
```
enum Ownership (REFERENCE, OWN, GIVEN, DONOR)
```

#### Purpose
The purpose of `Ownership` is the model the ownership state in which an ownership-based value in is.

#### Value Meanings
- `REFERENCE` - This value weakly references data that another value is responsible for
- `OWN` - This value has the responsibility of managing it's internal data
- `GIVEN` - This value has the responsibility of managing it's internal data, but it's wants to transfer ownership away
- `DONOR` - This value used to have the responsibility of managing it's internal data, but has been invalidated since it no longer needs access to the data, because the responsibility of managing the internal data has been donated away

