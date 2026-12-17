# Verification

- `node main.ts` writes `/output/entry.txt`: 935 characters, inside the
  1–1000 character gate, byte-identical across repeated runs
  (sha256 a5154785d71cad925973bca63180603d56233e6399871b5963033de48b65b57d).
- The entry program was extracted and run as `main.mjs` against 11
  cases, all passing: basic dedupe, no trailing newline, header only
  (with and without newline), empty file, trailing blank line, interior
  blank duplicates, a data row equal to the header, quoted commas
  compared as whole lines, CRLF preservation, significant spaces, plus
  no-argument discovery of the `.in` file in `/input`.
- Benchmark: 1,000,000 rows (28 MB, 50% duplicates) deduped to 500,001
  lines; scan variants median ~555–575 ms in-process versus ~630–640 ms
  for `split` + `has`/`add`; about 1.4 s end to end including startup
  and I/O. See STRATEGY.md.
- `makefun grade-local` is not available for this kit: the scorer and
  reference data are sealed and graded by the house, so local checks
  above stand in for it.
