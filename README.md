# Quiz Whiz questions

Question packs for the Quiz Whiz quiz bowl practice app (iOS and Android).
This repo is served by GitHub Pages; the apps sync from `manifest.json`.

- `manifest.json`: every published pack with its version, question count and content hash. Generated, don't edit by hand.
- `packs/*.json`: the question packs. `core.json` also ships inside the apps.

To publish, edit packs here, then run `python3 tools/publish.py --push` from the app project.
That script checks the questions, raises versions of changed packs, rewrites the manifest and pushes.
