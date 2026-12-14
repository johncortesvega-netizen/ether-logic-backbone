# ALETHEIA A6.5 RELEASE AUDIT - 2026-12-14

Release file: `ALETHEIA_393_A64_PROVENANCE_LOCKED.lean`
Canonical: `aletheiaDecideA64` / `unifiedDecideCanonicalA64`

This is an audit, not a code change. No theorems added. No defs changed. No locked file edited.

## 1. Hashes

- Working: `ALETHEIA_393_A64_PROVENANCE_WORKING.lean`
  SHA: `474b7e9750c2027162e777d55217e4daede67ad0c9a2a88e81733f2acfb236a1`
- Locked: `ALETHEIA_393_A64_PROVENANCE_LOCKED.lean`
  SHA: `fdb5b4b20edf89ade886adbe4174a328e79e95bc8876ca80355aaa8d6c282821`
- Working -> Locked diff: header only. 2 lines changed (WORKING -> LOCKED + file name + working SHA), 2 lines added (LOCKED notice + run result). No code, no theorem, no proof changed.

## 2. Run result (user run, live.lean-lang.org)

- 0 errors
- 104 warnings
- 514 infos
- Tail: `T_A64_11` and `T_A64_12` with axioms `[propext, Classical.choice, Quot.sound]`
- No sorryAx in any `#print axioms` output.

## 3. Counts (checked from file)

- Theorems: 393
- `#print axioms` lines: 428 = 393 unique + 35 duplicate re-prints from earlier sections
- All 393 unique `#print` targets map to a theorem. No missing print, no orphan print.
- Duplicate theorem names in raw text are namespaced, not duplicates in Lean:
  - `revise_is_idempotent` in `RealityLogicContinuum` and in `FormationSafeguards` — different namespaces.
  - `safeguards_fail_if_one_missing` in two different namespaces — same reason.
- Lines: 5768, ends with newline, first line `import Mathlib`.

## 4. No sorry / no axiom / no admit

- `axiom` declarations: 0
- `admit` in code: 0
- `sorry` in code: 0. The 7 hits for the word `sorry` are header comments saying `0 sorry in code`, not code.
- `sorryAx` appears only in comments saying `If ANY #print axioms shows sorryAx, STOP.`

## 5. Prefix chain

- `ALETHEIA_393_A64_PROVENANCE_LOCKED.lean` prefix before the A6.3 section == `ALETHEIA_381_A63_BOUND_LOCKED.lean` prefix before the A6.3 section. Verified byte-exact.
- Chain SHAs (locked files, in order):
  - 278: `8d4947e3971d7a9f37f12fff2510eb26eeb454256618d093906a71e5ca6225dd`
  - 299: `b8fdf469579d409f1a848b1ace3f104700a6ff2a2b434b1fc626daa29301fd63`
  - 305 A1: `6d062a2c2fb10a1749949dce319c7193b86dbd75b8c130e6caa20ef5f1cef327`
  - 313 A2: `00e2bf07be457745166710e40f3e1efd9a78c96b769368e6538ee0639234b322`
  - 325 A3: `984d50f944d634c28bb534c3fef37889a1bfe2b72e3343b1b0de697f1bde9bef`
  - 331 A4: `522457f7e58743cfe7503ed68f61b4667f45ccde683335cac533b27f9a090009`
  - 337 A5: `b62364358a59d9cf832302a3f06c575e612b5ec3c936fb14dedeef56cc6de359`
  - 343 A6: `2d55e0cf2211c191f5c21ce3edcb7844a90badc1459ad612672fb0114fe9e43f`
  - 357 A6.1: `9561eb7a66794d45ee5cd3cc643542472e82fbc07ddbce97dbc3eb4e3f2d52dd`
  - 369 A6.2: `47f07cfa84abeca2cdcd174585b560ceadcf956f1ab8c1e14c08c8791a654e91`
  - 381 A6.3: `c96a114e49234765315404b0ede4b93f8105c0ad9654483456218d2475163641`
  - 393 A6.4: `fdb5b4b20edf89ade886adbe4174a328e79e95bc8876ca80355aaa8d6c282821`

## 6. Warnings review — 104 warnings

- Type seen in run: linter `This simp argument is unused`, e.g. `hmode`, `hdec`, `hconf`, `hconf2`, `hsafe`.
- These are linter warnings, not errors. They do not change the decision, the theorems, or the axioms.
- They are pre-existing in earlier sections. A6.1, A6.2, A6.3, A6.4 theorems are all `by rfl` / `exact ⟨rfl, rfl⟩`, no `simp`, so A6.4 adds 0 warnings. Total stays 104.
- Verdict: warnings accepted, no fix in release. Fixing them would mean editing locked proofs, which is forbidden.

## 7. What A6.4 proves (recap, for release)

- Conflict beats Pause (A6.1).
- Mandatory provs / bounds / items non-empty, else Pause (A6.2).
- Bound full validation: kind + claim + `attestationIsValid now` — revoked / self / future / expired bound = Pause (A6.3).
- Provenance full validation: hash + method + prov.time <= now + auth.time <= now — future provenance = Pause (A6.4).
- Canonical order: Conflict -> Mandatory -> Provenance full -> Bound full -> Delegate.

## 8. Limits, unchanged

- Registry is trusted input. If aliasMap / revoked / approved / verifier orgMap are wrong, the decision is wrong.
- Target is supplied input. If caller lies about target, v2 cannot detect it.
- `Provenance.authenticated` is a supplied Bool, not a cryptographic check.
- `claimsContradictGeneral` handles `<base> is true / false` only.

## 9. Verdict

**RELEASE APPROVED.** `ALETHEIA_393_A64_PROVENANCE_LOCKED.lean` is the canon. Do not edit. Any further change is a new working file from this lock, with a new number.
