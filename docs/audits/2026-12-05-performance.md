# Performance audit (main at 2a6e90f5, release build, Apple Silicon, load average 48 to 115)

Method: one `extract --json --quiet` per mode and corpus under `/usr/bin/time -l`. Wall times are unreliable at this load; instructions retired, peak RSS and output size are the figures to trust. Scripts: `measure.sh`, `props.py`, `caps.py`.

| Corpus | Mode | Peak RSS | Instructions | Canonical JSON |
| --- | --- | --: | --: | --: |
| mantine | checker | 612 MiB | 25.5 G | 54.6 MiB |
| mantine | --no-checker | 153 MiB | 5.2 G | 2.8 MiB |
| chakra | checker | 1,031 MiB | 82.4 G | 47.8 MiB |
| chakra | --no-checker | 354 MiB | 21.9 G | 3.5 MiB |
| shadcn | checker | 699 MiB | 46.2 G | 4.7 MiB |
| antd | checker | 366 MiB | 12.6 G | 3.8 MiB |
| spectrum | checker | 469 MiB | 22.4 G | 10.1 MiB |

## P1 HIGH, VERIFIED: the checker expands large types structurally and ships them everywhere

- Mantine: 474 prop entries (16%) are over 64 KiB each and hold 97% of all type bytes. Chakra: 180 entries over 64 KiB hold 89%; 36.6 MiB of its 45 MiB are repeats of identical type values (props are interned, types are not).
- Kinds over 16 KiB: style-system intersections and mixed unions, and callback signatures. Not the literal unions Controls need.
- Per component (canonical): Mantine median 337 KiB, p99 1.5 MiB; Chakra median 196 KiB, `Float` 28.8 MiB (143 props, 134 of them over 100 KiB).
- Storybook-shaped output (`--format rdt`, what the addon's `docgenInfo` mirrors): Chakra 101 MiB with the checker, 2 MiB without; median component 134 KiB against 2 KiB; `Float` 17.8 MiB against 0.04 MiB. `Float._indeterminate` shows a 136 KiB type name where the structural lane shows `Nested<SystemStyleObject>`.
- `--format toon`, the "token-optimized" agent format: 29.6 MB (Mantine) and 22 MB (Chakra).
- `--format rdt` for Mantine is 37 MB.
- Cause: the size bound (`MAX_SIZE`, about 18,700 nested types; `MAX_DEPTH` 5; `MAX_FIELDS` [100, 40]; `MAX_MEMBERS` [500, 120], crates/semantic/src/convert.rs:51-69) was set to stop a 42 GB run, not to make output usable.
- Simplest fix: one presentation rule at the merge: when the checker's type is large (for example over 2 to 4 KiB) and the structural lane or the written annotation has a name, keep the name; keep literal-union values up to a limit; never expand nested object fields past depth 1 or 2. Fewer bytes should also cut converter time, memory, cache size and warm-run cost (SUSPECTED until measured).

## P2 MEDIUM, VERIFIED figures, SUSPECTED cause: a warm run is still expensive

Second run with a warm cache: Mantine 10.3 G instructions and 373 MiB, Chakra 29.1 G and 467 MiB, shadcn 20.0 G and 288 MiB (29 to 43% of cold). Caches on disk: 26, 37, 13 MiB, dominated by the same large types. Re-measure after P1 before optimising anything else.

## P3 LOW, documented in docs/performance.md, not re-measured

About 40 threads (two rayon pools of 18, tokio converters, checker threads); rayon idle spin about 30% of samples at load 32; about 37% of on-CPU samples in file-system syscalls (tsrs `realpath`). Capping Caliper's pool costs wall time; the free cap needs a tsrs setting.

## P4 LOW, VERIFIED: stale performance tooling

`just gate-measure` defaults its fixtures to `~/Projects/caliper-fixtures/gate-large` (justfile), a directory that was deleted; docs/performance.md's structural tables date from 2026-10-22 to 10-26.

## Good, keep

- `--no-checker` is very fast (0.16 to 1.8 s, 121 to 354 MiB).
- Cache on versus off gives identical output on all five corpora.

## Not measured

Wall time (load), the NAPI/Storybook session end to end, watch mode latency, Linux.
