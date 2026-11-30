# Garden Architecture Book

Status: **Canonical ecosystem authority; individual decisions retain their stated status**

Garden is an ecosystem of independent software projects that share an interoperability philosophy
without requiring one another. This Architecture Book records project identity, ecosystem
relationships, and cross-project dependency direction. It is not an API reference and does not
replace the canonical documentation owned by each project.

The [shared project rules](project-rules.md) own accepted engineering and contribution policy,
including language-specific profiles, shared CLI presentation and the procedure for product exceptions.
Policy acceptance is distinct from product adoption and automated enforcement.

## Projects

| Project | Role | Ecosystem status |
| --- | --- | --- |
| [Lilium](products/lilium/index.md) | Frontend framework | Active product. |
| [Protea](products/protea/index.md) | UI component library | Active product. |
| [Aster](products/aster/index.md) | Portable icon platform | Active product. |
| [Parnassia](products/parnassia/index.md) | Host-agnostic animation library | Accepted product direction. |
| [Flora](products/flora/index.md) | Headless multi-ecosystem CLI platform | Accepted product direction. |

The [Garden ecosystem](ecosystem.md) defines the principles shared by these projects.

## Repository automation

[Repository automation](automation.md) documents Garden's Discord notification workflow, event
coverage and secret configuration. Notifications do not replace documentary verification or
product-owned CI.

## Authority boundary

Shared engineering and contribution requirements belong to the [project rules](project-rules.md).
Product repositories reference that authority and retain their compatible additions and approved
exceptions at the owning product.

### Writing Garden documentation

Apply the [shared documentation rules](project-rules.md#documentation-and-publication) to all
documentation authored in the Garden repository. Develop each subject at its owning page and
link to it from summaries and related pages. Use the [status language](#status-language) when
describing ecosystem decisions and proposals.

### Product profiles

The book records each product's purpose, responsibilities and integration boundaries. Its
profiles identify who owns an adapter or plugin and the status of the relevant ecosystem
decisions. A profile can summarise the main packages, layers or capabilities that explain
how the product is organised and used. Update the profile when the role, boundaries or
structure it describes change.

Product documentation owns feature catalogues, exact package dependencies and exports, APIs,
usage examples, implementation details and releases. Link to the documentation entry point for
general orientation. When the profile names a package with its own guide, a direct link lets the
reader explore that package's contracts and usage. Use the
[cross-project link policy](project-rules.md#cross-project-links) for these references.

## Status language

| Status | Meaning |
| --- | --- |
| Accepted | The identity or boundary is an active architectural constraint. |
| Proposed | The direction is useful but still requires implementation or consumer evidence. |
| Provisional | A likely name or package boundary that may change without compatibility impact. |
| Deferred | Work intentionally postponed until an explicit trigger exists. |

Project identity can be accepted while its package layout, interfaces or implementation remain
proposed. Parnassia and Flora use this distinction.

## Botanical naming authority

The [Garden Botanical Registry](registry/index.md) is the canonical cross-project authority for
Garden's botanical identity system. Its genus registry owns product assignments, deliberate
exceptions, reserved names, and candidates. Each product owns its species assignments through the
registry linked from its product documentation.

This Architecture Book may explain how a botanical identity affects an architectural boundary,
but it must not duplicate botanical registries. Conversely, those registries do not own package
APIs, implementation details, visual specifications, or runtime behaviour.
