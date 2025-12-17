# Repository Setup

## 1. Local Initialization
After cloning the repo, you must download the style rules defined in `.vale.ini`.

```bash
# Run this in the repo root
vale sync
```

*Note: You need the Vale CLI installed (`brew install vale` or via extension).*

## 2. GitHub Branch Protection

To enforce quality checks:

1. Go to **Settings > Branches > Add rule**.
2. Pattern: `main`.
3. Check: **Require status checks to pass**.
4. Select jobs: `Spelling Check`, `Grammar Check`, `Style Guide Check`.
