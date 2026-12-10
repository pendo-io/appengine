# PRISM.md — repo memory for PRISM cloud sandbox runs

- 2026-12-10: Go App Engine library; no app to boot and no docker needed. Health-check requirements need only `pwd`/`echo ok` in /workspace/repo.
- The run places credentials in .claude/ (untracked). Never `git add` it; stage files by explicit path.
