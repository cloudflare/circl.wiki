Generic Go code allows simpler implementations across different architectures. However, implementations specific for amd64 and arm64 can be adopted if improves the performance of the package.

Following table describes implementation status of

| package | generic code | amd64 | arm64 |
|---------|--------------|-------|-------|
| /dh/fourQ   | No | Yes | No |
| /dh/sidh    | Yes | Yes | Yes | 
| /dh/sike    | Yes | Yes | Yes |
| /dh/x25519  | <td colspan="3"> Relies on ``/math/fp25519`` </td> |
| /dh/x448    | <td colspan="2"> Relies on ``/math/fp448`` </td> |
| /ecc/p384   | | Yes | Yes |
| /math/fp448 | Yes | Yes | No |
| /math/fp25519 | Yes | Yes | No |
| /sign/ed25519 | <td colspan=3> Relies on ``/math/fp25519`` </td> |