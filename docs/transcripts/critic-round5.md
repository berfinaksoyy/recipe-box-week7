# Critic review — Task 3: Ingredient scaling (Round 5)

Review of [main.py](file:///Users/berfin/recipe-task-c/main.py) and [test_main.py](file:///Users/berfin/recipe-task-c/test_main.py) against [docs/RUBRIC.md](file:///Users/berfin/recipe-task-c/docs/RUBRIC.md) and the findings in [docs/transcripts/critic-round4.md](file:///Users/berfin/recipe-task-c/docs/transcripts/critic-round4.md).

## Verification of Round 4 Findings

1. **Range detection with mixed-fraction upper bounds (`"1 - 1 1/2 cups flour"`, `"1–1 1/2 cups flour"`)**:
   - **Status**: **FIXED**
   - **Verification**: [main.py#L158-L163](file:///Users/berfin/recipe-task-c/main.py#L158-L163) now restricts `is_hyphenated_mixed` to a single dash separator with no surrounding whitespace (`len(sep) == 1 and sep in _DASH_CHARS`) and a simple fraction on the right (`^\d+\s*/\s*\d+$`). Ranges such as `"1 - 1 1/2 cups flour"`, `"1–1 1/2 cups flour"`, `"1 - 3/4 cup"`, and `"1–1½ cups oats"` no longer trigger `is_hyphenated_mixed`, so both bounds are scaled, while true hyphenated mixed fractions like `"1-1/2 cups flour"` still bypass range splitting and scale via `single_match` ([main.py#L175-L181](file:///Users/berfin/recipe-task-c/main.py#L175-L181)).

2. **Non-fraction Unicode numerals (superscripts `¹`, `²`, `³`) corrupted by `_normalize_fractions`**:
   - **Status**: **FIXED**
   - **Verification**: [main.py#L90-L97](file:///Users/berfin/recipe-task-c/main.py#L90-L97) guards fraction conversion with `if val % 1 != 0:` and `if frac.denominator > 1:`, leaving integer category `"No"` characters like `¹`, `²`, and `³` intact while still converting vulgar fractions (`½`, `¾`, etc.).

3. **Missing automated tests for mixed/vulgar fraction ranges and non-fraction Unicode numerals**:
   - **Status**: **FIXED**
   - **Verification**: Exact assertions were added in [test_main.py#L410-L415](file:///Users/berfin/recipe-task-c/test_main.py#L410-L415), [test_main.py#L519-L547](file:///Users/berfin/recipe-task-c/test_main.py#L519-L547) (`test_scale_recipe_ranges_with_mixed_and_vulgar_fractions`), and [test_main.py#L550-L572](file:///Users/berfin/recipe-task-c/test_main.py#L550-L572) (`test_scale_recipe_non_fraction_unicode_numerals_preserved`).

---

## 1. Correctness: PASS

- **Leading quantities scaled**: `scale_ingredient` ([main.py#L129-L183](file:///Users/berfin/recipe-task-c/main.py#L129-L183)) and `_parse_quantity` ([main.py#L112-L126](file:///Users/berfin/recipe-task-c/main.py#L112-L126)) accurately scale integers, decimals (including leading-dot `.5`), simple fractions, mixed fractions (space-separated, hyphenated, and Unicode vulgar fractions), Unicode fraction slashes, and ranges (with ASCII/Unicode dashes or `to`).
- **Non-leading-number ingredients unchanged**: Ingredients without a leading quantity fall through to [main.py#L183](file:///Users/berfin/recipe-task-c/main.py#L183) and return unchanged; ordinals ([main.py#L140-L141](file:///Users/berfin/recipe-task-c/main.py#L140-L141)), percentages ([main.py#L147-L148](file:///Users/berfin/recipe-task-c/main.py#L147-L148), [main.py#L165-L166](file:///Users/berfin/recipe-task-c/main.py#L165-L166)), and zero-denominator fractions ([main.py#L118-L122](file:///Users/berfin/recipe-task-c/main.py#L118-L122)) are preserved unchanged.
- **Readable output**: `_format_quantity` ([main.py#L69-L80](file:///Users/berfin/recipe-task-c/main.py#L69-L80)) rounds to 8 decimal places, strips trailing zeros and `.0` for whole numbers, preserves tiny positive values via `:.8g`, and raises `OverflowError` on `inf`/`nan`.
- **`factor` validation**: `get_scaled_recipe` ([main.py#L222-L236](file:///Users/berfin/recipe-task-c/main.py#L222-L236)) returns 422 via FastAPI for non-numeric/missing `factor`, 400 `"factor must be a positive number"` for `nan`/`inf`/`<= 0` ([main.py#L225-L226](file:///Users/berfin/recipe-task-c/main.py#L225-L226)), and 400 `"factor causes numeric overflow"` on `(OverflowError, ValueError)` ([main.py#L234-L235](file:///Users/berfin/recipe-task-c/main.py#L234-L235)).
- **Unknown recipe and non-mutation**: Unknown IDs return 404 `"unknown recipe"` ([main.py#L229-L230](file:///Users/berfin/recipe-task-c/main.py#L229-L230)); only a `SELECT` is executed and the returned dict is scaled in memory without modifying the database ([main.py#L227-L236](file:///Users/berfin/recipe-task-c/main.py#L227-L236)).

## 2. Tests: PASS

- Every rubric rule and failure case is covered with exact value assertions across [test_main.py#L135-L572](file:///Users/berfin/recipe-task-c/test_main.py#L135-L572), including integers (`L135-L149`), decimals (`L152-L167`), simple fractions (`L170-L183`), no leading numbers (`L186-L195`), float noise / no `.0` / tiny factors (`L198-L213`, `L430-L439`), invalid/overflow factors (`L216-L263`, `L283-L293`, `L418-L427`), unknown recipe 404 (`L372-L375`), non-mutation (`L378-L393`), mixed/vulgar fraction ranges (`L519-L547`), and non-fraction Unicode numerals (`L550-L572`). *(Note: no commands were run per review instructions, so test coverage was verified by code inspection.)*

## 3. Clarity: PASS

- Scaling/parsing logic is cleanly decomposed into small, single-purpose helpers with docstrings: `_format_quantity` ([main.py#L69-L80](file:///Users/berfin/recipe-task-c/main.py#L69-L80)), `_normalize_fractions` ([main.py#L83-L101](file:///Users/berfin/recipe-task-c/main.py#L83-L101)), `_parse_quantity` ([main.py#L112-L126](file:///Users/berfin/recipe-task-c/main.py#L112-L126)), and `scale_ingredient` ([main.py#L129-L183](file:///Users/berfin/recipe-task-c/main.py#L129-L183)).
- No dead code or unused imports in [main.py#L13-L24](file:///Users/berfin/recipe-task-c/main.py#L13-L24) or [test_main.py#L1-L3](file:///Users/berfin/recipe-task-c/test_main.py#L1-L3); variable and helper names clearly reflect what they hold.

VERDICT: APPROVE
