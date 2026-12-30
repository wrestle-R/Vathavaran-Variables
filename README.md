# Vathavaran Variables

Save encrypted `.env` files for your GitHub repositories. Search for a variable by name to see which file has it, without revealing its value.

[Open the workspace](https://vathavaran-variable.vercel.app) · [Read the guides](https://vathavaran-variable.vercel.app/docs) · [Android preview](https://expo.dev/artifacts/eas/k-OK0GGHhh5ieZAVBmlW_tqWIDgADnl30EbHG3yrxcM.apk)

## Varte in T3 Code

Say **Open Varte** to browse saved files and their versions.

[Install the dashboard](https://github.com/wrestle-R/Agent-Tools/tree/main/Varte) · [Varte skill](skills/varte/SKILL.md) · [Web and mobile workflows](skills/vathavaran/references/workflows.md)

![Varte finding database variable names in two example files](docs/varte.png)

## In the terminal

```sh
npm install -g varte@latest
varte login
varte search DATABASE_URL --exact
```

Search checks the latest files you can access. Add `--history` to include earlier versions. Keep downloaded files out of Git.

[Upload or download a file](Go-cli/README.md) · [Access and privacy](https://vathavaran-variable.vercel.app/docs/security)
