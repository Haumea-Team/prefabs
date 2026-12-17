# Haumea community prefabs

Prefabs shared by Haumea Studio mappers. In Haumea, open the Asset Browser's **Prefabs** tab and click
**Get community prefabs** to download them into the **Community** folder.

## Sharing a prefab

Pick one of your prefabs in the Prefabs tab and click **Share with the community...**. That opens a new
issue here with the prefab filled in, or on your clipboard if it is large. Prefabs that use custom
models can't be shared.

## Reviewing (maintainers)

1. Check the prefab in Haumea: it places cleanly, uses only game models, and isn't a copy of
   someone else's work.
2. Save it as `<name>.haumea` in this repository (a folder is fine; letters, digits, `_ - . /` and
   spaces only).
3. Rebuild the index with the script from the Haumea Studio repository:

       python3 tools/release/build_prefab_index.py <this checkout> --author "<file>.haumea=<name>"

4. Commit the prefab and `index.json` together, and close the issue.

Every entry in `index.json` needs its `sha256`; the editor skips entries without one.
