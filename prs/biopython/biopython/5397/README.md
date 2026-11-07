# Make Nexus CharBuffer tokenizing linear instead of quadratic
biopython/biopython · https://github.com/biopython/biopython/pull/5397 · performance · open (parked) · opened 2026-10-31

## What we did
`Bio.Nexus.Nexus.CharBuffer` kept unread input as a list of characters, read with `pop(0)`, and `peek_nonwhitespace` rejoined the whole remainder on each call, so tokenizing a long command was quadratic. We now keep the text plus an integer read position, so each read is constant time. Public behaviour is unchanged, including `IndexError` from `skip_whitespace` on an empty buffer. We added a NEWS note and `TestCharBuffer` tests.

## How we caught it
Self-sourced, from reading the code and spotting the list pop and repeated joins. No issue was filed.

## Why this fix
A cursor over the original string removes the cause rather than patching one method, and keeps the API intact. Measured on Python 3.13: a 16,000-entry charset went from 1.89 s to 0.018 s, and a 16,000-entry `TRANSLATE` from 4.42 s to 0.041 s. We checked old vs new on 200,000 random inputs with every method called in random order, with no differences, and the Nexus, Align, Phylo, AlignIO and SeqIO tests and pre-commit pass. A maintainer (peterjc) noted that the whitespace-peek method was a recent addition with marginal impact; we replied that it makes things worse but is not the only cause, since `pop(0)` is also linear.

## Outcome
Still open. The maintainer asked whether the change was written without AI assistance and said any such use must be declared, pending the project's policy decision (#5241 vs #5388). We disclosed our tooling and said we would wait, and that they could close it if the policy requires. No merge decision yet.
