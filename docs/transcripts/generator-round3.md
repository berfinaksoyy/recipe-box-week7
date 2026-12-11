# Generator Round 3 — Fixes for Round 4 Feedback

## Summary of Changes

In response to the Critic's Round 4 review ([docs/transcripts/critic-round4.md](file:///Users/berfin/recipe-task-c/docs/transcripts/critic-round4.md)), all three items under "VERDICT: REVISE" were fixed and tested:

### 1. Code Changes in `main.py`
- **Range Detection vs. Hyphenated Mixed Fractions (Item 1)** ([main.py#L158-L163](file:///Users/berfin/recipe-task-c/main.py#L158-L163)):
  - Tightened `is_hyphenated_mixed` in `scale_ingredient` to require `len(sep) == 1 and sep in _DASH_CHARS` (no surrounding whitespace around the dash), `q1_str.strip()` matching `^\d+$`, and `q2_str.strip()` matching a simple fraction `^\d+\s*/\s*\d+$`.
  - Ranges with mixed-fraction or simple-fraction bounds (e.g., `"1 - 1 1/2 cups flour"`, `"1–1 1/2 cups flour"`, `"1 - 3/4 cup"`) are no longer misclassified as hyphenated mixed numbers and now scale both bounds accurately.
- **Unicode Fraction Normalization Guard (Item 2)** ([main.py#L88-L97](file:///Users/berfin/recipe-task-c/main.py#L88-L97)):
  - Restricted `_normalize_fractions` to only convert Unicode category `"No"` characters whose numeric value is actually fractional (`val % 1 != 0` and `frac.denominator > 1`).
  - Non-fraction numerals such as superscripts (`¹`, `²`, `³`) are left untouched instead of being converted into fractions like `"2/1"`.

### 2. Test Additions in `test_main.py` (Item 3)
- `test_scale_ingredient_mixed_fraction_and_units` ([test_main.py#L410-L415](file:///Users/berfin/recipe-task-c/test_main.py#L410-L415)): Added unit assertions for ranges with mixed/simple/vulgar fractions (`"1 - 1 1/2 cups flour"`, `"1–1 1/2 cups flour"`, `"1 - 3/4 cup"`, `"½ - 1 tsp salt"`) and superscript preservation (`"100 g flour²"`, `"1 pinch salt¹"`).
- `test_scale_recipe_ranges_with_mixed_and_vulgar_fractions` ([test_main.py#L519-L547](file:///Users/berfin/recipe-task-c/test_main.py#L519-L547)): Tests `/recipes/{id}/scaled` for ranges containing mixed fractions, en-dash separators, `to` separators, and Unicode vulgar fractions.
- `test_scale_recipe_non_fraction_unicode_numerals_preserved` ([test_main.py#L550-L572](file:///Users/berfin/recipe-task-c/test_main.py#L550-L572)): Tests `/recipes/{id}/scaled` to verify superscript numerals (`¹`, `²`, `³`) remain preserved.

## Verification
Ran test suite:
```bash
~/recipe-box-week7/.venv/bin/python -m pytest -q
```
Result: `33 passed, 1 warning in 0.35s`.

No commits were created.
