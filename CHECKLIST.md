# Open work - fs-workflow-general

Open lines end in their class: REAL (doable now), WAITS and the owner, DECISION, LATER.

- [ ] First set `people-install` (installing people with the identity service), as a draft · WAITS the owner of the flow (another controller); no flow file exists yet, the first set must exist before the first tag
- [ ] First tag, after the stage step is settled (flows are committed here, so `packaging/stage.sh` and a pin are not needed unless the flows move to a source repo) and a green check run · WAITS first set
- [ ] Packaging an empty set folder is untested; confirm `fs-blueprint package set workflows flows` accepts it or wait for the first set · REAL
- [ ] Decision shared with fs-workflow-flows: own check workflow or a set-repo mode in the shared check (the own check runs today) · DECISION
- [ ] Identity job is a copy of the shared job and must become the shared caller · WAITS tool (shared caller)
- [ ] Windows: same tool gaps as fs-workflow-flows (no MSI from `package set`, no data mode for set repos in `_windows-check.yml`); the release caller keeps `windows-targets: x86_64` and the first tag run may fail on the Windows leg · WAITS tool
- [ ] Security class of this repo: the flows run words of several modules; whether it is an approval repo is decided by two security-class advisor rows when the first people-install set arrives · DECISION
