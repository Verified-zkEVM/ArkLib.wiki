## Overview of IOR model

(perhaps this should go into blueprint)

An **interactive oracle reduction (IOR)** is a protocol between two parties, a prover and a verifier. They may interact over a number of rounds, within a **fixed** protocol flow.

This flow is determined by a `ProtocolSpec` definition, which is a function that specifies:
1. the number of interaction steps `n`,
2. For each step `i < n`:
- A direction `d` specifying whether the prover should send a message, or the verifier should send a message
- The type of that message

For example, if we want to specify a reduction where the prover first sends a list of field elements, and the verifier responds with one field element, that would be:
```
def pSpec : ProtocolSpec 2 := ![(.P_to_V, List F), (.V_to_P, F)]
```
In the above, `![]` is a Lean macro for generating a vector `Fin n → (Direction × Type)`.

## Q&A

1. 