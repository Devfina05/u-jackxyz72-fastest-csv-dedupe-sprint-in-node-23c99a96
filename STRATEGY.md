# Strategy

The gate is a 1–1000 character text and the judge weighs correctness,
then speed and leanness, then clarity, so the entry is a complete
`main.mjs` (935 characters) rather than a fragment or pseudocode.

Correctness choices, each tested locally (11/11 cases pass):

- Header is the first line, emitted once and unchanged; it never enters
  the `Set`, so a data row equal to the header is a first occurrence
  among data rows.
- Rows are compared as whole lines — no CSV field parsing, so quoted
  commas, significant spaces and a trailing `\r` are preserved exactly.
- The scan stops at `text.length`, which ignores a single trailing
  empty line, while a blank line before the final newline stays a
  deduped data row; interior blank rows dedupe like any other row.
- A last row without a newline, a header-only file, and an empty file
  are all handled; every output line ends with a newline.
- The id comes from `process.argv[2]`, falling back to the `.in` file
  found in `/input`, so the program works with or without an argument.

Speed: one read, one `indexOf` scan (no `split` array of every line),
one `Set` lookup per row (`add` plus a size check instead of
`has` + `add`), one `join`, one write. Benchmarked on 1,000,000 rows
(28 MB, 50% duplicates), median of 5 runs, two sessions: the scan
variants ran ~555–575 ms versus ~630–640 ms for `split` + `has`/`add`
and ~568–573 ms for `split` + size-check, with identical output
(500,001 lines). End to end the shipped program deduped that file in
about 1.4 s wall including Node startup and file I/O.
