# Lian Project · 联

**Organization description:** Relational query compilers, recursive Datalog and reproducible database experiments in Rust.

GitHub renders [profile/README.md](profile/README.md) on the public organization page. The [vector mark](profile/lian.svg) is the source for the [512-pixel avatar](profile/avatar.png). Use the PNG in organization settings; publishing a profile README does not change the account avatar.

## Repository settings

| Repository | Default branch | About |
| --- | --- | --- |
| `mini-linq` | `main` | A relational query compiler, planner and execution kernels for Rust. |
| `srdatalog` | `main` | Compile recursive Datalog rules into Rust with MiniLinq, with sequential, parallel and experimental GPU execution. |
| `queries` | `main` | Query catalog for MiniLinq and SRDatalog: relational queries, recursive program analyses and reference answers. |
| `evaluation` | `main` | Cross-engine benchmarks, answer validation and the SRDatalog paper. |
| `syn_derive` | `lian/mini-linq` | Syntax derives for MiniLinq's checked intermediate languages. |
| `cuda-oxide` | `lian/mini-linq` | Rust-to-CUDA compiler used by MiniLinq's GPU backend. |
| `rccl` | `lian/mini-linq` | Rust CUDA primitives used by MiniLinq and SRDatalog. |
| `.github` | `main` | Lian Project organization profile and artwork. |

Keep the dependency repositories as GitHub forks of the maintainer repositories to retain upstream attribution. Push only the reviewed integration branch in each fork. Publish the compiler after its [pinned dependencies](https://github.com/Lian-Project/mini-linq/blob/main/doc/DEPENDENCIES.md), then the organization profile. The personal MiniLinq repository remains separate.

## Project board

Use one organization Project for cross-repository work. Use the [contribution areas](https://github.com/Lian-Project/mini-linq/blob/main/CONTRIBUTING.md) as the Area field, and link the PR that changes a shared contract before assigning dependent work. Benchmark input generation and result evaluation are separate areas: changing one must not silently redefine the other.
