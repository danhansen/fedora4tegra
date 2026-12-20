## Scope

<!-- See CONTRIBUTING.md for the worked example and docs/testing.md for test selection. -->

- Which boards, module variants, profiles and boot paths use the changed code?
- Link the source and packaging reviews. Identify the donor and any deliberate differences.
- Which artifact inputs change? Which existing artifacts retain their original provenance?

## Evidence

- Include the parent commit and the output of `make -C integration check-pins`.
- For a candidate, identify the exact build receipt, snapshot and image used, as applicable.
- Identify checks run, checks pending, and who will verify the candidate.
- For a boot change, describe how the known working entry is preserved.
- For a distribution change, identify the packages and redistribution review.

Keep local operator settings, private logs, firmware keys and vendor archives out of the review.
