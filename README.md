# ci-artifacts

Process-replay reference logs for [jmbrunick/openpilot](https://github.com/jmbrunick/openpilot) (`ev-alpha`).

This repo follows the same published layout as upstream process replay:

- Branch: `process-replay`
- `ref_commit` — the ev-alpha SHA the refs were generated from
- `manifest.json` — inventory, filenames, sizes, and hashes
- `{case_id}__{process}__{ref_commit}.zst` — one compressed reference log per task

Refs are produced by ev-alpha's own harness (`test_processes.py --update-refs` and `assemble_replay_release.py`). They are not hand-edited.
