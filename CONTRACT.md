# Content Editor public contract

| Item | Value |
|---|---|
| Package | `@nuxt-layers/content-editor` |
| Capability | `ContentEditor`, presentation kit; owns no information |
| Contract | `1.0.0-target` (compatibility 1) |
| Package version | `0.1.0-target` |
| Status | Target contract. Not implemented, released or verified; the package cannot yet be installed |

## 1. Install

Add the package to the host dependencies and list it once in the Nuxt layer selection. Select the providers for each mode and register them through their own contracts.

```json
"@nuxt-layers/content-editor": "github:nuxt-layers/content-editor#master"
```

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  extends: ['@nuxt-layers/ui', '@nuxt-layers/theme-manager',
    '@nuxt-layers/publisher', '@nuxt-layers/content-editor']   // omit publisher for field mode only
})
```

| Import | Gives |
|---|---|
| `@nuxt-layers/content-editor` | All types, `composeEditor`, the field functions and `CONTENT_EDITOR_ERRORS` |
| `@nuxt-layers/content-editor/field` | The field functions, the catalogue and a field-only `composeEditor`. Resolves no Publisher, Media, Metadata, SEO or Export package |
| `#components` | The components in §6. No imports from internal files |

| Mode | Needs |
|---|---|
| `field` | Rich Text 1, UI 1, Semantic Presentation Theme 1 (vocabulary 2), Error Normalisation 1 |
| `document`, `spreadsheet`, `whiteboard` | The above and Publisher Service 2 (client `contractVersion: 2`) |
| Optional panels | Media 1, Metadata 1, SEO 1, Export 1 |

There is no Nitro plugin, business route, database, queue or other infrastructure to provision. All host wiring for Content Editor fits within 50 lines.

### 1.1 Field mode

```ts
import { composeEditor } from '@nuxt-layers/content-editor/field'

const composed = composeEditor({
  providers: { richText: 1, ui: 1, themeContract: 1, themeVocabulary: 2, errorNormalisation: 1 },
  options: { enabledModes: ['field'] }
})
if (composed.status !== 'confirmed') throw new Error('content-editor unavailable')
const mounted = composed.value.mount('field', context)   // context: §3
```

```vue
<script setup lang="ts">
import type { Field } from '@nuxt-layers/content-editor/field'

const field: Field = { path: 'summary', labelKey: 'news.summary.label', version: 1,
  profile: 'inline', max: 500, source: 'Opening **Friday**.' }
const value = ref(field.source)
const saveable = ref(true)
</script>

<template>
  <ContentEditorField v-model="value" :field="field"
    @validation="saveable = $event.status === 'accepted'" />
</template>
```

### 1.2 Document, spreadsheet and whiteboard modes

```ts
// plugins/editor.ts in the host's presentation layer
import { composeEditor } from '@nuxt-layers/content-editor'

export default defineNuxtPlugin(() => {
  const composed = composeEditor({
    providers: { richText: 1, ui: 1, themeContract: 1, themeVocabulary: 2, errorNormalisation: 1 },
    managed: { contractVersion: 2, client: usePublisher().editorial },
    options: { enabledModes: ['field', 'document', 'spreadsheet', 'whiteboard'] }
  })
  return { provide: { editor: composed } }
})
```

```vue
<!-- pages/editor/[type].vue -->
<script setup lang="ts">
import type { Context, ListQuery, Resource } from '@nuxt-layers/content-editor'

const composed = useNuxtApp().$editor
const context: Context = useAuthorisedEditorContext()   // the host's own function; server-derived
const mounted = composed.status === 'confirmed' ? composed.value.mount('document', context) : composed
const editor = mounted.status === 'confirmed' ? mounted.value : undefined
const query = ref<ListQuery>({ type: String(useRoute().params.type), limit: 25 })
const open = (r: Resource) => navigateTo(`/editor/${r.typeId}/${r.id}`)
onUnmounted(() => editor?.unmount())
</script>

<template>
  <ContentEditorLibrary v-if="editor" v-model:query="query" :editor="editor" @open="open" />
  <p v-else>{{ $t('content-editor.provider-unavailable') }}</p>
</template>
```

For an open resource pass the same `editor` to `ContentEditorWorkspace`. For a workbook or board join a session first, then pass it to the specialist component:

```ts
const joined = await editor.documents!.joinSession(resource, { mode: 'edit', formatVersion: 1 })
if (joined.status === 'confirmed') session.value = joined.value
```

```vue
<ContentEditorSpreadsheet v-if="editor && session" :editor="editor" :session="session.session" />
```

Workbook and whiteboard types come from Publisher: the host registers `definePublisherWorkbookType(key, label)` or `definePublisherWhiteboardType(key, label)`. It writes no schema or calculation code.

## 2. Settings

There are no environment variables or stored settings. Options are passed to `composeEditor`.

| Option | Default | Effect |
|---|---|---|
| `presentationEnabled` | `true` | `false` leaves only embedded controls |
| `enabledModes` | The compatible selected modes | `field`, `document`, `spreadsheet`, `whiteboard`. All four are required for first-release acceptance |
| `defaultPageSize` | `25` | Integer 1–100 |
| `presenceVisible` | `true` | Whether cursors are shown. Grants nothing |
| `widgets` | none | Host-approved widget contributions |
| `panels` | none | `media`, `metadata`, `seo`, `export`, `search`, `localisation` |

Invalid options are rejected at composition. A host may pass `effectiveOptions` with a revision from its configuration facility; a tenant value never widens an owner limit or access. Autosave timing and retention are Publisher's settings.

## 3. Host passes

| Item | Shape | Rule |
|---|---|---|
| Provider versions | `EditorComposition.providers` | Checked against the registered providers; the number alone proves nothing |
| Publisher client (managed modes) | `ManagedBinding` with `EditorClient` (§8.2) | `usePublisher().editorial`, or an equivalent authorised server binding when Publisher's HTTP API is disabled |
| Context, per mount | `Context` | Derived by the server. Immutable while mounted; a change needs a new mount |
| Placement | Host pages | Routes, navigation and access guard |
| SEO client (optional) | `createSeoEditorialClient` from `@nuxt-layers/seo` | Enables the SEO panel |
| Submissions client (optional) | `ManagedBinding.submissions`, a `SubmissionsClient` | The two Publisher contribution methods of `usePublisher()`; Publisher does not yet publish their typed signatures, so check them and adapt if they differ |
| Review decision view (optional) | The `decision` slot of `ContentEditorSubmissions` | The review procedure's own component; absent, no decision can be made here |

The host writes no business or merge code.

## 4. Client and server functions

There are no server functions or endpoints of Content Editor's own.

### 4.1 Types and functions

