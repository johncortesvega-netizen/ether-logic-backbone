# Reproduction receipt

Independent reproduction receipt, 19 Dec 2026, by buddy Muse.

This receipt records an independent check of the locked Lean file in this
repository. The locked file was not edited for this check.

## Artifact checked

- File: `ALETHEIA_393_A64_PROVENANCE_LOCKED.lean`
- Base commit: `0295f17e0cc14d6e3f2eeb1ede19093e603814f4`
- Hash: `fdb5b4b20edf89ade886adbe4174a328e79e95bc8876ca80355aaa8d6c282821`
- Size: 5768 lines
- Theorem count: 393 theorems

Disclosure: the file header still contains a stale "278" count. That header
is an ancestor comment from an earlier version and does not describe the
current locked file, which contains 393 theorems. It is disclosed here rather
than edited, because the locked file is provenance-locked.

## Toolchain

- Lean 4.36.0 (`leanprover/lean4:v4.36.0`, pinned in `lean-toolchain`)
- Lake (as shipped with Lean 4.36.0)
- Mathlib v4.36.0, fetched as a prebuilt cache (`lakefile.lean` pins
  `https://github.com/leanprover-community/mathlib4` at `v4.36.0`)

## Reproduction steps

```sh
lake exe cache get
lake env lean -j1 ALETHEIA_393_A64_PROVENANCE_LOCKED.lean
```

## Result

- Exit code: 0
- Wall time: 844s
- Errors: 0 errors
- Warnings: 104 warnings, all unused `simp` warnings
- Axiom prints checked: 428 axiom prints
- `sorryAx`: none — no declaration depends on `sorryAx`
- Axiom dependencies: only `propext`, `Classical.choice`, and `Quot.sound`,
  or none, depending on the declaration

## Claim split

- **Proven — logic:** the 393 theorems as formalized in the locked file
  compile under Lean 4.36.0 with the result above and no `sorryAx`
  dependence. What is proven is the formal logic exactly as stated in Lean.
- **Proposed — ether:** the ether interpretation built on this backbone is
  proposed. Compilation of the formalization does not by itself prove that
  interpretation.
- **Open — physics:** whether the proposed ether picture is correct physics
  remains open and is not settled by this receipt.

The backbone, not the verdict.

## Prerequisites and cost

Read this before starting: reproduction is not a quick check.

- Install [elan](https://github.com/leanprover/elan), the Lean toolchain
  manager. It reads `lean-toolchain` and installs the pinned
  `leanprover/lean4:v4.36.0` toolchain (Lean 4.36.0, with Lake) for you.
- Network access is required: elan downloads the toolchain, Lake clones
  Mathlib and its dependencies at the revisions pinned in
  `lake-manifest.json` (Mathlib rev
  `fc4f59e577feb1a4956671bc04ac18aaaf8cd842`), and
  `lake exe cache get` downloads the prebuilt Mathlib cache.
- Budget 7+ GB of free disk for the toolchain, the Mathlib cache and
  build output under `.lake/` (which is git-ignored; do not commit it).
- Budget roughly 15-25 minutes of wall time for the single-threaded
  (`-j1`) check of the locked file, on top of the download time above.
  The `-j1` flag is deliberate: it keeps the check deterministic and
  within modest memory, at the cost of speed.
- Do not edit the locked file
  `ALETHEIA_393_A64_PROVENANCE_LOCKED.lean` to make the check pass, and
  do not run `lake update`: that would move the pinned revisions in
  `lake-manifest.json` and break the reproduction.

CI runs exactly these steps on every push to `main` and on manual
 dispatch (`.github/workflows/reproduce.yml`): `lake exe cache get`,
then `lake env lean -j1 ALETHEIA_393_A64_PROVENANCE_LOCKED.lean`,
and fails if `sorryAx` appears in the output.

## Second-run receipt

- Second run: 1183 s wall time (about 19.7 minutes), single-threaded
  (`-j1`), same locked file and toolchain as above.
- Result: exit 0, `sorryAx`: none.
- This sits inside the 15-25 minute budget above; the first run's
  844 s is the fast end, not the expectation.
