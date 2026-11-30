# Blueprint layers

This branch contains the Layerctl definitions for [NonLogicalDev/lib.numtide-blueprint](https://github.com/NonLogicalDev/lib.numtide-blueprint). The `main` branch is the composed Blueprint flake, ready to use as a Nix input.

Layer `0001-blueprint-upstream` pins the upstream Blueprint revision. Layer `0002-blueprint-extensions` adds generic, convention-based extension processors. Its contract and examples appear in `docs/extensions.md` on the composed branch.

To validate and compose the layers from this branch:

```sh
layerctl --layers-dir layers check
layerctl --layers-dir layers projection create source --worktree "$PWD/work"
```

The `work` directory is a generated projection. Keep source changes in the layers, then regenerate the projection when publishing a new `main` revision.