```ts
import type { PublisherEditorial as P } from '@nuxt-layers/publisher'       // §8.2
import type { RichTextProfile, RichTextVersion, RichTextCheckResult,
  RichTextReadResult } from '@nuxt-layers/rich-text'                       // §8.1
import type { Catalogue } from '@nuxt-layers/error-normalisation'          // §8.3

export type Json = null | boolean | number | string | readonly Json[] |
  { readonly [key: string]: Json }
export type Mode = 'field' | 'document' | 'spreadsheet' | 'whiteboard'
export type Interaction = 'clean' | 'dirty' | 'validating' | 'saving' |
  'conflict' | 'disconnected' | 'uncertain' | 'access-lost' | 'closed'
export interface Context {
  readonly installation: string
  readonly tenant?: string
  readonly site?: string
  readonly organisation?: string
  readonly group?: string
  readonly subject?: string
  readonly locale: string
  readonly timeZone: string
  readonly contextEpoch: string
}
export interface Resource {
  readonly owner: 'publisher'
  readonly typeId: P.TypeKey
  readonly id: P.PublisherId
  readonly scope: P.PublisherScope
  readonly locale?: P.Locale
}
export interface Problem {
  readonly source: string
  readonly code: string
  readonly reason?: string
  readonly messageKey?: string
  readonly path?: string
  readonly correlationId?: string
}
export type Reply<T> =
  | { readonly status: 'confirmed'; readonly value: T }
  | { readonly status: 'pending'; readonly requestId: string }
  | { readonly status: 'rejected' | 'failed'; readonly error: Problem }
  | { readonly status: 'uncertain'; readonly requestId: string;
      readonly error: Problem }
export interface Field {
  readonly path: string
  readonly labelKey: string
  readonly version: RichTextVersion
  readonly profile: RichTextProfile
  readonly max: number
  readonly source: string
  readonly readOnly?: boolean
  readonly disabled?: boolean
  readonly errors?: readonly Problem[]
}
export type FieldChange = { readonly source: string;
  readonly validation: RichTextCheckResult }
export declare function editField(field: Field, candidate: string): Reply<FieldChange>
export declare function validateField(field: Field, candidate: string): RichTextCheckResult
export declare function previewField(field: Field, candidate: string): RichTextReadResult
export declare function resetField(field: Field): Reply<FieldChange>

export type TypeDescriptor = P.PublisherTypeView
export type DocumentView = P.PublisherDocument
export type ListQuery = P.EditorialListQuery
export type Page<T> = P.EditorialPage<T>
export type Schedule = P.LocalTime
export type ActionIntent = P.PublisherActionRequestInput
export type Receipt = P.PublisherReceipt
export type HistoryRow = P.PublisherVersion
export type Preview = P.PublisherRendered
export interface WorkingView {
  readonly contextEpoch: string
  readonly resource: Resource
  readonly baseVersion: number
  readonly base: P.PublisherContent
  readonly candidate: P.PublisherContentInput
  readonly dirtyPaths: readonly P.EditPath[]
  readonly validation: readonly Problem[]
  readonly state: Interaction
  readonly lastConfirmedReceipt?: Receipt
  readonly lastDurableCheckpoint?: P.Checkpoint
  readonly outstandingRequest?: P.RequestId
}
export type Session = P.SessionSnapshot
export type SessionEvent = P.StreamEvent
export type Update = P.Update
export type Presence = P.Participant
export type Checkpoint = P.CheckpointInput
export type Commit = P.CommitInput
export type Rebase = P.RebaseInput
export type ExchangeFormat = P.StructuredFormat
export type ImportIntent = P.ImportInput
export type ImportReport = P.ImportReport
export type ExportIntent = P.StructuredExportInput
export type ExportResult = P.StructuredExportResult
export interface DocumentInteractions {
  listTypes(input?: { type?: P.TypeKey }, signal?: AbortSignal): Promise<Reply<readonly TypeDescriptor[]>>
  listDocuments(query: ListQuery, signal?: AbortSignal): Promise<Reply<Page<DocumentView>>>
  openDocument(resource: Resource, version?: number, signal?: AbortSignal): Promise<Reply<DocumentView>>
  history(resource: Resource, cursor?: string, signal?: AbortSignal): Promise<Reply<Page<HistoryRow>>>
  compare(resource: Resource, from: number, to: number, signal?: AbortSignal):
    Promise<Reply<readonly { path: P.EditPath; before?: Json; after?: Json }[]>>
  backlinks(resource: Resource, signal?: AbortSignal): Promise<Reply<{ impactRevision: string; count: number; backlinks: P.PublisherBacklink[] }>>
  preview(resource: Resource, version: number, signal?: AbortSignal): Promise<Reply<Preview>>
  eligibility(resource: Resource, input: { version: number; digest: P.Digest; action: 'publish'|'submit'; at?: P.Instant },
    signal?: AbortSignal): Promise<Reply<P.Eligibility>>
  create(input: { type: P.TypeKey; content: P.PublisherContentInput; requestId: P.RequestId; provenance?: P.PublisherProvenance;
    ownerGroupId?: string }, signal?: AbortSignal): Promise<Reply<Receipt>>
  act(resource: Resource, intent: ActionIntent, signal?: AbortSignal): Promise<Reply<Receipt>>
  remove(resource: Resource, input: { expectedVersion: number; requestId: P.RequestId; acknowledgedLinks: number;
    impactRevision: string; confirmed: true; purpose?: string }, signal?: AbortSignal): Promise<Reply<Receipt>>
  reconcile(resource: Resource, requestId: P.RequestId, signal?: AbortSignal): Promise<Reply<Receipt | null>>
  reconcileCreation(type: P.TypeKey, requestId: P.RequestId, signal?: AbortSignal): Promise<Reply<Receipt | null>>
  joinSession(resource: Resource, input: Omit<P.JoinInput,'documentId'|'locale'>, signal?: AbortSignal): Promise<Reply<Session>>
  subscribeSession(session: Session, after: number, receive: (event: SessionEvent) => void):
    Reply<{ unsubscribe(): void }>
  applyUpdate(resource: Resource, sessionId: P.PublisherId, update: Update, signal?: AbortSignal): Promise<Reply<Receipt>>
  updatePresence(input: P.PresenceInput, signal?: AbortSignal): Promise<Reply<Presence>>
  checkpoint(input: Checkpoint, signal?: AbortSignal): Promise<Reply<P.Checkpoint>>
  commitSession(input: Commit, signal?: AbortSignal): Promise<Reply<Receipt>>
  resolveSessionConflict(input: Rebase, signal?: AbortSignal): Promise<Reply<Session>>
  leaveSession(input: P.LeaveInput, signal?: AbortSignal): Promise<Reply<Receipt>>
  inspectImport(input: ImportIntent, signal?: AbortSignal): Promise<Reply<ImportReport>>
  importContent(input: ImportIntent & { digest: P.Digest; approvedLosses: readonly string[];
    requestId: P.RequestId }, signal?: AbortSignal): Promise<Reply<Receipt>>
  exportContent(input: ExportIntent, signal?: AbortSignal): Promise<Reply<ExportResult>>
  listSubmissions(resource: Resource, query?: { status?: SubmissionStatus; cursor?: string }, signal?: AbortSignal):
    Promise<Reply<Page<Submission>>>
  includeSubmission(resource: Resource, input: { receiptId: P.PublisherId; receiptVersion: number; expectedVersion: number;
    requestId: P.RequestId }, signal?: AbortSignal): Promise<Reply<Submission>>
}
export type SubmissionStatus = 'pending'|'accepted'|'rejected'|'cancelled'|'failed'
/** Publisher's ContributionReceipt (§8.2). */
export interface Submission {
  readonly receiptId: P.PublisherId; readonly documentId: P.PublisherId; readonly locale: P.Locale
  readonly status: SubmissionStatus; readonly receiptVersion: number; readonly digest: P.Digest; readonly caseRef?: string
  readonly includedVersion?: number; readonly createdAt: P.Instant; readonly updatedAt: P.Instant
}
/** Built by the host over Publisher's contribution routes; `EditorClient` does not carry them. */
export interface SubmissionsClient {
  listContributions(input: { documentId: P.PublisherId; status?: SubmissionStatus; cursor?: string }, signal?: AbortSignal):
    Promise<{ items: Submission[]; nextCursor?: string; observedAt: P.Instant }>
  includeContribution(input: { receiptId: P.PublisherId; receiptVersion: number; expectedVersion: number;
    requestId: P.RequestId }, signal?: AbortSignal): Promise<Submission>
}
export interface SpecialistIntent {
  readonly resource: Resource
  readonly session: Session
  readonly candidate: P.PublisherContentInput
  readonly changes: readonly P.EditOperation[]
}
export interface WidgetContribution {
  readonly id: string; readonly version: string
  readonly mode: Mode; readonly component: string
}
export interface PresentationOptions {
  readonly presentationEnabled?: boolean
  readonly enabledModes?: readonly Mode[]
  readonly defaultPageSize?: number
  readonly presenceVisible?: boolean
  readonly widgets?: readonly WidgetContribution[]
  readonly panels?: readonly ('media'|'metadata'|'seo'|'export'|'search'|'localisation')[]
}
export interface ModeStatus {
  readonly mode: Mode; readonly ready: boolean; readonly reason?: Problem
}
export interface MountedEditor {
  readonly mode: Mode
  readonly contextEpoch: string
  readonly documents?: DocumentInteractions
  selectReference(selection: ContextualSelection): Reply<ContextualSelection>
  contextualAction(result: ContextualResult): Reply<ContextualResult>
  registerWidget(contribution: WidgetContribution): Reply<WidgetContribution>
  editSpecialist(intent: SpecialistIntent): Reply<{ candidate: P.PublisherContentInput; validation: readonly Problem[] }>
  unmount(): void
}
export interface ManagedBinding {
  readonly contractVersion: 2
  readonly client: P.EditorialClient
  readonly submissions?: SubmissionsClient
}
export interface EditorComposition {
  readonly providers: { readonly richText: 1; readonly ui: 1;
    readonly themeContract: 1; readonly themeVocabulary: 2; readonly errorNormalisation: 1 }
  readonly options?: PresentationOptions
  readonly managed?: ManagedBinding
  readonly seo?: import('@nuxt-layers/seo').SeoEditorial.Client
  readonly effectiveOptions?: { readonly revision: string; readonly options: PresentationOptions }
  readonly widgets?: readonly WidgetContribution[]
}
export interface EditorRegistration {
  readonly modes: readonly ModeStatus[]
  mount(mode: Mode, authorisedContext: Context): Reply<MountedEditor>
  unmount(): void
}
export declare function composeEditor(input: EditorComposition): Reply<EditorRegistration>
export declare const CONTENT_EDITOR_ERRORS: Catalogue
```

