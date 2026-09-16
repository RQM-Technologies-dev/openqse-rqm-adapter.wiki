Hello Compiler Working Group,

RQM Technologies has been experimenting with the pass/artifact-contract ideas described in the compiler tool-pipeline material. We built a working open-source adapter to test those ideas against an independent compiler ecosystem.

Repository: https://github.com/RQM-Technologies-dev/openqse-rqm-adapter

The question we're testing is: Can a compiler use its own internal math and representations while still plugging cleanly into a shared compiler ecosystem through standard interfaces?

Our current experimental path looks like this:

```text
OpenQASM 3
    ↓
experimental pass/artifact contract
    ↓
openqse-rqm-adapter
    ↓
independent RQM compiler ecosystem
    ↓
semantic verification + conventional lowering
    ↓
OpenQASM 3
```

The interesting part of the experiment is what happens *inside* that boundary.

RQM uses unit quaternions as an internal representation for single-qubit operations. We call the corresponding compiler operation **`u1q` (unit-quaternion single-qubit operation)**. Instead of keeping a sequence of conventional 2×2 gate matrices, supported single-qubit operations can be converted into this quaternion/SU(2) representation. Consecutive operations can then be composed and canonicalized there before being lowered back into conventional gates.

For certain two-qubit relationships, we're also experimenting with an adaptive representation hierarchy. The simplest representation in that hierarchy is what RQM calls an **`AxisHinge`**: a compact way to represent a two-qubit interaction along one Cartan interaction axis with an associated angle.

When operations can no longer be represented within that single-axis form, the compiler can **promote** them into a richer **`CartanRelation`** representation. When the additional structure is no longer needed, the representation can be minimized again.

These names and representations are specific to RQM. **We're not proposing `u1q`, `AxisHinge`, `CartanRelation`, or RQM's quaternionic IR as openQSE standards.** We're using them because they're substantially different from a conventional gate-list representation, which makes RQM a useful stress test for an implementation-neutral compiler architecture.

The end-to-end demonstration currently runs:

```text
OpenQASM 3
 → rqm-qiskit import
 → rqm-circuits
 → rqm-compiler
      normalize
      canonicalize
      flatten
      convert supported 1Q operations → u1q
      compose adjacent u1q operations
      quaternion sign canonicalization
      two-qubit optimization
 → rqm-core quaternion mathematics
 ↔ rqm-entanglement
      AxisHinge
      AxisHinge → CartanRelation promotion
      CartanRelation composition/minimization
      richer Quaternion/Cartan SU(4) representation
 → semantic verification
 → conventional lowering
 → OpenQASM 3
```

`rqm-optimize` is tested separately after Qiskit lowering, where it belongs as a backend-adjacent optimization step, rather than being inserted artificially into the backend-neutral compiler path.

We also made the demonstration fail closed. We distinguish between a package or capability being **installed, imported, executed, and verified**. Simply importing one of the RQM packages doesn't count as demonstrating that it participated in the compilation.

Our clean integration run collected **1,885 tests: 1,874 passed, 11 skipped, and 0 failed** across the adapter and six RQM packages. Compiler equivalence was **VERIFIED**, and equivalence after OpenQASM export and re-import was also **VERIFIED**. The complete clean ecosystem test then passed independently in GitHub Actions on `main`.

The repository includes a one-command reproduction:

```bash
./scripts/verify_clean_ecosystem.sh
```

`docs/CONFORMANCE_EVIDENCE.md` records the tested revisions, execution evidence, and results.

Sincerely,
John Van Geem
