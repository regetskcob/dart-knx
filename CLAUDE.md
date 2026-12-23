# dart-knx

Public KNX libraries (BSD 3-Clause): Dart packages in `packages/`, the Python package in
`python/kberry`, shared test vectors in `test-vectors/`. Overview in `README.md`.

- Before every push, the same as the CI: `dart format -l 120 packages`, `dart analyze --fatal-infos packages`, `dart test` in both packages, `pytest` in `python/kberry`.
- The FT1.2 implementations in Dart and Python must pass the same vectors. Change them with `packages/knx_io/tool/make_vectors.dart`, never by hand.
- Publishing to pub.dev and PyPI runs through the workflows, not from a machine.
- Public repository: no private addresses, project files or keys. Code, docs and issues in English, commits in German.