`composeEditor`, `mount`, `unmount` and the field functions are synchronous. Field functions change no provider and promise no save. Every `DocumentInteractions` method is asynchronous and settles within 30 seconds. `AbortSignal` is local and is not sent. The `/field` entry point exposes only `modes`, `mount('field', context)` and `unmount`, and the options `presentationEnabled`, `defaultPageSize`, `enabledModes` and `presenceVisible`.

Identifiers, digests, versions, cursors and watermarks are opaque and passed unchanged. JSON values are finite inert data.

### 4.2 Optional panel inputs

```ts
import type { AttachmentRef } from '@nuxt-layers/media/contracts'
import type { TermRef, MetadataResourceRef, AssignmentValidation } from '@nuxt-layers/metadata/contracts'
import type { SeoEditorial } from '@nuxt-layers/seo'
export type ContextualSelection =
  | { provider: 'media'; refs: readonly AttachmentRef[] }
  | { provider: 'metadata'; resource?: MetadataResourceRef; terms: readonly TermRef[]; validation: AssignmentValidation }
export type ContextualResult = ContextualSelection | { provider: 'seo'; result: SeoEditorial.Result<SeoEditorial.PreviewResult | SeoEditorial.Receipt> }
```

| Panel | Component or client | Result |
|---|---|---|
| Media | `MediaPicker`, given the source-authorised group and audience (optional kinds and multiple) | `select(AttachmentRef[])` stages references |
| Metadata | `MetadataTermSelector` (`vocabularyId`, `modelValue`; optional `schemeVersion`, `multiple`, `disabled`, `resource`, `purpose`, `locale`) | `update:modelValue`, `validation` or `unavailable` |
| SEO | The bound client, with the exact source key and revision | Preview or assignment receipt |
| Export | Publisher's preview `exportOptions` and `exportContent` | Only formats shown as available, after required losses are approved |

A selection only stages a candidate; Publisher validates it again on save. An absent or unready provider disables its panel.

### 4.3 Publisher operations used

| Editor method | `EditorClient` method | HTTP, prefix `/api/publisher` |
|---|---|---|
| `listTypes` | `listDocumentTypes` | `GET /admin/types` |
| `listDocuments` | `listDocuments` | `GET /admin/documents` |
| `openDocument` | `getDocument` | `GET /admin/documents/{documentId}` |
| `history` | `listHistory` | `GET …/history` |
| `compare` | `getDocument` twice | As `openDocument`; the difference is computed locally |
| `backlinks` | `getImpact` | `GET …/backlinks` |
| `preview` | `getPreview` | `GET …/preview` |
| `eligibility` | `eligibility` | `POST …/eligibility` |
| `create` | `createDocument` | `POST /admin/documents` |
| `act` | `transitionDocument` | `POST …/actions` |
| `remove` | `deleteDocument` | `DELETE /admin/documents/{documentId}` |
| `reconcile`, `reconcileCreation` | `getReceipt`, `getCreationReceipt` | `GET …/receipts/{requestId}`, `GET /admin/receipts/{requestId}` |
| `joinSession`, `subscribeSession` | Same names | `POST …/sessions`, `GET …/sessions/{sessionId}/stream` |
| `applyUpdate`, `updatePresence` | Same names | `POST …/updates`, `POST …/presence` |
| `checkpoint`, `commitSession`, `resolveSessionConflict` | Same names | `POST …/checkpoints`, `…/commits`, `…/rebase` |
| `leaveSession` | Same name | `DELETE …/participants/self` |
| `inspectImport`, `importContent`, `exportContent` | `inspectStructuredImport`, `commitStructuredImport`, `exportStructuredDocument` | `POST /admin/structured-documents/imports/inspect`, `…/commit`, `GET /admin/documents/{documentId}/export` |
| `listSubmissions` | `SubmissionsClient.listContributions` | `GET /admin/documents/{documentId}/contributions` |
| `includeSubmission` | `SubmissionsClient.includeContribution` | `POST /admin/contributions/{receiptId}/include` |

