# Changelog

**0.6.1** (2026-12-02)
  * Declared the licence as an SPDX expression with `license-files` instead of the licence classifier; the build
    requires `hatchling>=1.27`
  * Each tox environment installs its Django version together with the package's dependencies and runs `uv pip check`
    before the tests
  * The CI lists its test jobs explicitly and gives each job its own uv cache key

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
