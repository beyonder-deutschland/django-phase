# Changelog

**0.6.1** (2026-12-02)

* **Breaking:** every tox environment installs its Django version together with the package's `dependencies`, so the
  dependencies fit that Django version, and runs `uv pip check` before the tests. A package whose environment is
  inconsistent, e.g. because a dependency of its newest release does not support an older Django version in the
  matrix, used to run its tests anyway and now fails in `commands_pre`
* Added `additional_test_combinations`: `TestCombination(python=[...], django=[...], packages={...})` entries add
  tox environments such as `django52-djangocms50` and CI jobs that pin package versions on top of the Python × Django
  matrix. `render-templates` stops if a combination uses a Python or Django version the package does not support,
  pairs versions Django does not support or lists a package version that is not a release version such as `5.0`
* The rendered CI lists its test jobs explicitly instead of as a Python × Django product with exclusions. Job names
  stay the same for the Python × Django jobs. The uv cache key and the coverage artifacts are named after the tox
  environment, so matrix jobs that share a Python version no longer race to save the same cache
* Added `has_docs` (default `True`). With `has_docs=False`, `render-templates` skips `docs/` and
  `.readthedocs.yaml`, built-in and local templates alike, and leaves files rendered earlier in place. The rendered
  README drops the documentation badge, the documentation link and the Read the Docs release steps,
  `CONTRIBUTING.md` drops the documentation section, and `pyproject.toml` links the README and `CHANGES.md` on
  GitHub as documentation and changelog. `READTHEDOCS_PYTHON_VERSIONS` is only checked when `has_docs` is set
* Added `test_settings_module` (default `"settings"`), the Django settings module that tox, `run-tests` and the
  rendered `CONTRIBUTING.md` pass to pytest via `--ds`
* Rendered packages declare their licence as a PEP 639 SPDX expression with `license-files` instead of the licence
  classifier. `LICENSE_GPL` renders as `GPL-3.0-or-later`. The build requires `hatchling>=1.27`. package-foundry
  itself declares its licence the same way
* `render-templates` stops with a hint for an unknown `license`
* The translation section in the rendered `CONTRIBUTING.md` is a section of its own instead of a subsection of the
  documentation section
* Added a test suite, which CI runs next to pre-commit on Python 3.13, 3.14 and 3.15
* `run-tests` no longer adds the optional dependencies to the `dependencies` of the loaded metadata

* `render-templates` works on a new package that has only `.package-foundry/metadata.py`. The module's `__init__.py`
  is no longer required for rendering and is created afterwards
* `render-templates` no longer adds a second `__version__ = "1.0.0"` to an `__init__.py` whose version uses single
  quotes or isn't `MAJOR.MINOR.PATCH`, which made the package build as version 1.0.0
* `render-templates` reads and writes `__init__.py` as UTF-8, so a `claim` with non-ASCII characters no longer breaks
  the import of the package on Windows, and backslashes in the `claim` are written as they are
* `ruff_ignore_list` and `ruff_file_based_ignore_list` default to empty lists, so a `metadata.py` without them
  renders. `optional_dependencies` defaults to an empty dict, and `render-templates` stops with a hint if it has no
  `dev` extra, which the rendered CI, tox and Read the Docs setup install
* The README walks through setting up a new package step by step, including the module's `__init__.py`, tests,
  documentation, Read the Docs, executable scripts and editable installs, and describes the release steps of a
  package

**0.6.0** (2026-11-18)
  * Removed `phase.contrib.rest_framework` and the extra `drf`: `phase` ships no code for API frameworks. Projects
    using `phase.contrib.rest_framework.exception_handler` copy the exception handler from "Refused actions" into
    their own code and point `REST_FRAMEWORK["EXCEPTION_HANDLER"]` at it

**0.5.1** (2026-11-18)
  * The hint of system check `phase.E003` names the ways to convert a model that inherits its phase field from a
    concrete parent
  * Documented how to convert such a model: a one-to-one relation to the parent instead of the inheritance, with a
    state-only migration, an abstract parent, or the phase field in the children