The client sends `X-Publisher-Contract: editorial-2` on reused paths. Schedule with the `publish` action and `publishLocal`, `unpublishLocal` or instants. Restore with the `restore` action and a version.

### 4.4 Results

| `Reply` status | Meaning | Do |
|---|---|---|
| `confirmed` | The source confirmed this operation only | Use `value`. An accepted live update is not a saved version |
| `pending` | Accepted, not finished | Keep `requestId`; reconcile |
| `rejected` | Refused; nothing changed | Correct and retry if allowed |
| `failed` | Failed before dispatch, a read failed, or local work failed | Retry reads at most twice, with backoff |
| `uncertain` | Sent, outcome unknown | Call `reconcile` or `reconcileCreation`. Never resend blindly |

A `null` receipt stays unresolved; it does not prove rollback. After an `uncertain` inclusion, list the submissions again and read the status. Responses that arrive after the context changes are discarded.

### 4.5 Errors

`CONTENT_EDITOR_ERRORS` is an Error Normalisation catalogue: `schemaVersion: 1`, `source: 'content-editor'`, `revision: '1'`. Code and message key are `content-editor.<input code>`.

| Input code | Category | Retry | Meaning |
|---|---|---|---|
| `invalid-context` | `invalid` | `no` | Trusted scope missing or incompatible |
| `invalid-input` | `invalid` | `no` | Malformed field, operation or contribution |
| `unsupported-schema` | `invalid` | `no` | A required schema, widget or format cannot be shown safely |
| `limit-exceeded` | `invalid` | `no` | A bound in §7 is reached |
| `invalid-edit` | `invalid` | `no` | The candidate breaks the field declaration |
| `context-changed` | `conflict` | `no` | The context epoch changed |
| `edit-conflict` | `conflict` | `no` | Working changes cannot be reconciled |
| `provider-unavailable` | `unavailable` | `conditional` | A binding or authorised read is unavailable |
| `outcome-unknown` | `unavailable` | `unknown` | A source change may have committed |
| `processing-failed` | `internal` | `unknown` | Unexpected local failure |

Publisher's errors keep their own codes and meaning (for example `version-stale`, `still-linked`, `held`, `approval-missing`, `review-required`, `consent-missing`, `insufficient-assurance`). HTTP status: 401 unauthenticated, 403 forbidden or step-up, 404 absent or concealed, 400 invalid, 409 conflict, 429 throttled, 503 unavailable. Message parameters are only a field label key, a format token or an integer limit.

Optional diagnostics, sent to the host's own facility with no content or personal data: `content-editor.schema-unsupported`, `.provider-unavailable`, `.reconcile-required`, `.session-interrupted`, `.limit-reached` (warning), `.validation-failed` (debug, counts only) and `.processing-failed` (error).

## 5. Permissions

Content Editor declares none. Publisher checks these on every call; `may` and `allowedActions` are hints.

| Permission | Effect in the editor | Risk and gate |
|---|---|---|
| `publisher.<type>.view-draft` | List, open, history, backlinks, preview, export, live view and presence | Discloses unpublished content |
| `publisher.<type>.edit` | Create, save, submit, withdraw, reopen, restore, session updates, checkpoint, commit, rebase, import | Changes drafts |
| `publisher.<type>.publish` | Publish, schedule, unpublish, archive | Changes what the public sees; step-up as Publisher and the host require |
| `publisher.<type>.delete` | Permanent removal | Irreversible; confirmation, `expectedVersion` and step-up |
| `publisher.<type>.include` | List a document's member submissions and include an approved one | Adds member material to a draft; never publishes |

Field mode asks for no permission: it edits a value inside the host's own form, and the source checks the save. After step-up the editor reloads the source and asks the user to confirm again.

## 6. Screens

The presentation part is a set of components; Content Editor registers no page. Suggested host paths under `/editor` may be moved or left out. `presentationEnabled: false` switches the views off.

| Suggested path | Component | Shows |
|---|---|---|
| `/` and `/queues` | `ContentEditorQueues` | Recent documents; review, schedule and issue queues |
| `/:type` | `ContentEditorLibrary` | Filter, search, sort, pages, create, open |
| `/:type/new`, `/:type/:id` | `ContentEditorWorkspace` | Schema-derived form, validation, save state, lifecycle actions, panels |
| `/:type/:id/history` | `ContentEditorHistory` | Versions, comparison, historical preview, restore |
| `/:type/:id/preview` | `ContentEditorPreview` | Local, source or revision preview |
| `/:type/:id/submissions` | `ContentEditorSubmissions` | A document's member submissions, their review state and inclusion |
| Embedded | `ContentEditorField`, `ContentEditorSpreadsheet`, `ContentEditorWhiteboard`, `ContentEditorCollaboration` | Editing and live state |

Every component accepts `disabled?: boolean` and `labelKey?: string`.

| Component | Props | Events | Slots |
|---|---|---|---|
| `ContentEditorField` | `field: Field`; `modelValue: string` | `update:modelValue(string)`, `change(FieldChange)`, `validation(RichTextCheckResult)`, `reset()` | `help`, `error({ problem })` |
| `ContentEditorWorkspace` | `editor: MountedEditor`; `typeId?: string`; `resource?: Resource` | `open(Resource)`, `receipt(Receipt)`, `problem(Problem)`, `close()` | `toolbar`, `unavailable({ reason })` |
| `ContentEditorLibrary` | `editor`; `query: ListQuery` | `open(Resource)`, `create(typeId)`, `update:query(ListQuery)` | `empty`, `unavailable` |
| `ContentEditorHistory` | `editor`; `resource` | `preview(version)`, `receipt(Receipt)`, `problem(Problem)` | `empty`, `unavailable` |
| `ContentEditorPreview` | `editor`; `resource`; `version: number`; `candidate?` | `close()`, `problem(Problem)` | `unavailable` |
| `ContentEditorQueues` | `editor`; `query` | `open(Resource)`, `receipt(Receipt)` | `empty`, `unavailable` |
| `ContentEditorSubmissions` | `editor`; `resource` | `included(Submission)`, `problem(Problem)` | `decision({ submission })`, `empty`, `unavailable` |
| `ContentEditorSpreadsheet` | `editor`; `session: Session`; `readOnly?: boolean` | `change(Update)`, `receipt(Receipt)`, `problem(Problem)` | `toolbar`, `unavailable` |
| `ContentEditorWhiteboard` | As the spreadsheet | As the spreadsheet | As the spreadsheet |
| `ContentEditorCollaboration` | `editor`; `session` | `status(Interaction)`, `receipt(Receipt)`, `problem(Problem)` | `unavailable` |

Slots add presentation; they never replace validation or an action. The `decision` slot takes the review procedure's own view, which records approve or reject for `submission.caseRef`; the component records no decision.

