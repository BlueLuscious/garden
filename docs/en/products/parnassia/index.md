# Parnassia

Status: **Accepted product identity and direction. Contracts and implementation proposed.**

Parnassia is Garden's planned host-agnostic library for defining, composing and sampling motion
over time. A single transition and a composition share the same sampling model. The consumer
supplies the time and applies the result to its chosen target.

The [Garden Genus Registry](../../registry/genera.md#parnassia) owns the *Parnassia* assignment
and its botanical rationale. The [Parnassia Species Registry](species-registry.md) records any
future species assignments.

## Initial scope

The initial design covers numeric transitions, sequences and parallel compositions.
A sequence places its parts in order. A parallel composition coordinates named output tracks
with independent start times. A composition can itself be a part of another composition.

| Provisional package | Proposed responsibility |
| --- | --- |
| `@luscious-garden/parnassia-core` | Validate portable definitions and prepare animations that return values at explicit times. |
| `@luscious-garden/parnassia-animations` | Distribute complete, immutable animation objects built on the core, from simple transitions to reusable compositions. |
| `@luscious-garden/parnassia-cli` | List, inspect and sample catalogue animations through the public product APIs. |

The catalogue builds on the core. The CLI consumes the public product capabilities it needs and
owns terminal effects. Its applicable result modes follow the
[Garden CLI presentation rules](../../project-rules.md#cli-presentation). Package boundaries,
precise model contracts, command syntax and distribution remain product design decisions.

## Definitions and catalogue identity

An animation definition is portable declarative data describing the transitions, curves, timing
and composition. The core would validate the data at its boundary and prepare an immutable
object for repeated sampling, following Garden's
[validation and ownership rules](../../project-rules.md#data-validation-and-effects).

A catalogue entry pairs a logical name with the animation prepared from its authored definition.
Lookup is scoped to the owning catalogue. Inline transitions and composition parts can remain
anonymous. A namespace can be considered when consumers need to combine several catalogues.

Validation should identify the location of invalid data within the definition so a CLI or editor
can point to the affected field. The consumer can add the catalogue or source context. Parnassia
owns the model's validation semantics and its eventual diagnostic contracts.

An initial demonstration should sample the same catalogue animation from code and the CLI and
produce the same values for a given time. Sampling other times in between should leave that result
unchanged. This is a proposed criterion for implementation.

## Integration boundaries

The design supports independent use. The host owns playback, rendering and application effects.
An optional [Protea motion integration](../../ecosystem.md#dependency-direction) could apply
Parnassia's results to component presentation.

A [future authoring platform](../../ecosystem.md#future-authoring-platform) could edit and preview
Parnassia definitions. Its stored resource identifiers and access decisions belong to that platform.
A catalogue name identifies a definition within a catalogue and carries no access authority.

Parnassia will follow Garden's [independent versioning model](../../ecosystem.md#repository-and-versioning-model).