**0.5.0** (2026-11-18)
  * Signal `phase.signals.phase_moved`: sent by `move()` after `post_save`, with `source` and `target` phase
  * Signal `phase.signals.phase_moved_many`: sent once by `move_many()` with the primary keys of the moved rows; while a
    receiver listens for the model, `move_many()` locks and reads the rows before it moves them
  * `force_move()`: sets a phase outside the transition table for data repairs, with the same conditional `UPDATE` and
    signals as `move()`; `phase_moved` carries `forced=True` and the required `reason`, a stale instance raises
    `StalePhaseError`, and a target equal to the current phase or outside the field's choices raises
    `IllegalPhaseTransitionError`
  * In autocommit `move()` and `force_move()` open a transaction around the write and the signals, so a failing
    receiver rolls the transition back
  * `PhaseManager`, `PhaseQuerySet` and `PhaseQuerySetMixin` refuse `update()`, `bulk_update()` and
    `bulk_create(update_conflicts=True)` that write the phase field with `ProtectedPhaseFieldError`; transitions pass,
    also through a protected base manager
  * System check `phase.W001` warns about every manager of a phase model that isn't built on `PhaseQuerySetMixin`.
    Existing phase models get this warning until their managers are protected or the check is silenced
  * `phase.contrib.rest_framework.exception_handler` answers `PhaseGuardError`, `IllegalPhaseTransitionError` and
    `StalePhaseError` in Django REST framework with HTTP 409 and `{"code": …, "detail": …}`; the extra `drf` installs
    `djangorestframework`

**0.4.2** (2026-11-18)
  * Switched the maintenance tooling from ambient-package-update to package-foundry; its configuration now lives in
    `.package-foundry/`
  * Updated the development dependencies to Sphinx 9 (`sphinx~=9.0`) and typer 0.29; package-foundry is only installed
    on Python 3.13 and newer
  * Updated the ruff pre-commit hook to v0.17.5 and `astral-sh/setup-uv` to v10.3.3
  * The documentation badge in the README is served by shields.io, and the Sphinx copyright names Beyonder GmbH

**0.4.1** (2026-11-17)
  * `move()` also refreshes the model's `GeneratedField`s, so the instance and `post_save` receivers see the values the
    database computed from the new phase
  * Documented that a phase field in `fields` or `fieldsets` of a `ModelAdmin` has to be in `readonly_fields` as well
  * Documented how to move many rows to different targets, and why the guard can't be switched off

**0.4.0** (2026-11-16)
  * Inside a transaction a guarded `save()` runs one extra statement, the `SELECT … FOR UPDATE`, without a savepoint
    around it
  * Inside a transaction a database error in a guarded `save()`, e.g. `IntegrityError`, marks the transaction for
    rollback, as the save of a plain model does; wrap the save in its own `transaction.atomic()` to catch it and go on
  * Documented how `phase` works with audit logs, `bulk_create()`, `get_or_create()` and `update_or_create()`, Django
    REST framework and the admin
  * Documented what the package leaves out on purpose and what may follow

**0.3.1** (2026-11-13)
  * `move_many()` checks the source phase on each written row also when the queryset filters across relations, so a
    concurrent transition is no longer overwritten; on MySQL and MariaDB it reads the primary keys first
  * Documented that `move_many()` opens no transaction of its own and refuses a sliced queryset

**0.3.0** (2026-11-13)
  * `move_many()`: moves the rows of a queryset from one phase to another with one conditional `UPDATE`, checked
    against the transition table, and returns the number of rows moved
  * `IllegalPhaseTransitionError` leaves out the ID when it refuses a transition for a set of rows

**0.2.0** (2026-11-13)
  * `IntegerPhaseField`: a phase stored as a number, e.g. the values of an `IntegerChoices`, in a
    `PositiveSmallIntegerField`
  * Messages of `IllegalPhaseTransitionError` and `StalePhaseError` name a numeric phase by its choice label
  * System check `phase.E004` refuses a phase field with `null=True`

**0.1.1** (2026-11-13)
  * Shortened the package description

**0.1.0** (2026-11-13)
  * `PhaseField`: a `CharField` carrying its transition table, protected against direct assignment and never editable
  * `move()` writes the phase, further fields and the `auto_now` fields in one conditional `UPDATE`, so the loser of a
    race is refused like any illegal transition
  * `move()` sends `pre_save` and `post_save` like `save(update_fields=…)`
  * `PhaseGuardMixin` guards every `save()` against a stale phase and lets `refresh_from_db()` past the protection
  * System checks `phase.E001` (field without mixin), `phase.E002` (more than one phase field per model) and
    `phase.E003` (phase field inherited from a concrete parent model)
  * `PhaseGuardError` as base class for refused actions with a stable `code` and a human-readable `detail`