**Messages.** en-GB keys under `content-editor.`: `field.*`, `toolbar.*`, `schema.*`, `documents.*`, `preview.*`, `history.*`, `action.*`, `review.*`, `schedule.*`, `reference.*`, `submissions.*`, `collaboration.*`, `recovery.*`, `spreadsheet.*`, `whiteboard.*`, `status.*`, `configuration.*`, `help.*` and one per error code in §4.5. The host may override them. Parameters are bounded counts, field-label references, format tokens and authorised display values.

**Help.** Topics `content-editor.field`, `.documents`, `.schema`, `.preview`, `.history`, `.review`, `.schedule`, `.references`, `.submissions`, `.collaboration`, `.recovery`, `.spreadsheet`, `.whiteboard`, `.access`, `.configuration` and `.errors`, contributed whether or not the host mounts Help.

## 7. Headless surface

Publisher works without Content Editor. A screen that replaces it, and these components themselves, must:

- take scope and subject from the server and decide no access;
- send `expectedVersion`, and reload and reconcile on a conflict;
- show backlinks and require their acknowledgement before unpublish, archive or delete;
- show pending and uncertain outcomes as such, never as success;
- draw rich text from the safe tree, never as HTML;
- never keep drafts in browser storage, and never cache, frame or send as a Referer a protected view; previews are `noindex`;
- meet WCAG 2.2 AA, and ATAG 2.0 AA for authoring, in light and dark modes.

### 7.1 Behaviour of these components

**Field.** Visual and source Markdown editing, undo and redo, clipboard, keyboard shortcuts, find and replace, character count, validation and safe preview. Formatting and paste follow the profile; unsupported formatting is reported before it is lost, with plain-text paste offered. Invalid source may stay unsaved for correction. Read-only allows selection and reading. `modelValue` is the working value and `field.source` the original that reset restores; a new `source` does not discard a dirty value. `change` and `validation` fire for each accepted candidate, never when read-only or disabled. A normal textarea may be used instead.

**Forms.** Built from the type's JSON Schema, declared widgets and defaults. Unknown or uneditable values are preserved. If a required field or constraint cannot be shown safely, creation and saving are refused. Schema-supplied code, remote references and unlisted components are never run.

**Widgets.** Each must be approved at composition and name a registered public component. `registerWidget` refuses an unknown, conflicting or incompatible id. `editSpecialist` stages a candidate only.

**Submissions.** Lists one document's submissions by status. Inclusion is offered for a pending one; Publisher refuses it unless the review approved it, and sends `version-stale` if the document moved. An accepted submission is a draft revision, not a publication. Without `managed.submissions` the view shows as unavailable, as it does on `contribution-disabled`.

**States.** `clean`, `dirty`, `validating`, `saving`, `conflict`, `disconnected`, `uncertain`, `access-lost`, `closed`. Leaving while unsaved or uncertain warns. Lost access clears protected content at once.

**Autosave.** Publisher checkpoints after 2 seconds idle and at least every 15 seconds while editing. A checkpoint is a recoverable draft, not a version. Save flushes changes, awaits a checkpoint and commits. Changes after the last acknowledged checkpoint can be lost if the browser fails. Submit, schedule and publish are disabled until the current revision is committed.

**Collaboration.** Read participants change nothing. Disjoint changes merge; overlapping changes need explicit resolution. Each user undoes only their own uncommitted changes. Reconnection rechecks authority, replays from the watermark and resends only updates not accepted.

**Spreadsheet.** Sheet tabs; cell and range editing; rows, columns and sheets; copy, paste, fill, find and replace, formatting, sizing, freeze, filter and sort, formulas and errors, revision comparison. Publisher calculates; values shown before confirmation are provisional. CSV and TSV paste is inert typed data with a preview.

**Whiteboard.** Text, shapes, connectors, strokes and media; selection, move, resize, rotate, layers, groups, alignment, zoom and pan. An object list and keyboard actions give the same access without a pointer.

**Layout.** 320–1920 CSS pixels, touch and keyboard, right-to-left and bilingual editing. State is never shown by colour, cursor or badge alone.

**Bounds** (stricter source limits apply):

| Bound | Value |
|---|---|
| Rows per page | 25, at most 100 |
| Schema paths, depth, repeated elements in a form | 200, 16, 1,000 |
| Edit snapshot; live operation or paste chunk | 2 MiB; 64 KiB |
| Participants per resource | 20 |
| Queued work per participant | 100 operations or 1 MiB |
| Updates per participant | 20 per second, burst 40 |
| Heartbeat; presence expiry; command deadline | 30 s; 90 s; 30 s |
| Workbook | 20 sheets; 100,000 populated cells; 10,000 rows and 256 columns per sheet; 10,000 cells per paste |
| Whiteboard | 5,000 objects; 10,000 connector endpoints; 100,000 stroke points |

Larger source data may be viewed in bounded windows; unsupported editing is refused, never truncated.

## 8. Provider types

Copies of the published types this contract exposes, so that a consumer needs no other document. The provider packages export them.

### 8.1 Rich Text 1

```ts
export type RichTextVersion = 1

export type RichTextProfile = 'inline' | 'block' | 'document'
export type RichTextConstruct =
  'paragraph' | 'emphasis' | 'strong' | 'link' | 'break' | 'heading' | 'list' | 'blockquote'
  | 'delete' | 'code' | 'document-link' | 'image' | 'table' | 'rule'

export interface RichTextField { profile: RichTextProfile, max: number }   // closed; max: integer 1..1_000_000
export interface RichTextFieldPath { path: string, profile: RichTextProfile, max: number }

export type RichTextProblem =
  'too-long' | 'unsafe-characters' | 'not-in-profile'
  | 'more-than-one-paragraph' | 'image-without-alt' | 'image-not-asset'
export type RichTextProblemCode = RichTextProblem
  | 'invalid-declaration' | 'invalid-input' | 'invalid-tree' | 'unsupported-schema'
  | 'ambiguous-field' | 'unsupported-version' | 'limit-exceeded' | 'processing-failed'

export interface RichTextCheck {
  problems: RichTextProblem[]          // unique, in the order of the union above; empty: may be saved
  outside: RichTextConstruct[]         // unique, in the order of RICH_TEXT_CONSTRUCTS
  documentIds: string[]                // unique, first occurrence first
  assetIds: string[]                   // unique, first occurrence first
}

export type RichTextDegradation = 'profile' | 'destination' | 'image' | 'character' | 'depth'

export type RichTextNode =
  | { kind: 'text', value: string }
  | { kind: 'paragraph' | 'emphasis' | 'strong' | 'delete' | 'blockquote' | 'list-item', children: RichTextNode[] }
  | { kind: 'heading', depth: 1 | 2 | 3 | 4 | 5 | 6, children: RichTextNode[] }
  | { kind: 'list', ordered: boolean, start: number | null, children: RichTextNode[] }
  | { kind: 'code', value: string, inline: boolean }
  | { kind: 'link', href: string, children: RichTextNode[] }
  | { kind: 'document-link', documentId: string, children: RichTextNode[] }
  | { kind: 'image', assetId: string, alt: string }
  | { kind: 'table', align: ('left' | 'right' | 'center' | null)[], rows: RichTextNode[][][] }
  | { kind: 'break' }
  | { kind: 'rule' }

export interface RichTextFailureFact {
  readonly schemaVersion: 1
  readonly source: 'rich-text'
  readonly revision: '1'
  readonly inputCode: RichTextProblemCode
  readonly code: `rich-text.${RichTextProblemCode}`
  readonly category: 'invalid' | 'internal'
  readonly messageKey: `rich-text.${RichTextProblemCode}`
  readonly retry: 'no' | 'unknown'
  readonly outcome: 'rejected' | 'failed'
  readonly parameters?: readonly RichTextFailureParameter[]
}
export type RichTextFailureParameter =
  | { name: 'max', value: number }
  | { name: 'profile', value: RichTextProfile }
  | { name: 'construct', value: RichTextConstruct }

export type RichTextResult<V> =
  | { version: 1, status: 'success', value: V }
  | { version: 1, status: 'failure', failure: RichTextFailureFact }

export type RichTextCheckResult =
  | { version: 1, status: 'accepted', value: RichTextCheck }
  | { version: 1, status: 'rejected', value: RichTextCheck, failures: RichTextFailureFact[] }  // one per problem, same order
  | { version: 1, status: 'failed', failure: RichTextFailureFact }

export type RichTextReadResult =
  | { version: 1, status: 'complete' | 'degraded', value: { tree: RichTextNode[], degradation: RichTextDegradation[] } }
  | { version: 1, status: 'failed', failure: RichTextFailureFact }

export type RichTextFieldValidationResult =
  | { version: 1, status: 'accepted', source: string }                                         // normalised
  | { version: 1, status: 'rejected', problems: RichTextProblem[], failures: RichTextFailureFact[] }
  | { version: 1, status: 'failed', failure: RichTextFailureFact }
export type RichTextFieldValidator = (value: unknown) => RichTextFieldValidationResult
```

