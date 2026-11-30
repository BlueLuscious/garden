# Protea

Status: **Active product**

Protea is Garden's standalone UI component library. Its framework-neutral foundation supports
reusable component behaviour, composition and optional host integrations.

Refer to [Protea's documentation](https://github.com/BlueLuscious/protea/blob/master/docs/en/index.md)
for package contracts, component guides, examples and host support.

The [Garden Genus Registry](../../registry/genera.md#protea) owns the *Protea* product assignment. Any
future internal species identity belongs to the [Protea Species Registry](species-registry.md).

## Responsibility

Protea's core supplies component definitions, instance lifetimes and cleanup. Its component layer
builds reusable models and behaviours on that foundation, including families and justified
behavioural or structural variants. Concrete hosts own rendering, layout, interaction and
accessibility for their chosen environment. Presentation can vary independently. Composition and
inheritance follow the
[shared architecture rules](../../project-rules.md#responsibilities-layers-and-dependencies).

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
capability through public contracts. Basic components keep icon support optional.

```text
Protea ----> optional Aster public capability
Aster -X-> Protea
```

## Other optional integrations

A future host may use [Parnassia](../parnassia/index.md) for motion through the
[ecosystem integration boundary](../../ecosystem.md#dependency-direction). Protea owns logical
component behaviour, and the integration owns presentation and motion.

## Flora relationship

A future Protea plugin could expose component-oriented commands. Protea would own the command
behaviour, and Flora would host the commands and supply the capabilities they use.

## Versioning

Protea versions independently from Lilium, Aster, Parnassia and Flora.
Framework adapters and optional integrations declare their supported dependency ranges explicitly.
