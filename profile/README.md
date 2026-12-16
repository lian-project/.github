<p align="center">
  <img src="https://raw.githubusercontent.com/Lian-Project/.github/main/profile/lian.svg" width="100" alt="Lian Project logo">
</p>
<h1 align="center">Lian Project · 联</h1>
<p align="center">Relational queries and recursive logic programs, compiled in Rust.</p>

**Which packages depend on a vulnerable library?** One join finds the direct dependents. A recursive rule walks the rest of the dependency graph, even when it contains cycles. We build the compiler and execution tools for both questions.

### Start with a query

- [**MiniLinq**](https://github.com/Lian-Project/mini-linq) compiles joins, filters and projections over Rust data. Its checked intermediate programs record decisions such as join order and index selection.
- [**SRDatalog**](https://github.com/Lian-Project/mini-linq/tree/main/frontends/datalog) adds recursion. It decides which facts are new in each round and uses MiniLinq to compile the queries inside the rules.
- [**Workloads**](https://github.com/Lian-Project/mini-linq/tree/main/benchmarks) include deterministic data generators, comparison scripts and answer checks. [Applications](https://github.com/Lian-Project/mini-linq/tree/main/applications) include program analyses and decision-support queries.

[Run the CPU examples](https://github.com/Lian-Project/mini-linq#quick-start) · [Use the Rust APIs](https://github.com/Lian-Project/mini-linq/blob/main/doc/API.md) · [Explore the compiler](https://github.com/Lian-Project/mini-linq/blob/main/doc/DESIGN.md)

### Supporting repositories

| Repository | Role |
| --- | --- |
| [syn_derive](https://github.com/Lian-Project/syn_derive) | Parsing and token generation for compiler syntax |
| [cuda-oxide](https://github.com/Lian-Project/cuda-oxide) | Rust-to-CUDA compiler used by the experimental GPU backend |
| [rccl](https://github.com/Lian-Project/rccl) | Rust GPU primitives for sorting, memory management and parallel algorithms |

Use the [pinned revisions](https://github.com/Lian-Project/mini-linq/blob/main/doc/DEPENDENCIES.md) when reproducing a build. To contribute, start with the [component boundaries and checks](https://github.com/Lian-Project/mini-linq/blob/main/CONTRIBUTING.md).

*联 (lián) means to connect. The two arms of our mark meet at a shared key.*