### 8.2 Publisher Service 2 (`PublisherEditorial`)

`EditorClient` is `PublisherEditorial.EditorialClient`.

```ts
type PublisherId = string
type RequestId = string
type CorrelationId = string
type Instant = string
type Locale = string
type SiteId = string
type TypeKey = string
type Digest = string
type SitePath = string
interface PublisherScope { installationId: string; tenantId: string; ownerGroupId: string; siteId: SiteId }
interface PublisherSubject { identityId: PublisherId; readonly [key: string]: unknown }
type PublisherStatus = 'draft'|'in-review'|'scheduled'|'published'|'archived'
interface PublisherContent {
  locale: Locale; title: string; summary: string | null; fields: Record<string, unknown>
  slug: string | null; addressDate: string | null; authors: PublisherId[]
}
type PublisherContentInput = Pick<PublisherContent, 'locale'|'title'|'fields'> & Partial<PublisherContent>
interface PublisherProvenance { origin: 'authored'|'imported'|'generated'|'translated'; sourceOwner?: string;
  sourceRef?: string; sourceRevision?: string; sourceDigest?: Digest; rights?: string; licence?: string }
interface PublisherDocument extends PublisherContent {
  id: PublisherId; siteId: SiteId; scope: PublisherScope; type: TypeKey; path: SitePath | null; status: PublisherStatus
  version: number; latestVersion: number; publishedVersion: number | null; reviewVersion: number | null
  publishAt: Instant | null; unpublishAt: Instant | null; createdAt: Instant; updatedAt: Instant;
  publishedAt: Instant | null; digest: Digest; provenance?: PublisherProvenance; definitionVersion: number
  may: Partial<Record<PublisherPermissionAction, boolean>>;
  allowedActions: readonly ('save'|'submit'|'withdraw'|'publish'|'unpublish'|'archive'|'reopen'|'restore'|'remove')[]
}
type PublisherPermissionAction = 'view-draft'|'edit'|'publish'|'delete'
interface PublisherTypeView {
  type: TypeKey; label: { one: string; many: string }; address: { kind: 'none' } | { kind: 'path'; base: string; pattern: 'slug'|'date-slug' }
  listing: { listable: boolean; order: string; filterable: string[] };
  lifecycle: { approval: boolean; scheduling: boolean }; personalData: boolean;
  richTextFields: { path: string; profile: 'inline'|'block'|'document'; max: number }[];
  schema: object; may: Partial<Record<PublisherPermissionAction, boolean>>;
  definitionVersion: number; content: 'fields'|'workbook'|'whiteboard';
  widgets?: readonly { path: string; widgetId: string; version: string }[];
  defaults?: Record<string, unknown>; allowedActions: readonly ('create'|'save'|'submit'|'withdraw'|'publish'|'unpublish'|'archive'|'reopen'|'restore'|'remove')[]
}
interface PublisherVersion { documentId: PublisherId; version: number; savedAt: Instant; savedBy: PublisherId | null;
  restoredFrom: number | null; digest: Digest; locale: Locale; definitionVersion: number; redacted?: boolean }
interface PublisherBacklink { documentId: PublisherId; type: TypeKey; status: PublisherStatus; title: string | null }
interface PublisherRendered { document: PublisherDocument;
  links: { documents: Record<PublisherId, SitePath | null>; assets: Record<string, { url: string; width?: number; height?: number } | null> }
  richText: { path: string; profile: 'inline'|'block'|'document'; nodes: import('@nuxt-layers/rich-text').RichTextNode[] }[]
  head: { title: string; description: string | null; canonicalPath: SitePath | null; locale: Locale;
    publishedAt: Instant | null; modifiedAt: Instant }; preview: true
  structured?: Workbook & { results: CellResult[] } | Whiteboard;
  exportOptions?: readonly { format: StructuredFormat; available: boolean; requiredLosses: readonly string[]; reason?: string }[] }
interface LocalTime { local: string; zone: string; offset?: string }
type PublisherActionRequestInput = { expectedVersion: number; locale?: Locale; requestId: RequestId; impactRevision?: string } &
 ( { action: 'save'; content: PublisherContentInput } | { action: 'submit'|'withdraw'|'reopen' }
 | { action: 'publish'; publishAt?: Instant | null; unpublishAt?: Instant | null; publishLocal?: LocalTime; unpublishLocal?: LocalTime }
 | { action: 'unpublish'|'archive'; acknowledgedLinks: number } | { action: 'restore'; version: number } )
interface EditorialPage<T> { items: T[]; nextCursor?: string; total?: number; observedAt: Instant }
interface EditorialListQuery { type?: TypeKey; locale?: Locale; status?: PublisherStatus; search?: string;
  filters?: Record<string,string>; order?: string; limit?: number; cursor?: string; ownerGroupId?: string }
interface PublisherReceipt { requestId: RequestId; operation: string; scope: PublisherScope;
  outcome: 'committed'|'rejected'|'failed'|'cancelled'|'pending'|'uncertain';
  documentId?: PublisherId; locale?: Locale; version?: number; digest?: Digest;
  watermark?: number; checkpointId?: PublisherId; workId?: PublisherId; reason?: string;
  recordedAt: Instant; correlationId: CorrelationId }
interface ImportReport { digest: Digest; problems: { item: string; code: string }[]; collisions: string[]; losses: string[] }
type StructuredFormat = 'json'|'csv'|'tsv'|'xlsx'|'ods'|'pdf'|'svg'|'png'|'jpeg'
interface ImportMapping { delimiter?: ','|'\t'; header?: boolean; columns?: readonly { index: number;
  kind: 'text'|'number'|'boolean'|'date'|'datetime'|'formula' }[] }
interface ImportInput { type: TypeKey; format: 'json'|'csv'|'tsv'; formatVersion: 1; bytes: Uint8Array; mapping?: ImportMapping }
interface StructuredExportInput { documentId: PublisherId; version: number; locale?: Locale; format: StructuredFormat;
  sheetId?: string; options?: { formulaMode?: 'values'|'formulas'; dateMode?: 'iso-text'|'native';
    raster?: { dpi?: number; jpegQuality?: number; background?: string } };
  approvedLosses: readonly string[] }
interface StructuredExportResult { bytes: Uint8Array; mediaType: string; digest?: Digest; sourceVersion: number; losses: string[] }
interface Eligibility { outcome: 'permitted'|'held'|'refused'|'pending'|'unknown'; reasons: string[];
  evidence: { owner: string; ref: string; observedAt: Instant; validUntil: Instant }[] }

type SessionState = 'active' | 'disconnected' | 'rebase-required' | 'closed'
interface Session { id: PublisherId; documentId: PublisherId; locale: Locale; formatVersion: 1
  baseVersion: number; epoch: number; state: SessionState; watermark: number
  checkpointId?: PublisherId; lastActivityAt: Instant; scope: PublisherScope }
interface Participant { id: PublisherId; identityId: PublisherId; lastHeartbeat: Instant; mode: 'read' | 'edit'; expiresAt: Instant
  cursor?: EditPath }
type EditPath = readonly (string | { id: string })[]   // field names and stable entry ids
type EditOperation =
  | { op: 'replace'; path: EditPath; expected: unknown; value: unknown }
  | { op: 'insert'; path: EditPath; beforeId: string | null; value: { id: string } & Record<string, unknown> }
  | { op: 'remove'; path: EditPath; id: string }
  | { op: 'move'; path: EditPath; id: string; beforeId: string | null }
  | { op: 'text'; path: EditPath; offset: number; expected: string; value: string }  // code points
  | { op: 'cell'; sheetId: string; rowId: string; columnId: string; expected: Cell | null; value: Cell | null }
  | { op: 'sort-rows'; sheetId: string; rowIds: string[] }
  | { op: 'group'; groupId: string; childIds: string[] }
  | { op: 'ungroup'; groupId: string }
interface Update { requestId: RequestId; epoch: number; baseWatermark: number; operations: EditOperation[] }
interface Checkpoint { id: PublisherId; sessionId: PublisherId; epoch: number; baseVersion: number
  watermark: number; digest: Digest; createdAt: Instant; identityId: PublisherId }
type SessionSnapshot = { session: Session; participant: Participant; content: PublisherContent; recovery?: { durableWatermark: number; lostAfterWatermark: boolean }; calculations?: CellResult[] }
type StreamEvent =
  | { kind: 'snapshot'; epoch: number; watermark: number; content: PublisherContent; calculations?: CellResult[] }
  | { kind: 'accepted-update'; epoch: number; watermark: number; operations: EditOperation[]; identityId: PublisherId; requestId: RequestId; calculations?: CellResult[] }
  | { kind: 'presence'; epoch: number; participants: Participant[] }
  | { kind: 'checkpoint-confirmed'; epoch: number; checkpoint: Checkpoint }
  | { kind: 'committed'; epoch: number; version: number; digest: Digest }
  | { kind: 'rebase-required'; epoch: number; currentVersion: number }
  | { kind: 'access-lost' | 'closed'; epoch: number }

interface Workbook { formatVersion: 1; title: string /* 1–200 */; sheets: Sheet[] /* 1–20 */ }
interface Sheet { id: string; name: string /* 1–80, unique ignoring case */
  rows: Dimension[] /* 1–10,000 */; columns: Dimension[] /* 1–256 */
  cells: Cell[]; frozenRows?: number; frozenColumns?: number }
interface Dimension { id: string; size?: number }        // positive, finite
type Cell = { rowId: string; columnId: string; style?: CellStyle } & (
  | { kind: 'text'; value: string /* ≤10,000 */ } | { kind: 'number'; value: number }
  | { kind: 'boolean'; value: boolean } | { kind: 'date' | 'datetime'; value: string }
  | { kind: 'formula'; value: { version: 1; expression: Expr } })
interface CellStyle { numberFormat?: 'general' | 'integer' | 'decimal' | 'percent' | 'date' | 'datetime'
  decimalPlaces?: number /* 0–10 */; bold?: boolean; italic?: boolean
  align?: 'start' | 'centre' | 'end'; foreground?: Colour; background?: Colour }
type Colour = string                                     // /^#[0-9a-f]{6}$/
interface CellRef { sheetId: string; rowId: string; columnId: string; rowAbsolute: boolean; columnAbsolute: boolean }
type Expr =
  | { op: 'number'; value: number } | { op: 'text'; value: string } | { op: 'boolean'; value: boolean }
  | { op: 'ref'; ref: CellRef } | { op: 'range'; from: CellRef; to: CellRef }
  | { op: 'unary'; operator: '+' | '-'; operand: Expr }
  | { op: 'binary'; operator: '+' | '-' | '*' | '/' | '^' | '=' | '!=' | '<' | '<=' | '>' | '>=' | '&'; left: Expr; right: Expr }
  | { op: 'call'; name: 'SUM' | 'AVERAGE' | 'MIN' | 'MAX' | 'COUNT' | 'IF' | 'AND' | 'OR' | 'NOT' | 'ABS' | 'ROUND'; args: Expr[] }
type CellResult = { sheetId: string; rowId: string; columnId: string; calculationVersion: 1 } & (
  { kind: 'blank' } | { kind: 'number'; value: number } | { kind: 'text' | 'date' | 'datetime'; value: string }
  | { kind: 'boolean'; value: boolean } | { kind: 'error'; value: 'DIV0' | 'REF' | 'VALUE' | 'NUM' | 'CYCLE' | 'LIMIT' })

interface Whiteboard { formatVersion: 1; title: string /* 1–200 */; description: string /* ≤10,000 */
  objects: BoardObject[] /* 0–5,000, back to front */ }
interface Geometry { x: number; y: number; width: number; height: number; rotation: number }
type Endpoint = { x: number; y: number } | { objectId: string; anchorX: number; anchorY: number }
type BoardObject = { id: string; geometry: Geometry; label?: string; description?: string; style?: BoardStyle } & (
  | { kind: 'text'; text: string } | { kind: 'rectangle' | 'ellipse' }
  | { kind: 'line' | 'connector'; from: Endpoint; to: Endpoint }
  | { kind: 'stroke'; points: { x: number; y: number }[] }
  | { kind: 'media'; assetId: string; alt: string /* not blank */ }
  | { kind: 'group'; childIds: string[] })
interface BoardStyle { strokeWidth?: number /* 0–100 */; fill?: Colour; stroke?: Colour
  opacity?: number /* 0–1 */; fontSize?: number /* 8–200 */; align?: 'start' | 'centre' | 'end' }

type EditorDocumentKey = { documentId: PublisherId; locale?: Locale }
type EditorSessionKey = EditorDocumentKey & { sessionId: PublisherId }
type JoinInput = EditorDocumentKey & { mode: 'read'|'edit'; formatVersion: 1; epoch?: number; afterWatermark?: number }
type StreamInput = EditorSessionKey & { epoch: number; afterWatermark: number }
type PresenceInput = EditorSessionKey & { epoch: number; requestId: RequestId; cursor?: EditPath }
type CheckpointInput = EditorSessionKey & { epoch: number; expectedVersion: number; watermark: number; requestId: RequestId }
type CommitInput = CheckpointInput & { checkpointId: PublisherId }
type RebaseInput = CheckpointInput & { candidate: PublisherContentInput }
type LeaveInput = EditorSessionKey & { epoch: number; requestId: RequestId }
interface EditorialClient {
  readonly contractVersion: 2
  listDocumentTypes(input?: { type?: TypeKey }, signal?: AbortSignal): Promise<PublisherTypeView[]>
  listDocuments(input: EditorialListQuery, signal?: AbortSignal): Promise<EditorialPage<PublisherDocument>>
  getDocument(input: EditorDocumentKey & { version?: number }, signal?: AbortSignal): Promise<PublisherDocument>
  listHistory(input: EditorDocumentKey & { cursor?: string; limit?: number }, signal?: AbortSignal): Promise<EditorialPage<PublisherVersion>>
  getImpact(input: EditorDocumentKey, signal?: AbortSignal): Promise<{ impactRevision: string; count: number; backlinks: PublisherBacklink[] }>
  getPreview(input: EditorDocumentKey & { version: number }, signal?: AbortSignal): Promise<PublisherRendered>
  eligibility(input: EditorDocumentKey & { version: number; digest: Digest; action: 'publish'|'submit'; at?: Instant }, signal?: AbortSignal): Promise<Eligibility>
  createDocument(input: { type: TypeKey; content: PublisherContentInput; requestId: RequestId; provenance?: PublisherProvenance; ownerGroupId?: string }, signal?: AbortSignal): Promise<PublisherReceipt>
  transitionDocument(input: EditorDocumentKey & { request: PublisherActionRequestInput }, signal?: AbortSignal): Promise<PublisherReceipt>
  deleteDocument(input: EditorDocumentKey & { expectedVersion: number; requestId: RequestId; acknowledgedLinks: number; impactRevision: string; purpose?: string }, signal?: AbortSignal): Promise<PublisherReceipt>
  getCreationReceipt(input: { type: TypeKey; requestId: RequestId }, signal?: AbortSignal): Promise<PublisherReceipt | null>
  getReceipt(input: EditorDocumentKey & { requestId: RequestId }, signal?: AbortSignal): Promise<PublisherReceipt | null>
  joinSession(input: JoinInput, signal?: AbortSignal): Promise<SessionSnapshot>
  subscribeSession(input: StreamInput, signal?: AbortSignal): AsyncIterable<StreamEvent>
  applyUpdate(input: EditorSessionKey & Update, signal?: AbortSignal): Promise<PublisherReceipt>
  updatePresence(input: PresenceInput, signal?: AbortSignal): Promise<Participant>
  checkpoint(input: CheckpointInput, signal?: AbortSignal): Promise<Checkpoint>
  commitSession(input: CommitInput, signal?: AbortSignal): Promise<PublisherReceipt>
  resolveSessionConflict(input: RebaseInput, signal?: AbortSignal): Promise<SessionSnapshot>
  leaveSession(input: LeaveInput, signal?: AbortSignal): Promise<PublisherReceipt>
  inspectStructuredImport(input: ImportInput, signal?: AbortSignal): Promise<ImportReport>
  commitStructuredImport(input: ImportInput & { digest: Digest; approvedLosses: readonly string[]; requestId: RequestId }, signal?: AbortSignal): Promise<PublisherReceipt>
  exportStructuredDocument(input: StructuredExportInput, signal?: AbortSignal): Promise<StructuredExportResult>
}
type EditorialActing = { siteId: SiteId; subject: PublisherSubject; correlationId: CorrelationId }
```

