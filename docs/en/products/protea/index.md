# Protea

Status: **Active project with private headless packages implemented in development source**

Protea is Garden's standalone UI component library. It provides reusable component models and
behaviour through a framework-neutral foundation. Its broader direction includes accessible
interaction, composition and optional presentation through concrete hosts.

The headless packages support the broader component library. Applications and optional hosts
compose that behaviour without making a particular renderer, framework, icon library or motion
engine a dependency of the model.

The [Garden Genus Registry](../../registry/genera.md#protea) owns the *Protea* product assignment. Any
future internal species identity belongs to the [Protea Species Registry](species-registry.md).

## Responsibility

Protea owns its component contracts and reusable behaviour. Models expose logical state under
their selected state authority. Concrete hosts own rendering, layout, interaction and
accessibility for their chosen environment. Shared foundations support different families and
justified behavioural or structural variants. Presentation can vary independently. Composition
and inheritance follow the
[shared architecture rules](../../project-rules.md#responsibilities-layers-and-dependencies).

[Sidebar's current model](https://github.com/BlueLuscious/protea/blob/master/docs/en/packages/components/families/sidebar/index.md#supported-cases-and-independent-axes)
represents changeable logical presence. A host can position the region as fixed or floating and
apply its own visibility and interaction policy. Both positions are compatible with a region that
opens and closes. A permanently present region remains a separate design case.

## Implemented in development source

Protea's [package guide](https://github.com/BlueLuscious/protea/blob/master/docs/en/packages/index.md)
owns its current package and distribution details. Both workspace packages are implemented,
private and unpublished.

| Package | Implemented responsibility |
| --- | --- |
| `@luscious-garden/protea-core` | Definition-based component construction, independent lifetimes and cleanup. |
| `@luscious-garden/protea-components` | Headless Accordion, Button, Modal, Select, Sidebar, Switch and Tabs models. Reusable capabilities cover activation, individual and exclusive opening, checked state and determinate progress. |

Protea's [local web example](https://github.com/BlueLuscious/protea/blob/master/examples/web/README.md)
connects the models to native HTML. Its bindings and interaction evidence are scoped to the
example. The conditions for distributing host bindings and claiming support for specific
environments belong to the
[Protea integration guide](https://github.com/BlueLuscious/protea/blob/master/docs/en/project/integration-boundaries.md).

## Non-goals

Protea is not:

- the Lilium component runtime;
- an icon library;
- an animation engine;
- a single mandatory visual design system;
- a reason for Lilium to require Garden UI;
- dependent on every other Garden project.

## Lilium integration

Protea remains a standalone product. A future Lilium adapter could present Protea components
through public Lilium contracts:

```text
Future Protea Lilium adapter ----> Protea public contracts
                            `---> Lilium public contracts
```

Lilium must not import Protea, and Protea core must not depend on Lilium implementation details.
The same boundary applies to future Svelte, React, or other framework adapters: they present Protea
through the consumer's native model without redefining Protea's component contracts.

## Aster integration

Future Protea icon support could accept portable Aster definitions or another compatible icon
capability. The Icon component and provider integration remain proposed. Basic components keep
icon support optional.

```text
Protea ----> optional Aster public capability
Aster -X-> Protea
```

## Other optional integrations

A separate package for native host bindings remains a proposal, alongside optional design tokens,
styles and default templates. A future host may use [Parnassia](../parnassia/index.md) for motion
through the [ecosystem integration boundary](../../ecosystem.md#dependency-direction). Protea
owns logical component behaviour while an integration owns its presentation and motion.

## Flora relationship

Protea may provide a Flora plugin for component-oriented commands such as catalogue inspection,
project integration, component generation, themes, or tokens. The plugin owns Protea semantics;
Flora owns generic command hosting and effects.

The plugin, command surface and integration effects remain proposals.

## Versioning

Protea versions independently from Lilium, Aster, Parnassia and Flora.
Framework adapters and optional integrations declare their supported dependency ranges explicitly.
