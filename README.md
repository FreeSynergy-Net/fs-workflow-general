# fs-workflow-general

Data package: GENERAL workflow sets that belong to no single module, for example install and update, first start, and installing people with the identity service. It holds no code.

## Rules for a general set

1. A general set may name words of several modules.
2. Each word is checked at load against the declaration of its own module, at the `word@version` pinned from the `requires` of the set.
3. A module that is not in `requires` is refused.
4. The set grants no right: every step runs as the actor of the run, through the door.
5. Human-only words appear only as the `confirmed` variant.
6. Flows here are DRAFTS until the words they name exist.
7. No crate named `fs-workflow-general` may ever exist in `fs-module-workflow`: its crate prefix is `fs-workflow-*`.

## Package

- **Set:** `general`, folder `flows/`, listed in `packaging/sets.list`; it requires `fs-module-workflow` and the modules its flows name (see `packaging/sets.list`). Version = tag of this repo.
- **Licence:** `MIT OR Apache-2.0` (`LICENSE-MIT`, `LICENSE-APACHE`), like every repository of ours.
- **Model:** the layout follows `fs-workflow-flows`, which holds the flows of the tool repo.

Written with the help of Claude (Anthropic).
