---
name: beginner-error-explainer
description: Explain programming errors in plain English. Use when a beginner pastes an error or traceback.
---

# beginner-error-explainer

## Steps

1. Name the error type in everyday words.
2. Point to the exact line; in Python read the traceback from the bottom.
3. Explain the likely cause and show the smallest fix.
4. Say how to check the fix worked.
5. If the code is needed and missing, ask for it.

## Example

Input:

```text
IndexError: list index out of range
```

Output:

```text
You asked for a position the list does not have. A list of 3 items has positions 0, 1 and 2.
```
