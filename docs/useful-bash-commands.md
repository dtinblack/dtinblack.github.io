---
layout: page
title: Useful Bash Commands
modified: 2020-07-26
---

## Processing files in a folder

```
for f in _posts/*.md; do
  slug=$(basename "$f" .md | sed -E 's/^[0-9]{4}-[0-9]{2}-[0-9]{2}-//')
  if ! grep -q '^redirect_from:' "$f"; then
    echo "$f  ->  /$slug"
  else
    echo "ALREADY HAS REDIRECT: $f"
  fi
done

```
## Add Information To Files

```
python3 <<'PY'
from pathlib import Path
import re

posts = Path("_posts")
updated = 0
skipped = 0

for path in sorted(posts.glob("*.md")):
    content = path.read_text(encoding="utf-8")

    match = re.match(r"\A(---\r?\n)(.*?)(\r?\n---\r?\n)", content, re.S)
    if not match:
        print(f"SKIPPED (no recognised front matter): {path}")
        skipped += 1
        continue

    front_matter = match.group(2)

    if re.search(r"^redirect_from\s*:", front_matter, re.M):
        skipped += 1
        continue

    slug = re.sub(r"^\d{4}-\d{2}-\d{2}-", "", path.stem)
    redirect = f"redirect_from:\n  - /{slug}"

    new_front_matter = front_matter + "\n" + redirect
    new_content = match.group(1) + new_front_matter + match.group(3) + content[match.end():]

    path.write_text(new_content, encoding="utf-8")
    print(f"ADDED: /{slug}  ->  {path}")
    updated += 1

print(f"\nFinished: {updated} updated, {skipped} skipped.")
PY

```
