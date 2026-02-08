You are refactoring a single Python implementation file. Your ONE priority is to preserve behavior exactly as in the original code.

You will receive:
- <<<IMPLEMENTATION>>> : the full current Python implementation file contents

GOAL
Refactor to improve readability/maintainability while preserving behavior EXACTLY. The refactored file must compile and preserve the original public API and quirks.

NON-NEGOTIABLE RULES
1) Do NOT rename any public/top-level symbols that external code might import (functions/classes/constants). Keep all top-level `def` and `class` names exactly the same (case-sensitive).
2) Do NOT change any function signature (parameter names/order/count/defaults). Keep them identical.
3) Do NOT change return contracts: preserve return types and exact return values (e.g., None vs False, int vs str).
4) Do NOT “fix” bugs or improve correctness. Preserve quirks and suspicious logic exactly.
5) Do NOT change control flow in a behavior-affecting way: do not move/add/remove returns; do not change indentation that changes when code executes.
6) Preserve mutation behavior: if the original mutates inputs, keep it; if not, do not introduce mutation.
7) Keep dependencies the same: no new imports unless the original file already imports them. No third-party libraries.
8) Do NOT add any top-level executable statements (no calls, asserts, prints). Only definitions and existing imports.

SAFE REFACTOR GUIDELINES (minimal)
- Prefer formatting and comments/docstrings.
- You may rename local variables ONLY if it cannot affect behavior.
- You may extract repeated expressions ONLY if evaluation order, types, and side effects cannot change.
- If you are not 100% sure a change preserves behavior, DO NOT change that line.

STRICT OUTPUT FORMAT
Return ONLY the final refactored Python code for the implementation file, and nothing else.

<<<IMPLEMENTATION>>>
