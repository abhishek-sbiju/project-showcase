# Invariant (BigO)

Interactive algorithm and chess study decks at **[invariant.org.in](https://www.invariant.org.in/)**, plus an owner-only personal tracking system.

- **37 algorithm decks**, 2,171 slides and 385 step-through visualisers. Each visualiser runs the real algorithm and records one snapshot per executed line, so the animation can't disagree with the code it shows. Predict mode asks you for the next step before showing it, and spaced repetition resurfaces problems when they're due.
- **1,128 chess puzzles**, decoded exactly from a book's diagram font by a decoder that checks itself, with every solution line replayed for legality.
- **Checks that read the built pages**, not the generators. One found that the right quiz answer was the longest option in 94% of 581 drills. Today it's 0% across 1,241 drills, and the check fails the build if any deck gets worse.

## Public code

**[github.com/abhishek-sbiju/invariant](https://github.com/abhishek-sbiju/invariant)** is an extract regenerated from the private repo by an allowlisting, redacting, secret-scanning export script. It includes one complete deck that builds with one command, the slide engine, the two-device merge rules and their tests, the security rules, the edge gate that protects the private pages, and the chess decoder.

## What stays private

One person's life-tracking data, chess puzzle data extracted from books that can't be redistributed, and course exam papers.

[All projects](../../README.md)
