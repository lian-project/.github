<p align="center">
  <img src="https://raw.githubusercontent.com/Lian-Project/.github/main/profile/lian.svg" width="100" alt="Lian Project logo">
</p>
<h1 align="center">Lian Project · 联</h1>
<p align="center">Relational queries and recursive logic programs, compiled in Rust.</p>

**Which packages depend on a vulnerable library?** One join finds the direct dependents. A recursive rule walks the rest of the dependency graph, even when it contains cycles. We build the compiler and execution tools for both questions.

### Start with a query

- [**MiniLinq**](https://github.com/Lian-Project/mini-linq) compiles joins, filters and projections over Rust data. Its checked intermediate programs record decisions such as join order and index selection.
- [**SRDatalog**](https://github.com/lian-project/srdatalog) adds recursion. It decides which facts are new in each round and uses MiniLinq to compile the queries inside the rules.
- [**Queries**](https://github.com/lian-project/queries) organizes application and benchmark programs in the [Query Catalog](https://github.com/lian-project/queries/blob/main/catalog/README.md) by input, result and implementation. Read the [CodeQL predicates](https://github.com/lian-project/queries/tree/main/codeql) or compare [relational queries and SQL](https://github.com/lian-project/queries/blob/main/catalog/classic.md).
- [**Evaluation**](https://github.com/lian-project/evaluation) compares engines on the same inputs and checks their answers. Read the [SRDatalog paper](https://github.com/lian-project/evaluation/blob/main/doc/srdatalog/manuscript.tex) or [replay a comparison](https://github.com/lian-project/evaluation#replay-an-experiment).

[Run a join](https://github.com/lian-project/mini-linq#quick-start) · [Run recursive reachability](https://github.com/lian-project/srdatalog#quick-start) · [Explore the compiler](https://github.com/lian-project/mini-linq/blob/main/doc/DESIGN.md)

SRDatalog builds from its own checkout. It pins [the relational compiler](https://github.com/lian-project/mini-linq/tree/dca33858af7714fb18bd94e07051361a1a2ee2a7) from [the MiniLinq split](https://github.com/lian-project/mini-linq/pull/1). For experiments that require the original combined tree, use [the integrated snapshot](https://github.com/StarGazerM/mini_linq/tree/8199a3a9dd985b8b019b77ddbec17628fcedf7f9).

### Supporting repositories

| Repository | Role |
| --- | --- |
| [syn_derive](https://github.com/Lian-Project/syn_derive) | Parsing and token generation for compiler syntax |
| [cuda-oxide](https://github.com/Lian-Project/cuda-oxide) | Rust-to-CUDA compiler used by the experimental GPU backend |
| [rccl](https://github.com/Lian-Project/rccl) | Rust GPU primitives for sorting, memory management and parallel algorithms |

Use the [pinned revisions](https://github.com/Lian-Project/mini-linq/blob/main/doc/DEPENDENCIES.md) when reproducing a build. To contribute, start with the [component boundaries and checks](https://github.com/Lian-Project/mini-linq/blob/main/CONTRIBUTING.md).

*联 (lián) means to connect. The two arms of our mark meet at a shared key.*
