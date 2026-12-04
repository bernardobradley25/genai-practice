# Option-selection follow-up

This evidence records the November 23 fix for a clear option choice receiving only an acknowledgment instead of an immediate review card. Choosing an option prepares a proposal; only the **Reflow the week** button applies it.

- [Original live failure](baseline-live.json): “option 1 then” did not produce a review card.
- [Before-fix regression output](baseline-tests.txt): 11 of the 28 added option-selection checks failed.
- [Final logic checks](final-tests.txt): 85 passed, including the 28 new checks.
- [Final API checks](api-tests.txt): 15 passed.
- [Seven live follow-up scenarios](final-live.json): four clear choices produced proposals; three uncertain or unavailable choices stayed discussion-only.
- [Review-card screenshot](immediate-review.jpg): original/proposed values and explicit apply/dismiss controls.
- [Typecheck output](typecheck.txt).
- [Contemporaneous release verification](Release%20verification.txt).
- [Published code change](https://github.com/bernardobradley25/genai-practice/pull/7).

The release note predates video production; its statement that the recording was outstanding is historical. The completed video is now linked from the [main README](../../README.md#demo-video). The short browser accessibility capture is retained as a raw artifact, not standalone proof of the full interaction. Absolute local home-directory paths in the baseline test log were normalized to `/workspace/reflow/`; assertions and outcomes were preserved.

These tests used fictional athlete data and AI-assisted QA, not independent participant research or validation of training effectiveness.