### 8.3 Error Normalisation 1

```ts
export type Category =
  'invalid' | 'unauthenticated' | 'forbidden' | 'not_found' | 'conflict'
  | 'throttled' | 'unavailable' | 'internal' | 'unclassified'
export type Severity = 'info' | 'warning' | 'error' | 'critical'
export type Retry = 'yes' | 'no' | 'conditional' | 'unknown'
export type Outcome =
  'rejected' | 'failed' | 'cancelled' | 'timed_out' | 'uncertain'
  | 'unknown' | 'not_committed' | 'committed'
export type Resolution = 'recognised' | 'unknown' | 'invalid' | 'incompatible'

export interface Definition {
  readonly inputCode: string                 // token; unique in its catalogue
  readonly code: string                      // token; stable meaning
  readonly category: Category
  readonly messageKey: string                // token
  readonly retry: Retry                      // the source's advice
  readonly severity?: Severity
  readonly field?: string                    // token
  readonly correctionMessageKey?: string     // token
}

export interface Catalogue {
  readonly schemaVersion: 1
  readonly source: string                    // token; public artefact identifier
  readonly revision: string                  // token
  readonly definitions: readonly Definition[]   // 0 to 256, dense
}
```

## 9. Test substitutes

In test code only, pass an object with the `EditorClient` shape. A method a test does not need may reject.

