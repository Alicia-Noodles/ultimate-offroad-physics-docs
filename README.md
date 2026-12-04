# Ultimate Off-Road Physics documentation

Edit Markdown in `content/`. This site uses the same Zensical workflow as Ultimate Mass Projectiles. From this directory with Python 3.12:

```shell
python -m pip install -r requirements.txt
zensical serve
```

For a release, run `zensical build --clean --strict`. Ensure the generated `docs/` directory contains an empty `.nojekyll` file. Commit the source and output together. GitHub Pages serves the main branch's /docs directory.
