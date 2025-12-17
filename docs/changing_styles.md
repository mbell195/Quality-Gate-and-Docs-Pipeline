# How to Change Style Guides

This workflow supports "hot-swapping" style guides. You can switch from Google to Microsoft or RedHat in under a minute.

## Available Style Guides (MIT/Open Source)
We support any package listed in the [Vale Package Library](https://vale.sh/hub/).

| Style Guide | Best For | Strictness |
| :--- | :--- | :--- |
| **Google** | Developer Documentation | High |
| **Microsoft** | General Technical Writing | High |
| **RedHat** | Enterprise Software | Medium |
| **write-good** | General English Prose | Low (Suggestions only) |
| **alex** | Inclusive/Non-offensive language | N/A (Focuses on tone) |

## How to Switch

### 1. Edit Configuration (`.vale.ini`)
Open `.vale.ini` in the root directory. You will see the section `STYLE GUIDE SELECTION`.

**Example: Switching from Google to Microsoft**

Change this:
```ini
Packages = Google
...
[*.md]
BasedOnStyles = Vale, Google
```

To this:

```ini
Packages = Microsoft
...
[*.md]
BasedOnStyles = Vale, Microsoft
```

### 2. Update Local Rules

Run the sync command to delete old rules and download the new ones:

```bash
vale sync
```

### 3. Verify

Open a Markdown file. You should now see errors based on Microsoft's rules (e.g., specific capitalization or prohibited words) instead of Google's.

### 4. Push

Commit the change to `.vale.ini`. The GitHub Action will automatically read the new config, download the Microsoft rules, and enforce them on the Pull Request.
