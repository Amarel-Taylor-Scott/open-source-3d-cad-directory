# Contributing

This repository is a curated, machine-readable directory of open-source 3D
modeling, sculpting, VFX, parametric CAD, ECAD, BIM, mesh processing,
simulation, 3D game engine, WebGL, 3D reconstruction, and 3D MCP programs.
Listings are pointers to canonical upstream pages; no third-party code is
vendored.

## Add or update an entry

1. Edit [`data.py`](data.py) to add or update a `Tool(...)` entry with the
   matching `Category`, `open_source` flag, verified SPDX license identifier,
   concise factual note, searchable tags, and canonical HTTPS URL.
2. Run `python3 main.py generate` to refresh `README.md`.
3. Run `PYTHONPATH=. python3 -m pytest -q` and confirm every check passes.
4. Open a pull request completing the disclosure checklist.

## Quality bar

- Accuracy over count: omit any project whose canonical URL, open-source
  status, or SPDX license cannot be confirmed from upstream sources.
- Prefer canonical HTTPS project homepages or official source repositories.
- `python3 main.py generate` must leave `README.md` clean in CI.
