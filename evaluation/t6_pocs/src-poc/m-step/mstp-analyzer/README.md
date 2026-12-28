# MSTP Analyzer: Inv-Mod Key Recovery

This directory contains the offline analysis pipeline that recovers the RSA
private primes `p` and `q` from an M-Step single-stepping trace of
`mbedtls_mpi_inv_mod` (the binary extended-GCD used to compute the CRT
coefficient `QP = q⁻¹ mod p`).

## Overview

`1-analyze-trace.sh` takes a timing trace captured from the victim and runs it
through a template-matching pipeline to reconstruct the `SHIFTS_u`, `SHIFTS_v`
and `SUBS` sequences of the extended-GCD loop, then inverts that sequence to
recover the primes.

It supports two trace formats and can optionally use the **public** RSA modulus
`N` to verify the result and repair a shift the templates occasionally miss.

## Directory Structure

```
mstp-analyzer/
├── 1-analyze-trace.sh      # Main entry point (this is what you run)
├── README.md               # This file
├── patterns/               # Timing templates for the matcher
│   ├── *-inv-mod.txt            # debug-trace templates (default)
│   └── *-inv-mod-raw.txt        # production/raw-trace templates
├── scripts/                # Pipeline stages (called by 1-analyze-trace.sh)
│   ├── numerate-trace.py        # annotate each step with its instruction time
│   ├── adapt-patterns.py        # remap raw templates to the trace's period
│   ├── find-patterns.py         # locate shift / compare templates in the trace
│   ├── get-shifts-subs.py       # build the SHIFTS_u / SHIFTS_v / SUBS vectors
│   └── recover-keys-inv-mod.py  # invert the sequence into p and q
└── outputs/                # Intermediate files written during a run
```

## Usage

```bash
./1-analyze-trace.sh [OPTIONS]
```

## Options

| Option | Arguments | Description |
|--------|-----------|-------------|
| `-t, --trace` | `<file>` | Trace file to analyze (default: `../traces/tfm-inv-mod-001/trace.txt`) |
| `-v, --verbosity` | `0` \| `1` | `0` prints only the recovered key; `1` prints every stage (default: `0`) |
| `-r, --raw` | - | Use production/raw-trace templates (for traces built with `MSTP_DEBUG=DEBUG_OFF`). Auto-adapts the templates to the trace's period |
| `-n, --modulus` | `<hex>` | Public RSA modulus `N` in hex. Verifies the recovered primes and corrects a single missed shift |
| `--modulus-from` | `<file>` | Read the public modulus `N` from a file (an `N = ...` line, or two prime lines whose product is `N`) |
| `-h, --help` | - | Show help |

## Trace Formats: Debug vs. Raw

The analyzer must be run in the same mode the trace was captured in:

- **Debug (default)**: firmware built with `MSTP_DEBUG=DEBUG_ON`. Zero-step
  samples are dropped and lines are PC-tagged. Uses `patterns/*-inv-mod.txt`.
- **Raw / production (`-r`)**: firmware built with `MSTP_DEBUG=DEBUG_OFF`.
  Every secure-stack step is emitted. Uses `patterns/*-inv-mod-raw.txt`.

Because the exact timing period of a production trace depends on the build,
`-r` first runs `adapt-patterns.py`, which detects the step period in the trace
and remaps the canonical raw templates (reference period 11) to it. This lets
the same templates match across different builds without hand-editing them.

## Public Modulus: Verification and Shift Correction

The recovered shift sequence can be off by one at a single step whose timing
signature the fixed templates don't cover. This is **deterministic**. It is a
gap in the template set, not board noise, so the same trace always reproduces
the same off-by-one (and the same silently wrong key). Supplying the **public**
modulus `N` (via `-n` or `--modulus-from`) lets the recovery:

1. **Verify** the result, check that `p * q == N`.
2. **Self-correct**, if it doesn't match, perturb each shift position by ±1..2
   and accept the single change that makes `p * q == N`.

`N` is public, so this is a legitimate use of known information; it only repairs
a miscounted shift and does not reveal the secret primes. (Adding a template for
the uncovered pattern is impractical: its signature is common enough that a
template short enough to be a real shift would over-match and corrupt other
steps, so the `N`-check is used instead.)

Where `N` comes from:

- **Raw mode** auto-reads `N` from the trace header when the capture includes
  one (e.g. PoC#1 prints its per-run key), so no flag is needed. (The auto-read
  is raw-mode only: on the default debug run (`1-run-pocs.sh`) PoC#1 is recovered
  without the `N`-check, which it doesn't need, while PoC#2 is verified via
  `--modulus-from`.)
- When the trace has no header (e.g. PoC#2), pass `--modulus-from <key file>`.

**Loud failure:** if `N` is supplied, the primes don't satisfy it, and no
single-shift correction is found, `recover-keys-inv-mod.py` prints
`RECOVERY FAILED` and exits non-zero. A mis-recovery can never be mistaken for
a pass.

## Examples

```bash
# Debug trace, quiet (prints only the recovered key)
./1-analyze-trace.sh -t ./trace.txt

# Debug trace, show every pipeline stage
./1-analyze-trace.sh -t ./trace.txt -v 1

# Production/raw trace (auto-adapts templates; reads N from the header if present)
./1-analyze-trace.sh -r -t ./trace_prod.txt

# Raw trace whose header has no key: supply the public modulus from a key file
./1-analyze-trace.sh -r -t ./trace_poc2.txt \
    --modulus-from ../../m-step-poc-s/mbedtls/programs/pkey/rsa_priv.txt

# Supply the modulus directly as hex
./1-analyze-trace.sh -r -t ./trace_prod.txt -n A1D46FBA...
```

## Pipeline Stages

`1-analyze-trace.sh` runs these in order (see `scripts/`):

1. **numerate-trace**: annotate each step with its instruction time.
2. **adapt-patterns** *(raw mode only)*: remap templates to the trace period.
3. **find-patterns**: locate the shift and `mbedtls_mpi_cmp_mpi` templates.
4. **get-shifts-subs**: assemble the `SHIFTS_u` / `SHIFTS_v` / `SUBS` vectors.
5. **recover-keys-inv-mod**: invert the sequence into `p`/`q`, then verify and
   correct against `N` if it was supplied.

## Troubleshooting

### `Unknown argument: -r`
You are running an older copy of the analyzer. Make sure you are on the branch
that contains the raw-mode changes.

### Recovery prints `RECOVERY FAILED`
The recovered primes don't satisfy the supplied modulus `N` and no single-shift
correction fixes it. Usually this means the trace and the templates are mismatched
(wrong `-r`/debug mode for how the firmware was built), the trace is truncated,
or the key file doesn't match the key the victim actually used.

### Raw-mode recovery is wrong without an error
Make sure a modulus is available, either present in the trace header or passed
with `--modulus-from`; so the missed shift can be corrected and verified.
