# UVBake

A clean-room C# (.NET 8) automatic UV unwrapper: a unique, non-overlapping, bake-ready atlas.

UVBake segments a mesh into charts with seams on hard edges, flattens each chart (LSCM conformal initialisation, then SLIM symmetric-Dirichlet polish), normalises texel density and packs the atlas. It has no native dependencies: the sparse solver is in-repo.

## Where it fits

UVBake is the **second** stage of a three-tool asset pipeline:

```
quadremesh (retopology) → uvbake (UV unwrap) → normalbake (texture bake)
```

The other two: [quadremesh](https://github.com/mattscott/quadremesh) · [normalbake](https://github.com/mattscott/normalbake). Each tool works on its own.

## Formats

OBJ and binary FBX in; OBJ, FBX and glTF out. Per-wedge UVs keep seams exact.

## Pages

- [[Getting Started]]: build, test and install
- [[CLI Reference]]: every command-line option
- [[Library API]]: using it from C#
- [[Design Docs]]: the research and plans behind it


## Contributing and security

Bug reports with a reproducing mesh are the most useful thing you can send. See
[CONTRIBUTING.md](https://github.com/mattscott/uvbake/blob/main/CONTRIBUTING.md). Report security issues privately, as described in
[SECURITY.md](https://github.com/mattscott/uvbake/blob/main/SECURITY.md), not in a public issue.
