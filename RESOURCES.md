# Resources

## Governing architecture (normative)

| Resource | Authority |
|---|---|
| Architecture instructions | [AGENTS.md](https://github.com/nuxt-layers/architecture/blob/master/AGENTS.md) |
| Development protocol | [CONTRIBUTING.md](https://github.com/nuxt-layers/architecture/blob/master/CONTRIBUTING.md) |
| Content Editor conceptual design | [Presentation record](https://github.com/nuxt-layers/architecture/blob/master/docs/presentation/content-editor/presentation-record.md) and [artefact descriptor](https://github.com/nuxt-layers/architecture/blob/master/docs/presentation/content-editor/artefact.json) |
| Source ownership | [Publisher conceptual record](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/publisher/capability-record.md) |
| Architectural standards | [Standards](https://github.com/nuxt-layers/architecture/blob/master/docs/standards), especially presentation, capability, composition, security, privacy, identity and access, engineering, Nuxt layer |
| Accepted decisions | [ADRs](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions): 0001, 0009, 0011, 0012, 0013, 0016, 0019, 0022 |
| Installation and isolation | [Installation architecture](https://github.com/nuxt-layers/architecture/blob/master/docs/architecture/installation-architecture.md) |
| Declaration schemas | [Capability, infrastructure and toolchain](https://github.com/nuxt-layers/architecture/blob/master/schemas) |
| Infrastructure connection contract | [Infrastructure CONTRACT.md](https://github.com/nuxt-layers/infrastructure/blob/master/CONTRACT.md) |
| Shared repository resources | [Development Tools shared resources](https://github.com/nuxt-layers-test/development-tools/tree/master/docs) |
| Toolchain catalogue | [Canonical catalogue](https://github.com/nuxt-layers-test/development-tools/blob/master/toolchain-catalogue.json) and [synchronisation contract](https://github.com/nuxt-layers-test/development-tools/blob/master/CONTRACT.md) |

## Consumed public contracts (normative where published)

- [Rich Text](https://github.com/nuxt-layers/rich-text/blob/master/CONTRACT.md), [UI](https://github.com/nuxt-layers/ui/blob/master/CONTRACT.md), [Theme Manager](https://github.com/nuxt-layers/theme-manager/blob/master/CONTRACT.md), [Error Normalisation](https://github.com/nuxt-layers/error-normalisation/blob/master/CONTRACT.md).
- [Publisher](https://github.com/nuxt-layers/publisher/blob/master/CONTRACT.md), [Media](https://github.com/nuxt-layers/media/blob/master/CONTRACT.md), [Metadata](https://github.com/nuxt-layers/metadata/blob/master/CONTRACT.md). See the reconciliation register in CONTRACT.md; none of these links implies module readiness.
- [SEO editorial public contract](https://github.com/nuxt-layers/seo/blob/master/CONTRACT.md) and [Export document, workbook and visual generation public contract](https://github.com/nuxt-layers/export/blob/master/CONTRACT.md): scoped target facets.
- Theme Manager's public capability declaration identifies SemanticPresentationTheme 1; no theme management integration is required.
- The target facets are the applicable contract versions, not proof of runtime availability.

## External standards and informative references

| Resource | Applicability |
|---|---|
| [ATAG 2.0](https://www.w3.org/TR/ATAG20/) | Normative AA authoring accessibility |
| [WCAG 2.2](https://www.w3.org/TR/WCAG22/) | Normative AA interface and supported web output |
| [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) | Owner HTTP outcome semantics |
| [RFC 4180](https://www.rfc-editor.org/rfc/rfc4180) | Owner CSV exchange quoting |
| [BCP 47](https://www.rfc-editor.org/info/bcp47) | Language tags |
| [IANA time zone database](https://www.iana.org/time-zones) | Zone identifiers |
| [Nuxt](https://nuxt.com/docs), [Vue](https://vuejs.org/), [TypeScript](https://www.typescriptlang.org/docs/) | Informative framework and language guidance; versions from the canonical catalogue |
