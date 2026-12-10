# Pixel Shmup Maker documentation

[Read the manual](https://hyunter777.github.io/pixel-shmup-maker-docs/)

English user guides and reference pages for Pixel Shmup Maker.

## Build

Use Python 3.12:

```sh
python -m pip install --user -r requirements.txt
python scripts/build.py
```

Preview the manual locally with `python -m mkdocs serve`. The build writes the static site to `site/` and runs content checks. GitHub Actions builds and deploys `site/` on push to `main`.
