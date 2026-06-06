# DamageNexus Wiki Pages

These files are split GitHub Wiki pages generated from `DamageNexus_Wiki_Concepts_API.md`.

## How to install into the wiki repository

Copy all `.md` files from this folder into your cloned wiki repository:

```bash
cd /d/javaProjects/DN-wiki/DamageNexus-NeoForge26.1.2.wiki
cp /path/to/DamageNexus_Wiki_Pages/*.md .

git status
git add *.md
git commit -m "Split concepts and API wiki into pages"
git push origin "$(git branch --show-current)"
```

On Windows Git Bash, replace `/path/to/...` with the actual extracted folder path.
