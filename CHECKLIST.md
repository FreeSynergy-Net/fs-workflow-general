# Open work - fs-workflow-general

Open lines end in their class: REAL (doable now), WAITS and the owner, DECISION, LATER.

- [x] First set `people-install` (installing people with the identity service) as a DRAFT file `flows/people-install.toml`, nine recipe steps in the recipe order (28.12.). It is NOT claimed to load: the notation reader may refuse it (words that are not declared, placeholder version 0.0.0). Not yet read by the reader.
- [ ] Run the file through the notation reader (`read_short`) and the load check against the declarations; record the refusals here · REAL
- [ ] Flow step 1: word `packages.fetch` of module packages does not exist yet: flow step 1 waits (the module declares package.install, package.update, package.open, package.uninstall, job.cancel only) · WAITS module packages
- [ ] Flow step 2: word `packages.install-closure` of module packages does not exist yet: flow step 2 waits (needs the closure transaction; `freesynergy-filesystem` is not an offer yet) · WAITS module packages
- [ ] Flow step 3: word `starter.open` of module starter does not exist yet: flow step 3 waits; also open: which repo is the `requires` entry for the starter (`fs-kernel-starter` is a guess) · WAITS starter
- [ ] Flow step 4a: `me.create` of module person exists (contract 0.0.5, human_only); the flow uses the `confirmed` form (operator `confirm` step before the call, no text in the file). The exact shape of that step is unchecked against the loader · REAL
- [ ] Flow step 4b: word `person.create` (recipe name `people.person.create`) of module person does not exist yet: flow step 4b waits (only `person.profile.create` exists, a profile is never a person). Also open: the recipe says module `people`, the declared module is `person` · WAITS module person
- [ ] Flow steps 5 to 9: words `kanidm.fetch-release`, `kanidm.render-config`, `kanidm.start`, `kanidm.mirror-person`, `kanidm.record` of module kanidm do not exist yet: flow steps 5, 6, 7, 8 and 9 wait (`fs-connection-kanidm` is a library with an example and has no commands sheet) · WAITS connection kanidm
- [ ] Versions: every undeclared word is written with the placeholder version 0.0.0; replace each by the declared `word@version` when the word exists; the version of `me.create` (0.0.5) is the contract version of its declaration, check that the loader pins that one · WAITS the words
- [ ] Set `requires` (packaging/sets.list) lists fs-module-packages, fs-kernel-starter, fs-module-person, fs-connection-kanidm besides fs-module-workflow; confirm the names against the packages that will declare the words · DECISION
- [ ] First tag, after the stage step is settled (flows are committed here, so `packaging/stage.sh` and a pin are not needed unless the flows move to a source repo) and a green check run · WAITS first set
- [ ] Packaging an empty set folder is untested; confirm `fs-blueprint package set workflows flows` accepts it or wait for the first set · REAL
- [ ] Decision shared with fs-workflow-flows: own check workflow or a set-repo mode in the shared check (the own check runs today) · DECISION
- [ ] Identity job is a copy of the shared job and must become the shared caller · WAITS tool (shared caller)
- [ ] Windows: same tool gaps as fs-workflow-flows (no MSI from `package set`, no data mode for set repos in `_windows-check.yml`); the release caller keeps `windows-targets: x86_64` and the first tag run may fail on the Windows leg · WAITS tool
