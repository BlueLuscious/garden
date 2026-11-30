# Aster

Status: **Active product**

Aster is Garden's portable icon platform.

[Aster's documentation](https://github.com/BlueLuscious/aster/blob/master/docs/en/index.md)
covers its packages, collections and workflows.

## Responsibility

Aster separates immutable icon and collection definitions from the tools that author, render and
inspect them. Applications can work with portable definitions, curated artwork and standalone SVG
independently of Aster's CLI and Garden frameworks.

## Package responsibilities

| Package | Responsibility |
| --- | --- |
| [`@luscious-garden/aster-core`](https://github.com/BlueLuscious/aster/blob/master/docs/en/packages/core/index.md) | Constructs and validates portable icon and collection definitions. |
| [`@luscious-garden/aster-icons`](https://github.com/BlueLuscious/aster/blob/master/docs/en/packages/icons/index.md) | Distributes curated artwork and provides catalogue discovery. |
| [`@luscious-garden/aster-svg`](https://github.com/BlueLuscious/aster/blob/master/docs/en/packages/svg/index.md) | Renders portable definitions as standalone SVG. |
| [`@luscious-garden/aster-cli`](https://github.com/BlueLuscious/aster/blob/master/docs/en/packages/cli/index.md) | Composes catalogue commands and provides the standalone `aster` executable. |
| [`@luscious-garden/aster-import`](https://github.com/BlueLuscious/aster/blob/master/docs/en/packages/import/index.md) | Private workspace package for adopting acquired artwork into portable definitions. |

The [package guide](https://github.com/BlueLuscious/aster/blob/master/docs/en/packages/index.md)
owns the package set, dependency graph and links to API and workflow guides. The
[publication records](https://github.com/BlueLuscious/aster/blob/master/docs/en/project/publications/index.md)
identify verified releases.

## Lilium and Protea relationships

A future Lilium adapter belongs to Aster and depends on public contracts from both products:

```text
Future Aster Lilium adapter ----> Aster public contracts
                           `---> Lilium public contracts
Protea ------------------------> optional Aster public capability
Aster -X-> Protea
```

The adapter does not make portable Aster definitions depend on Lilium. Protea decides whether and
how to accept icons; Aster remains usable independently and owns no Protea-specific semantics.

## Flora relationship

Aster owns its catalogue commands and standalone CLI. The
[proposed Flora integration](../flora/index.md#aster-integration) would let a Flora host reuse
Aster's command capabilities through public contracts.

## Versioning

Aster versions independently from Lilium, Protea and Flora. Future adapters declare compatibility
with the public contracts they consume. Artwork additions, package changes and framework releases
do not require synchronised Garden versions.

## Botanical collection identity

Amellus is Aster's foundational icon collection. The
[Amellus guide](https://github.com/BlueLuscious/aster/blob/master/docs/en/collections/amellus/index.md)
covers its visual language, provenance and membership.

The [Garden Genus Registry](../../registry/genera.md#aster) owns the product assignment; the
[Aster Species Registry](species-registry.md) owns its botanical collection assignments. Botanical
assignment does not define collection visuals, membership or package behaviour.