```ts
import type { PublisherEditorial as P } from '@nuxt-layers/publisher'

const unused = () => Promise.reject(new Error('not used in this test'))
export const client = new Proxy({
  contractVersion: 2,
  listDocumentTypes: async () => [],
  listDocuments: async () => ({ items: [], observedAt: '2030-01-01T00:00:00.000Z' })
}, { get: (target, key) => key in target ? target[key as keyof typeof target] : unused }) as unknown as P.EditorialClient
```

A conforming substitute also reproduces, for whatever it implements: permission and step-up refusal; concealed absence and scope isolation; the lifecycle and `expectedVersion`; receipts including `pending` and `uncertain`; request deduplication; merge, conflict, duplicate and reordered updates; checkpoint distinct from commit; expiry and revocation; unavailable providers; loss acknowledgement; and read-only behaviour. It adds no operation and is never composed in production.

## 10. You will hit this

- IDs are lowercase UUIDv7; request IDs are 1–128 printable ASCII characters.
- A submission receipt does not yet carry the submitted asset, caption, alternative text or submitter, and there is no list across documents. Until Publisher publishes these, the view cannot show them.
- A disabled Publisher API answers 404. Do not look for another route.
- A live accepted update, a checkpoint and a committed version are three different things.
- While a session holds uncommitted edits, Publisher refuses `submit` and `publish` (`session-stale`).
- A local time that does not exist, or is ambiguous without an offset, is `invalid-time`.
- A version that passes `providers` but has an absent or incompatible provider still disables that mode.
- Native JSON is lossless for workbooks and boards. CSV and TSV carry one sheet and report their losses. XLSX, ODS and graphics are export only.
