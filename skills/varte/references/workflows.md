# Varte workflows

## Find a saved file

The [Agent Tools installer](https://github.com/wrestle-R/Agent-Tools/tree/main/Varte) provides `varte-tools`. Check `varte --help` before using the separate [Vathavaran CLI](https://github.com/wrestle-R/Vathavaran-Variables/tree/main/Go-cli). Version 2.1.0 supports search and exact version downloads. Use `varte status` to check the session and `varte login` for browser sign-in.

```sh
varte-tools list --repository example/shop
varte-tools search DATABASE_URL --exact --repository example/shop
varte search DATABASE_URL --exact --owner example --repo shop --json
```

Search checks the latest version of each file. Add `--history` for older versions. Exit 2 means partial results and 130 means cancellation. Never report a missing name as definitive after an incomplete search. If only the native CLI is available, use plain `varte list` for a listing. Its `--json` output contains file bodies.

## Snapshot fallback

Create a private file with `mktemp --suffix=.html` and redirect `varte-tools snapshot` into it. Add `--repository owner/repo` for a single project. In T3 Code pass its absolute path to `html_preview`, then call `html_render` with the reported height. Remove the file afterwards. The snapshot filters saved filenames locally. Use the search command for variable names.

## Transfer a file

Confirm the GitHub remote, saved directory label and filename against the project's configuration. Use an empty directory label for the repository root. Keep distinct files separate and verify local secret paths are ignored and untracked. Skip placeholder examples.

```sh
varte push -f apps/api/.env.production --owner example --repo shop --directory apps/api --name .env.production
varte pull --id SAVED_ID --output apps/api/.env.production
```

Pass the file path, never the contents. Confirm a push only after the CLI succeeds. If it fails, preserve local edits and report what is pending. Never pull to repair a failed push.

For a pull, verify the saved ID and destination. Use an explicit local path independent of remote labels. Only use `--force` with explicit overwrite approval.
