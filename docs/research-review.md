# ActionCue documentation review

Review date: 28 October 2026. Branch: `docs/research-review`, created from `master` at `d3e3c91`.

## Proposed changes

The [README](../README.md) now opens with the two contributions: the uncertainty-to-action binding framework and the process-transparency visualization. It provides paper, demo, reproduction, and citation navigation; explains Case C as process oversight; retains all seven cases; and states the synthetic-case, domain-validation, and human-study limitations. Case E is documented as `escalate / blocking`. Dependencies are described as requirements, with their actual bounds, rather than a lockfile.

The citation preserves all three authors and uses the verified arXiv identifier and DOI. The workshop association comes from the [arXiv record](https://arxiv.org/abs/2608.16428); the DOI is for the preprint, not workshop proceedings. The published abstract and paper were not edited.

The proposed files are `README.md`, `docs/images/actioncue-case-c.png`, and this report. The supplied `ActionCue_Brief.md` remains untouched and outside the proposed changes. The earlier uncommitted documentation draft was carried onto this branch; no commit or push was made.

## Verification results

Checks used the existing macOS environment: Python 3.12.6, Streamlit 1.57.0, pytest 9.0.3, and CairoSVG 2.9.0. Commands below use the repository's `.venv`.

| Check or command | Observed result |
|---|---|
| `.venv/bin/python -m pip --disable-pip-version-check install -r requirements.txt` | All declared requirements already satisfied; no dependency upgrade performed. |
| `.venv/bin/python -m pip --disable-pip-version-check check` | No broken requirements. |
| `.venv/bin/python -m pytest tests/` | **11 passed in 0.01 s.** |
| `source .venv/bin/activate`, then `pytest tests/` | **11 passed in 0.01 s.** Original console invocation also works. |
| `.venv/bin/python -m streamlit run app.py --server.headless true --server.address 127.0.0.1 --server.port 8512 --browser.gatherUsageStats false` | Local server started successfully. The alternate port avoids occupying the documented default, 8501. Server stopped after checking. |
| Inline Streamlit `AppTest` loop over both modes and all seven case IDs | **14/14 executions without app exceptions**; default case C confirmed. |
| `.venv/bin/python /absolute/path/to/actioncue/export_figures.py`, with a temporary working directory | Six non-empty SVG/PDF pairs and one HTML index generated, without overwriting repository figures. |
| Compare regenerated SVGs and index against existing exports | All six SVGs and `index.html` match byte for byte. |
| Rasterize existing and regenerated comparison PDFs at the same scale | PNGs match pixel for pixel. |
| Compose all seven cases and compare with README rows | All seven documented action/force pairs match, including C `complete / mandatory` and E `escalate / blocking`. |
| Relative README/report links, PNG decoding, and `git diff --check` | Pass. |
| SHA-256 comparison of protected tracked files against the starting snapshot | Engine, rules, models, tests, cases, UI, renderers, requirements, configuration, license, and existing figure files unchanged. |

Installation was checked against an already populated environment, not a fresh network install. Python 3.11 and Windows were not exercised. AppTest checks Python-side execution; it does not verify browser layout, hover/click interactions, or human performance. Existing Streamlit deprecation warnings for `components.v1.html` and `use_container_width` remain. These checks establish tested implementation behavior, not model validity or decision-making benefits.

## Figure provenance

The [inline PNG](images/actioncue-case-c.png) is a whole-page rasterization of the existing tracked [comparison PDF](../figures/figure_2_three_way.pdf), not a mockup or a browser screenshot. Both candidate PDFs were inspected before selecting the comparison. Attribution remains with Chisom Anyabolu, Akshat Dubey, and Georges Hattab.

```bash
pdftoppm -f 1 -singlefile -scale-to 2400 -png \
  figures/figure_2_three_way.pdf docs/images/actioncue-case-c
```

The result is 2400 x 1294 pixels (112,868 bytes), uniformly scaled with no cropping or scientific-content edits. Labels and the completion-to-cue arrow were visually inspected. The exact pixel match to a fresh export confirms consistency with the present renderers and case data.

Source PDF SHA-256: `fc410a4fbbbce2f587c8876eeb12aa113a16623e71eaa938e4c15adb904c60b4`.

PNG SHA-256: `26bbe88db850f121b936ce34dea44cc8353b9dd6eb6e0f0d0b085a7b92849c63`.

## Paper-to-code consistency review

Reference: [arXiv:2608.16428v1 PDF](https://arxiv.org/pdf/2608.16428v1), Table 1 and section 3. The table was checked visually on PDF page 3, including column alignment and dagger markers. Source: [`CONSTRAINT_MATRIX` and composition](../engine.py). The local, untracked `SPEC.md` was inspected and matches the implemented matrix; it is not a public README dependency.

| Pairing | Published Table 1 | Present engine | Review implication |
|---|---|---|---|
| `inspect / blocking` | Permitted only after a safety lift (dagger). | Rejected. | A custom `inspect / mandatory` rule under high harm raises to blocking, then fails validation; this was reproduced without editing source or tests. |
| `escalate / strong` | Permitted as a base pairing. | Rejected. | Missing from the engine's allowed set. |
| `abstain / mandatory` | Permitted as a base pairing. | Rejected. | Missing from the engine's allowed set. |
| `reassess / blocking` | Permitted only after a safety lift (dagger). | Accepted without distinguishing base from lifted assignment. | The single matrix does not encode the paper's base-versus-lift restriction. |

The paper permits 16 final pairings, while the engine permits 13. No engine final pairing falls outside the paper's final-output set. The seven supplied cases pass, but do not cover all published pairings. These differences require scientific review; neither the matrix nor the tests were changed.

Other differences or ambiguities for review:

- **Responsible actor:** section 3 assigns the actor through a firing rule. [`Rule`](../models.py) has no actor field; composition takes `Case.expected_actor`.
- **Supporting compatibility:** section 3 qualifies supporting cues by compatibility. Composition retains every lower-precedence firing without an explicit compatibility check.
- **Sensitivity scope:** section 3 includes approaching a threshold; [`rules.py`](../rules.py) implements inclusive interval containment only, with no proximity margin.
- **Action wording:** section 3 mentions reassessment for a fragile interval, whereas section 4.2's disaster example and the implemented sensitivity rule use `inspect`. This is an ambiguity to clarify, not grounds for automatically changing the rule.

Case E's corrected README output agrees with the validity rule's `escalate` action, the existing test, and the paper's force-only safety-modifier policy. Both high-harm and low-reversibility flags are present; the modifier raises force once from mandatory to blocking and preserves the action.

## Links and unresolved verification

The [arXiv record](https://arxiv.org/abs/2608.16428) confirms the exact title, author order, year, identifier, subject, workshop comment, and [arXiv DOI](https://doi.org/10.48550/arXiv.2608.16428). The versioned PDF was downloaded and inspected. Its running header contains an unresolved publisher DOI placeholder; no proceedings DOI was inferred or added.

The [demo URL](https://actioncue.streamlit.app/) is identified in the paper. A fresh automated fetch returned a Streamlit CSS-preload error. No normal browser was connected, so live interactive availability remains **unverified**. This observation does not distinguish a temporary hosting/reader problem from an application error. The README discloses the uncertainty and retains local execution instructions; no deployment or application-code repair was attempted.

No scientific-engine, rule, data-model, example-case, test, dependency, rendering, or deployment change is proposed. Approval is required before any commit or push, as requested.
