# Content Editor

`@nuxt-layers/content-editor` is the reusable authoring presentation for content owned by Publisher and other source artefacts. It supplies standalone formatted fields, schema-directed document editing, revision and lifecycle views, real-time collaborative editing, spreadsheet and whiteboard controls, and recovery from source-owned checkpoints. It owns no content, session custody, calculation, publication, identity or storage.

**Status: target contract preparation.** No package implementation or release exists. The current [conceptual design](https://github.com/nuxt-layers/architecture/blob/master/docs/presentation/content-editor/presentation-record.md) supersedes the historical [design note](docs/design.md). The mandatory collaborative provider interfaces and optional contextual facets have been reconciled and are listed in [CONTRACT.md](CONTRACT.md). Target documentation is ready for independent implementation; actual provider implementations and acceptance remain future work.

## Integration

When accepted and implemented, compose the Nuxt presentation once through the public root entry point (or the independent `/field` entry point) and registered components. All modes use Rich Text, UI, Theme Manager and Error Normalisation; managed document, spreadsheet and whiteboard modes additionally require Publisher. Optional Media, Metadata, SEO and Export facilities remain independently selected. Use the authoritative contract rather than examining implementation or building custom owner logic. There is no independent editor database, API or durable storage. Installation instructions are target-only until the package is available.

- [Public contract](CONTRACT.md)
- [Capability declaration](capability.json)
- [Infrastructure requirements](infrastructure-requirements.json)
- [Toolchain](toolchain.json)
- [Contributing](CONTRIBUTING.md)
- [Resources](RESOURCES.md)
- [Changelog](CHANGELOG.md)
