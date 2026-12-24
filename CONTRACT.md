# Content Editor public contract

**Package:** `@nuxt-layers/content-editor` · **Capability:** ContentEditor · **Contract:** 1 · **Target package version:** 0.1.0-target · **Classification:** presentation kit; no information ownership.

**Status: target contract, not implemented, released or verified.** This is the intended public surface for implementation and isolated contract substitutes, not an assertion of current exports. The authoritative source is the [Content Editor conceptual design](https://github.com/nuxt-layers/architecture/blob/master/docs/presentation/content-editor/presentation-record.md) and its artefact descriptor. The historical repository design note records an earlier design, including explicit-only save and obsolete organisation references; those are superseded by the current architecture. The target contract does not change any provider's published interface.

## 0. Installation, registration and public entry points

Once implemented and accepted, install the package at an exact accepted Git revision, add `@nuxt-layers/content-editor` to the host Nuxt layer selection once, with compatible selected provider layers registered through their own contracts. This repository currently has no package manifest or usable runtime; do not attempt to install it as a working editor. The intended root entry point `@nuxt-layers/content-editor` exports the types and `composeEditor`, `validateField`, `previewField`, `editField`, `resetField`, and the immutable catalogue `CONTENT_EDITOR_ERRORS`. The additive `@nuxt-layers/content-editor/field` entry point offers the same field functions, catalogue and field-only overload of `composeEditor` without any Publisher, Media, Metadata, SEO or Export type imports or package resolution. Nuxt field-only selection registers ContentEditorField independently; optional provider declarations are not resolved until selected. No second composition operation or package. Nuxt registers the named components in §7 through `#components`; no imports from internal files. No mandatory direct layer inheritance; composition selects providers independently. Native help and i18n resources are discovered by the platform resource mechanism. No independent Nitro plugin, business route, endpoint, persistent storage, queue or infrastructure port.

Composition is one synchronous declaration, installed once in the host's Nuxt presentation composition boundary; it receives owner-bound clients, compatible resource contributions and trusted effective context from the host. It returns ready/unavailable per selected mode, and provides scoped mount/unmount; no authority is granted by registration. Host supplies only application placement, selected modes, authorised context and already composed provider facilities, not reusable mapping or validation logic. The Editor/provider ships the reusable mappings. Count all capability-specific host wiring against the ADR-0012 50-line ceiling. On release, pin accepted revision and freeze lockfile; no private source imports. No direct calls to IAM, Configuration, Help, Search, Localisation or Logging.

The following behavioural specification and public signatures apply together. All selected dependency facets are published target specifications (§8). The Editor projection consumes those exact owner types and never establishes a second canonical wire format. Production activation remains conditional on accepted compatible implementations and actual authority. No substitute may be accepted as production provider.
## 1. Purpose and ownership

**CED-01.** Supply the complete generic editorial presentation for Publisher-registered types, including articles, news, pages, announcements, albums, help publications, policy documents and application-generated documents. Authors compose and recover drafts; reviewers inspect exact revisions and applicable approvals; publishers manage release, withdrawal, schedules and retirement; administrators see authorised queues and resolve issues. Hosts select and place the workspace, including type-filtered links, without reproducing its editorial behaviour. Publisher remains independently usable without it.

**CED-02.** Ordinary strings use standard labelled inputs or textareas; the reusable formatted-field editor is only for fields declared by their owner under ADR-0011. **CED-04.** Forms, constraints, available actions and specialised controls follow the source's published schema and authority, not a hard-coded article model. Generic controls must not replace domain-specific validation.

**CED-03.** Substantive editing supports authorised server-side autosave and recovery, not automatic persistent browser drafts. **CED-05.** Real-time multi-user collaboration is mandatory in the first release across the selected document, spreadsheet and whiteboard editing modes. The suite includes a spreadsheet grid and diagram/whiteboard canvas as reusable specialist presentations. Publisher owns workbooks and whiteboards as explicitly registered structured document types, their canonical content, validated calculation results, collaborative checkpoints and revision lifecycle. Publisher supplies the collaboration protocol for its registered document types; Content Editor owns the reusable interaction, not session authority or persistence.

Content Editor owns interaction, presentation validation, editable working views, collaboration presentation, conflict assistance and recovery UX. It owns no authoritative content, workbook, formula calculation, board, layout schema, attachment, version, approval, moderation decision, publication, address, person, permission, tenant, search index, durable session journal, business event or evidence store. Publisher owns committed documents, versions, addresses, collaboration sessions/checkpoints and lifecycle, including built-in opt-in workbook and whiteboard definitions, validation and calculation semantics; Page Builder owns its visual composition model; Media owns files and eligibility; Metadata owns classifications/semantic relationships; Workflow owns procedures; IAM owns identity and access. Other source owners govern their own fields. The host owns application navigation, branding, selected providers and application-specific document definitions. UI owns generic primitives and safe-tree rendering, Theme Manager the semantic theme and Rich Text the permitted Markdown format. Neither the editor nor a collaboration intermediary becomes a parallel document master. Public article views, chronological lists and archives belong to the application, not a separate Blog or Document capability.

Apply [ADR-0011](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0011-content-rich-text-help-and-internationalisation.md), [ADR-0009](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0009-headless-capability-layers.md), [ADR-0012](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0012-trivial-composition.md), [ADR-0016](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0016-controlled-layer-specialisation-and-composition.md), [ADR-0019](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0019-framework-independent-software-architecture.md), [ADR-0022](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0022-cohesive-domain-architecture-and-shared-information.md), and the [Presentation](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/presentation-standard.md), [Security](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/security-standard.md), [Privacy](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/privacy-standard.md), [Identity and Access](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/identity-and-access-standard.md) and [Composition](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/composition-standard.md) standards.

## 2. Functional design and lifecycle

### Field and document editing

The standalone formatted-field component accepts an owner-supplied source, profile, maximum length, accessible label and state. Offer visual and source Markdown editing, undo/redo, selection, clipboard, keyboard shortcuts, find and replace within the supplied field, character count, validation and safe preview. Formatting toolbar, keyboard commands, insertion and paste respect the exact Rich Text profile and bounds; unsupported formatting is identified before loss, with an explicit plain-text paste option. Retain literal text rather than executing markup; never persist editor-library JSON as the master or silently rewrite an existing incompatible value. Source-mode edits that are invalid may remain unsaved for correction. Inline, block and document modes use only constructs allowed by the selected Rich Text version. Preserve accessible headings, table headers, link text and image alternative text; resolve document and asset references through authorised owners. A parsing fallback is not a successful validation. Return edited source and validation facts, not a persistence guarantee. Read-only mode supports selection and safe reading, not mutation. A field consumer can use a normal textarea instead.

On entry, obtain authorised registered types, action hints and field declarations. Display only supported types; no types, inaccessible source and unavailable service are distinct where safe. Build forms for bounded strings, numbers, booleans, enums, dates, nullable/optional, nested objects and repeated values using schema-requiredness, types, ranges, cardinalities and paths; use owner-declared format/widget identifiers from an allowlisted registry for rich fields, asset references, structured grids and other complex structures. Do not execute schema-supplied code, remote references or arbitrary components. Preserve unknown or uneditable values on round-trip; if a required editable field or schema constraint cannot be represented safely, refuse creation/save rather than discard or weaken it. Owner-validated defaults alone initialise new values. Revalidate on changes, at explicit save and after schema changes. Server rejection takes precedence over client hints.

List authorised documents by selected type, lifecycle state, locale and supported owner filters; search and sort only over authorised results, using published source pagination and stable continuation. Never treat an incomplete page as the complete collection. Recent documents and status queues show authorised source-derived counts only when the owner supplies complete counts; otherwise show the page and identify its coverage. Creation sends a type and full validated content, opens the owner-confirmed ID and version, and never creates a local durable draft. Generated content enters through Publisher's authorised create/import contract with its available provenance and receives the same checks as human-authored content.

Open a current document or authorised historical revision. History shows revision, author resolved via authorised Profile presentation, time, status and provenance; compare source values with a keyboard-accessible field-by-field diff, highlighting additions/removals without rendering raw markup. Restore explicitly names the historical version and current expected version; it requests a new owner-controlled revision, not deletion of intervening history. Historical previews are labelled as such. Source-owner preview is authoritative for that revision, using the safe tree, resolved references and applicable restrictions, with no indexing or assumption of publication. Unsaved local preview is labelled approximate and non-public; it cannot certify eligibility.

The workspace presents current draft/review/approved/scheduled/published/withdrawn/archived states using owner values, not a parallel state machine. PublisherStatus is the five-state owner vocabulary (draft, in-review, scheduled, published, archived); present approved/withdrawn as qualified owner evidence/transition outcome, not new persisted statuses. Source action metadata and independent current access govern create, save, submit, withdraw review, publish now or schedule publication/withdrawal, unpublish, archive, reopen, restore and permanent removal. Show only applicable actions, or an accessible explanation of an unavailable action where disclosure is authorised. Review and publish show exact saved revision, relevant approval/consent/hold and asset eligibility; any changed digest must be re-evaluated by the source. Scheduled times show explicit zone and offset; ambiguous or nonexistent local times must be resolved before submission. On unpublish/archive show current backlinks and require explicit acknowledgement of the count; on delete show scope and irreversible consequences, require confirmation and current expected version. Bulk selection is limited to the visible authorised result set; no generic bulk lifecycle command or guessed atomicity. Where selected, perform individual supported commands with explicit per-item receipts and stop on context loss; no bulk permanent deletion. An unavailable policy, security or procedural decision cannot be treated as approval.

### Working state, autosave and collaboration

A workspace holds one current source revision and a volatile editable snapshot. States are clean, dirty, validating, saving, conflict, disconnected, uncertain, access-lost and closed. Dirty edits transition to validating on checkpoint/save, then saving only if acceptable. A confirmed checkpoint establishes the durable recovery watermark; only a confirmed commit establishes a new committed baseline. Changes made during the request remain dirty against the acknowledged watermark. Rejection preserves authorised unsaved values with corrections; conflict preserves the base, edits and authorised new revision for comparison. A timeout after submission is uncertain: reconcile via authoritative receipt/read before repeating. Never infer success from a transport receipt, a disappearing item or another participant's status. Warn on navigation, reload, close or context switch while unsaved/uncertain. Explicit discard removes volatile edits, not committed source revisions. Clear all protected material immediately on access/context loss; do not offer unauthorised recovery downloads.

For collaboration, the authoritative content owner must expose a versioned, authenticated editing-session and checkpoint contract (required properties in §3). Join only an authorised resource and exact scope; read-only participants cannot emit edits. Presence shows minimal authorised display identity, editing/read-only state and optional selection/cursor; no cross-resource presence lookup. Participants see accepted live edits and convergence status, distinguish remote edits from their own, and can undo their own uncommitted changes without reversing unrelated participants' changes. Each accepted update has a unique operation ID and causal position; deduplicate and reject invalid base/format, forbidden field mutation, oversized changes and unauthorised/revoked sessions. Concurrent edits converge to one working snapshot; disjoint changes merge, overlapping scalar or semantically incompatible changes require explicit resolution, never last-writer-wins silent loss. An owner-validated stable snapshot is the only basis for an authoritative commit; collaboration acceptance is not a saved version.

Publisher automatically checkpoints accepted valid working changes after 2 seconds of inactivity, with a maximum 15-second interval during active valid editing and no more than one checkpoint in flight per session. The editor shows owner-confirmed progress and can request an immediate checkpoint; the server does not depend on an open browser timer. The owner serialises accepted checkpoints, atomically records the recoverable snapshot and corresponding base/causal watermark, and returns its durable receipt. Manual save flushes pending changes, requests and awaits the latest checkpoint, then uses commitSession against its expected version and watermark. The ordinary save action remains available for non-session source clients, not as a shortcut around an active collaborative session. An unchanged snapshot does not create duplicate revisions. Recovery reloads the last authorised checkpoint and acknowledged position; reconcile with current owner revision before accepting new mutations. Checkpoints are recoverable working drafts distinct from immutable committed revisions. They neither advance the committed version nor change publication or approval. Explicit save commits the latest complete checkpoint under its expected version and watermark; a changed digest invalidates approval for the new revision. Review, scheduling and publication require an explicitly committed current revision. The already published revision remains unchanged until an authorised publication transition. Unsaved changes after the last durable acknowledgement may be lost on browser/process failure; show the last durable save separately from locally pending work.

On disconnection, retain volatile pending edits only while the same context is valid; stop sending mutations and show connection state. Reconnect with a new authority check, session epoch and last acknowledged watermark; fetch missing authorised changes or snapshot, deduplicate pending IDs, reconcile base and retry only those known unaccepted. Expired or revoked access closes the session, clears content, presence and queued operations, and prevents further reads or writes. Server rechecks access on every mutation, checkpoint, replay and protected snapshot; promptly terminates revoked subscriptions. No offline durable draft store or unauthorised cross-device exchange. Session close releases subscriptions and temporary server resources; owner retention/erasure governs checkpoints. Publication/review actions require a current confirmed stable revision; disable while dirty, conflicting, uncertain or awaiting checkpoint confirmation. Concurrent independent publisher writes use expected version and rebase through the same conflict journey; no automatic overwrite.

### Specialist suite

Spreadsheet presentation exposes an accessible grid with sheet tabs, cell/range selection, edit, insert/delete/reorder rows, columns and sheets, copy/paste, fill, find/replace, formatting, column/row sizing, freeze, filter/sort, formula entry and displayed values/errors, undo/redo and revision comparison. It must preserve cell types (blank, text, number, boolean, date/time, error, formula), address and sheet identity, references, formatting and accessible labels from the canonical owner format. Separate displayed calculated values from entered formulas; do not evaluate untrusted formulas as executable code, fetch external workbook links, run macros or infer a value when the calculation owner is unavailable. Reordering/sorting must preserve or explicitly resolve reference semantics. Use source-authorised calculation/validation and collaboration operations; no browser-authoritative workbook or formulas. Paste CSV/TSV as inert typed cells with preview and explicit formula interpretation only under the approved owner formula grammar. Surface invalid references, cycles, unsupported formulas and stale calculated results rather than returning fabricated values.

Whiteboard/diagram presentation supports drawing and editing text, shapes, connectors, freehand strokes and permitted media references, selection/multi-selection, move/resize/rotate, layering, grouping, alignment, zoom/pan, undo/redo, accessible object list and keyboard alternatives. Preserve stable object IDs, geometry, order, group membership, connector endpoints, descriptive text and owner-defined styles. Reject dangling references, invalid geometry, executable objects and unapproved resource references; source-owned validation handles group and connector integrity. Concurrent independent object edits merge; conflicting geometry/deletion and connector changes require explicit owner reconciliation. A semantic object list and descriptions provide equivalent access to the authored information, including nonvisual selection and editing.

Specialist modes expose import/export only through a published owner format contract. A source-owner import returns validated accepted data or rejection/loss report, with explicit confirmation of any permitted conversion; export identifies exact revision, format and permitted omissions. CSV/TSV paste/copy is a bounded interaction, not a claim of Office file fidelity. Offer enabled XLSX/ODS workbook and PDF/SVG/PNG/JPEG board export through Publisher's authorised exact-revision export operation. Display available formats, formula-values/native-formula options and applicable losses, obtain explicit approval, show progress or qualified failure, and download only a confirmed released file. No direct client-side file-generation bypass, Office/graphic import or round-trip guarantee, embedded scripts, external fetches or automatic cloud sync. The canonical structured content, calculation rules, native exchange formats, durable workflows and session authority are defined in the [Publisher collaborative document contract](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/publisher/capability-record.md#collaborative-authoring-and-structured-document-types). Native versioned JSON is lossless for workbooks and boards; CSV/TSV imports and exports one selected sheet using explicit type/formula policy and disclosed losses. Spreadsheet calculations before confirmation are provisional; the canonical result is Publisher's.

### Bounds and operation

Use source limits when stricter. Presentation defaults and ceilings: 25 rows per page (maximum 100), 200 editable schema paths, depth 16, 1,000 repeated elements across a form, 2 MiB UTF-8 serialised edit snapshot, 64 KiB live operation/paste chunk, 20 simultaneous participants per resource, 100 unacknowledged operations or 1 MiB queued changes per participant, 20 updates/second per participant with burst 40, 30-second heartbeat, 90-second disconnected presence expiry, 30-second command deadline. Spreadsheet initial working limits 20 sheets, 100,000 populated cells total, 10,000 rows and 256 columns per sheet, 10,000 cells per paste; board 5,000 objects, 10,000 connector endpoints and 100,000 stroke points total, subject also to snapshot limit. Owner-approved larger source data may be viewed in bounded windows; refuse unsupported editing without truncation. Apply backpressure, coalesce presence, page/virtualise long lists and grids, bound schema and diff processing and cancel obsolete reads. Do not drop unacknowledged edits silently at limits. Show recovery choices; never weaken validation or access under load.

For a documented reference browser and local composed host, p95 interaction feedback ≤100 ms, field typing/selection ≤100 ms for representative 10,000-character content, opening first page of 25 documents and a representative 100-field document ≤2 s, live accepted edit displayed to another connected participant ≤500 ms p95 at 20 participants and five accepted updates/second per resource, checkpoint acknowledgement ≤3 s p95 under normal provider conditions. Measure 30 warmed repetitions and a 10-minute concurrent run across ten resources; record provider and network conditions. Separate provider delay from UI responsiveness; pending remains explicit. Use cancellation and bounded retry for reads (at most two retries with backoff); never automatically retry an uncertain mutation absent authoritative deduplication. No global client cache or shared mutable workspace state. Horizontal serving of presentation must not require sticky authority or a private editor database; collaboration owner provides consistency across instances.

## 3. Public interfaces

### Information model

All models are transient presentation values unless explicitly owned by a source. Required fields are singular unless marked optional (?) or sequence ([]); opaque owner identifiers are validated against their source contracts. No physical schema or durable Content Editor data store.

| Model | Fields, authority and constraints |
|---|---|
| Context | installation, tenant?, site?, organisation?, group?, subject?, locale, timeZone, contextEpoch, permission/action hints; trusted server-derived scope, subject and epoch are immutable for a mounted workspace; locale BCP 47, time zone approved IANA; browser hints confer no authority. |
| Field | path, labelKey, profile, max, source, readOnly, disabled, errors[]; owner field path and Rich Text declaration, one source string within limits for accepted edit; label/message keys from owner or presenter; invalid working source never persisted. |
| Type | owner, typeId, schemaVersion, schema, richTextFields[], widget declarations[], allowedActions[], defaults?; authorised owner descriptor, immutable version; paths unique, widgets allowlisted; no executable schema. |
| Document | owner/type/resource ID, scope, version, digest? (opaque), content, state, locale?, provenance?, allowedActions[], eligibility?, backlinksCount?, schedule?; source facts, distinct revision identifiers; only present authorised values. |
| ListQuery / Page | type?, state?, locale?, source-supported filters/search/sort?, limit, cursor?; rows[], nextCursor?, total?, asOf?; cursor opaque/scope-bound, total only source-confirmed; no client-invented completeness. |
| Edit / Action | field path and candidate value or full content, expectedVersion, action, targetVersion?, schedule?, acknowledgedLinks?, requestId?, correlationId; user intent, owner-defined validation and permission; unique request identity if supported. |
| WorkingView | contextEpoch, resource, baseVersion, base snapshot, candidate, dirty paths[], validation[], interaction state, lastConfirmedReceipt?, outstanding request?; volatile, at most one current document per view; never shared across scopes. |
| Session / Update | owner resource/scope, session ID, epoch, format/version, baseVersion, checkpoint?, causal watermark, participant capability and expiry; update ID, sequence/causal position, bounded typed changes, actor from server; unique per session/epoch, no trust in client actor. |
| Receipt | owner/resource, request ID where supported, version/digest?, checkpoint/watermark?, outcome (confirmed, rejected, pending, uncertain), actual state?, safe reason/message reference?, correlation?; only owner confirmation asserts durable save, procedure or publication; no inferred success. |
| SpecialistView | resource, formatVersion, baseVersion, authorised typed sheet/cell or board/object snapshot and source-calculated/status values; selection and viewport volatile, not canonical. Canonical workbook/board schemas belong to the designated owner, not this presentation model. |

### Typed operations and transport mappings

Names in this table are conceptual Content Editor public interactions; owner methods are existing Publisher contract mappings where named. Composition supplies compatible public functions/clients; the editor owns no independent business HTTP API, including when embedded. A host may use Publisher's HTTP API or a reusable owner-provided server binding when it is disabled, without private access or duplicating rules. No new Editor endpoint is asserted to exist. The Publisher editorial-2 target projection and new routes are specified in Publisher's public contract.

| Typed operation | HTTP method and path (Publisher prefix /api/publisher) | Permission | Input → output |
|---|---|---|---|
| composeEditor / mount / unmount | None | Host assembly; source access for protected mode | Bindings, context, mode, options → mounted view or safe unavailable; release state/subscriptions on unmount. |
| editField / validateField / previewField / resetField | None | Supplied field's read/edit state; no independent grant | Field, candidate or reset intent → change/validation, safe tree or original value; synchronous bounded local work, no durable effect. |
| registerWidget / editSpecialist | None | Host-approved contribution; source read/edit | Versioned descriptor and typed value/intents → accessible editor and bounded candidate/validation; no canonical save. |
| listTypes | GET /admin/types | Source authorised type discovery | Context → authorised type descriptors (Publisher types()). |
| listDocuments | GET /admin/documents | publisher.<type>.view-draft | ListQuery → Page (documents()). |
| openDocument | GET /admin/documents/{id} | view-draft | ID, optional version → Document or concealed absence (document()). |
| history / compare | GET /admin/documents/{id}/history and authorised document reads | view-draft | ID, version pair, source pagination if available → history or accessible derived diff (history(), document()). |
| backlinks | GET /admin/documents/{id}/backlinks | view-draft | ID → authorised link inventory/count (backlinks()). |
| preview | GET /admin/documents/{id}/preview | view-draft | ID and supported revision selector → authorised non-public preview; if historical selector unsupported do not substitute current. |
| create | POST /admin/documents | publisher.<type>.edit | Type, content → confirmed draft ID/version or failure (create()). |
| save / submit / withdraw / reopen / restore | POST /admin/documents/{id}/actions | edit | Edit/Action incl. expectedVersion and restore target → Receipt (act()). |
| publish / schedule / unpublish / archive | POST /admin/documents/{id}/actions | publisher.<type>.publish | Action, expectedVersion, applicable schedule/backlink acknowledgement → Receipt (act()). |
| remove | DELETE /admin/documents/{id} | publisher.<type>.delete | ID, expectedVersion, explicit confirmation in UI → source deletion result/version count (remove()). |
| reconcile | GET /admin/documents/{id}/receipts/{requestId} and GET /admin/documents/{id} | view-draft and authority for receipt | Outstanding request/ID/base → confirmed matching receipt, current source facts, or unresolved uncertainty; no deletion inferred. |
| reconcileCreation | GET /admin/receipts/{requestId} | type edit and originating receipt authority | Type and request ID when create/import ID is unknown → qualified receipt or concealed/unknown. |
| joinSession / recoverSession | POST /admin/documents/{id}/sessions | view-draft; edit for write membership | Mode, format version, prior epoch/watermark? → authorised session, snapshot or replay/reset, current base, expiry. |
| subscribeSession | GET /admin/documents/{id}/sessions/{sessionId}/stream | view-draft and active membership | Epoch, after watermark → authenticated ordered stream of changes, presence and status. |
| applyUpdate / updatePresence | POST /admin/documents/{id}/sessions/{sessionId}/updates or /presence | edit for update; view-draft for presence | Epoch, unique request, base watermark, bounded typed edits or presence → acknowledged update or scoped conflict, current watermark. |
| checkpoint | POST /admin/documents/{id}/sessions/{sessionId}/checkpoints | edit | Epoch, request, expected base, watermark → durable checkpoint receipt, not committed revision. |
| commitSession | POST /admin/documents/{id}/sessions/{sessionId}/commits | edit | Epoch, request, expected base, checkpoint/watermark → committed revision/digest or conflict. |
| resolveSessionConflict | POST /admin/documents/{id}/sessions/{sessionId}/rebase | edit | Current source version, expected watermark, resolved bounded candidate → rebased working snapshot or conflict. |
| leaveSession | DELETE /admin/documents/{id}/sessions/{sessionId}/participants/self | active membership | Epoch, request → membership closed; checkpoint retained under owner policy. |
| selectReference / contextualAction | Provider's published typed/transport contract only | Independent provider and source access | Scoped authorised reference/revision and intent → selection/status/owner receipt; no implicit publication. |
| inspectImport / importContent | POST /admin/structured-documents/imports/inspect or /commit | publisher.<type>.edit | Format/version, bounded native JSON or CSV/TSV, explicit mapping/loss acknowledgement → validation report or new draft receipt. |
| exportContent | GET /admin/documents/{id}/export | publisher.<type>.view-draft and current export/disclosure authority | Exact revision, format, sheet?, approved projections?, format-specific options? → authorised native JSON/CSV/TSV or enabled workbook/board file, source revision, qualified loss metadata and applicable digest. |

Queries and commands are asynchronous except bounded local editing, local comparison and composition declarations. Queries have no business mutation. Validate request shape and cap payload before transmission, but owner rechecks every command including direct HTTP. Preserve Publisher's 401 unauthenticated, 403 forbidden/insufficient-assurance, 404 concealed absence, 400 validation-failed, 409 conflict, 429 throttled and 503 unavailable semantics; successful responses use actual owner receipt, not assumed status. Never treat API-disabled 404 as authorisation to use an alternate route. The table defines the intended mapping to Publisher's published editorial-2 target facet; its explicit version header preserves existing routes and legacy response shapes. All target session/structured operations remain implementation obligations, not existing runtime claims. Generic site-wide Publisher import/export remains a separate server-only administrative operation.

The required collaboration provider contract must establish authorised join and expiry, snapshot plus base revision/epoch, ordered deduplicated updates and acknowledgements, scoped presence, access recheck/revocation, atomic durable checkpoint with watermark and recoverable source revision/digest semantics, commit preconditions, bounded replay, reconnect, close and authoritative request reconciliation. At least-once delivery cannot cause duplicate accepted edits/checkpoints. A receipt distinguishes live acceptance from durable checkpoint and committed revision. Transport must enforce equivalent IAM and procedure checks independently of presentation, including origin protection and reconnection. Publisher owns the contract, HTTP mappings and authorised server equivalents in its conceptual specification. The stream is authenticated server-to-client delivery with bounded replay; mutations use typed commands with current authority and origin validation. No separate generic collaboration service or editor business endpoint is required.

### Errors and diagnostics

Preserve origin-owned errors via [Error Normalisation](https://github.com/nuxt-layers/architecture/blob/master/docs/libraries/error-normalisation/stateless-library-record.md). Publish immutable source catalogue schemaVersion 1, source content-editor, revision `"1"` (string). Code and messageKey are content-editor.<input-code>; categories and retry are the canonical vocabulary. All input/limit failures are rejected before mutation; dependency/processing failures report failed for local work, uncertain when a dispatched source mutation lacks an authoritative outcome. No recursive normalization.

| Input code | Category | Retry | Meaning / recovery |
|---|---|---|---|
| invalid-context | invalid | no | Missing or incompatible trusted scope; remount with authorised context. |
| invalid-input | invalid | no | Malformed field, operation or contribution; correct input. |
| unsupported-schema | invalid | no | Required schema/widget/format cannot be represented; preserve content, disable mutation. |
| limit-exceeded | invalid | no | Presentation bound reached; reduce workload or use approved owner mode. |
| invalid-edit | invalid | no | Local candidate fails source declaration; correct before sending. |
| context-changed | conflict | no | Epoch changed; discard protected view and re-authorise. |
| edit-conflict | conflict | no | Working snapshot cannot be reconciled; compare and resolve. |
| provider-unavailable | unavailable | conditional | Required binding or authorised read unavailable; reconnect/reload. |
| outcome-unknown | unavailable | unknown | Source mutation may have committed; reconcile, never blindly retry. |
| processing-failed | internal | unknown | Unexpected local processing error; safe fallback, no false success. |

Source errors remain source-owned (e.g. version-stale, still-linked, held, approval-missing, review-required, consent-missing, insufficient-assurance); do not relabel them as editor errors. Validate catalogue enum compatibility against accepted Error Normalisation definitions; safe message parameters limited to bounded field label key, approved format token or integer limit, no document titles/content, user IDs, URL or raw exceptions. On malformed/unrecognised errors use generic safe failure and preserve certainty/correlation at the trusted boundary.

Optional redacted diagnostic facts through the host's independent diagnostic facility use content-editor.schema-unsupported (warning), content-editor.validation-failed (debug, counts only), content-editor.provider-unavailable (warning), content-editor.reconcile-required (warning), content-editor.session-interrupted (warning), content-editor.limit-reached (warning), content-editor.processing-failed (error). Supply source/version, code, severity, time, operation, correlation, outcome and bounded duration/count where approved; no draft text, formulas, paths containing identifiers, raw exception, clipboard, presence or secrets. No diagnostic failure may reverse a confirmed source action; rate-limit and discard non-required diagnostics rather than recursively log. Source and session authority produce their own required attributable audit evidence for access, joins/revocation, checkpoints/commits, changes, approvals and deletion; Editor creates no independent business audit or event. Host/owner enforces mandatory evidence gates. No editor-owned durable event, relay, reporting facts, scheduled jobs, cache, index, or notification. Local autosave/heartbeat are interaction timers, not Scheduler jobs; owner maintenance and durable work remain with their providers.

## 4. Roles, permissions and data protection

No new IAM permission vocabulary: the field component acts within a source form; protected workspace reads and commands use the exact resource-scoped permission of the owner (§3). Authors, reviewers, publishers and administrators are organisational role assignments, not hard-coded global roles; reviewers require their source Workflow authority. Presence and live view require current view access, mutations and checkpoints current edit access; publication/delete separately require their source permissions, applicable recency, phishing-resistant assurance and procedural completion. Display step-up through authorised Authentication flow, then re-establish context, fetch current source/version and require renewed confirmation of sensitive intent; never cache an assurance decision. Unknown authority fails closed. Current access decisions, not browser flags or group hierarchy, govern every request, session, read, preview, export and event subscription.

Apply [installation architecture](https://github.com/nuxt-layers/architecture/blob/master/docs/architecture/installation-architecture.md): bind installation, tenant, site/resource and applicable organisation/group/personal scope on the server. Public viewing never implies editing; personal drafts and group/tenant resources remain separately scoped. Platform-wide or cross-tenant administration needs explicit authority for each target; no operator or parent-group implicit content access. Switch context by closing session, aborting outstanding requests, clearing snapshots/clipboard helper state and reloading authorised descriptors; discard late responses for old epochs. Source owner controls sharing, membership, delegation, revocation, legal holds and erasure. No editor sharing grant, invitation token, storage access or independent public draft URL. Existence concealment must include search counts, errors, history, links, presence and thumbnails.

Treat schemas, input, paste, files, remote results, rich trees and session payloads as hostile. Use bounded validation and escaping, safe-tree rendering, no raw HTML insertion or dynamic execution, URL and attachment checks by authority, CSRF/origin enforcement, authenticated encrypted transport and least-privilege provider bindings; no credentials in client resources. No private store reads or browser durable drafts, telemetry replay, persistent clipboard history or service-worker caching of protected views. Authorised checkpoint recovery is server-owned and subject to retention/holds/erasure and lawful disclosure; ephemeral presence is removed on departure/expiry. No independent retention policy. Protected routes and previews are no-store, non-frameable and no-referrer; use non-identifying titles and URLs and noindex for previews. Avoid unnecessary personal details and private previews in logs or diagnostics. Apply owner policy/consent, content safety and legal eligibility without client substitution. GDPR/UK GDPR, accessibility and online-safety duties apply according to qualified Legal Compliance and the source's jurisdiction; authoring software is not evidence of legal compliance. Use [ATAG 2.0 AA](https://www.w3.org/TR/ATAG20/) for authoring and [WCAG 2.2 AA](https://www.w3.org/TR/WCAG22/) for interface and supported web output; accessibility warnings assist correction but do not replace source checks.

## 5. Dependencies and composition

Expose one documented composition entry point for selected modes with versioned public definitions, reusable field and workspace components, owner adapters and declarative help/message contributions. Host supplies only selected providers, trusted scope and application placement; no consumer-specific reimplementation or Nitro plugin requirement for the editor. Independent field mode requires Rich Text, UI, Theme Manager's public theme tokens and Error Normalisation; it accepts supplied values and callbacks, no Publisher or IAM service call. All three managed document/workbook/whiteboard modes require Publisher's definition, revision, query, approval, lifecycle, structured-content and collaborative-session contracts, including Publisher's enforcement of IAM. The standalone supplied field mode remains independent. Publisher supplies opt-in built-in workbook and whiteboard type definitions; the host selects them without writing schemas or calculation logic. Publisher must not require Content Editor to operate. Page Builder, Gallery and other source controls may embed field components without a reverse dependency. UI must not depend on Editor. Use explicit compatible owner adapters shipped by the editor or provider, not arbitrary host wrappers. No unaccepted provider fallback.

| Provider / scope | Contract and absence behaviour |
|---|---|
| Rich Text, UI, Theme Manager (all active presentation modes) | Canonical profile/check/tree, accessible primitives/safe renderer, effective semantic theme. Missing/incompatible required contract prevents mounting affected mode. |
| Publisher (all managed modes) | Definition, revision, query, lifecycle, approval, collaborative sessions and structured-content contracts. Missing/incompatible source refuses managed modes; standalone supplied field mode remains. |
| Authentication, Authorisation (source security) | Publisher enforces trusted caller, current access and applicable step-up. Editor receives owner-qualified status and uses host authentication navigation; it never makes an IAM decision or directly calls IAM. |
| Media (reference control) | Authorised select/upload/preview/description/eligibility; unavailable disables selection; source continues refusing unresolved required assets. Never raw Storage access. |
| Metadata, SEO (context panels) | Authorised taxonomy, semantic validation, SEO assignment/preview; each owns its writes. Missing panel disabled, no inferred approval or indexing. |
| Localisation (independently composed panel) | Provider's own contextual view receives authorised document reference/revision and performs its operations; Editor accepts only Publisher-confirmed variants and distinguishes candidates. Absent panel disabled. No Editor call to Localisation. |
| Search (independently composed discovery panel) | Search's presentation queries eligible projections and returns a selected source reference. Editor reopens via exact Publisher reads; absent panel leaves source filters. No Editor call to Search. |
| Clock (source scheduling) | Publisher obtains qualified instant interpretation; Editor supplies local date/time, zone and explicit offset choice and uses locale formatting. No direct Clock call. |
| Error Normalisation (editor boundary), Logging (host diagnostics) | Canonical error definitions and safe normalisation; invalid result uses generic safe unknown outcome. Redacted facts may flow to the host's independent diagnostic facility; no Editor call to Logging or wait for intake. |
| Export (optional supported document export) | Safe authorised rendering from source-selected revision. Managed workbook/board generation goes through Publisher's export operation; show only available formats, retain native exchange independently, and explain disabled generated modes. |
| Help (host-composed contextual resolution) | Native resources contributed regardless; the host may mount Help independently using context identifiers. Editor never calls Help; absent Help leaves essential labels/instructions available. |

Workflow, Scheduler, Content Security, Moderation, Privacy, Legal Compliance, Reporting, Audit, Message Queue, Storage, Integrations and Federation operate through the responsible owner, not direct editor dependencies merely because their qualified statuses appear. Show revision-bound scan/hold/quarantine, recheck, moderation report/case navigation and appeal only where source advertises authorised actions; do not invent a Publisher moderate permission or case workflow. Gallery supplies its album/ordered-media control; Course supplies its structured curriculum editor; Page Builder supplies layout-specific controls; no duplicate domain logic. Native help editing stays source-owned; supplementary published help uses Publisher. Policy documents may be authored via Publisher, not made valid by Editor. SEO contextual panel remains independently optional; application public views remain host-owned.

Editor owns no durable configuration. Declare versioned presentation options at composition: presentationEnabled boolean default true (false leaves independent embedded controls); enabledModes set of field/document/spreadsheet/whiteboard default selected compatible modes, mandatory first-release suite cannot be accepted by disabling a required mode; defaultPageSize integer 1–100 default 25; presenceVisible boolean default true (cursor visibility preference, not authority); optional widget allowlist and feature panel selection default none unless explicitly bound. Scope installation composition with authorised site/tenant overrides only where host Configuration policy allows, tenant cannot widen owner limits or access. Publisher owns effective autosave timing and retention settings; Editor presents their confirmed values without maintaining a second configuration. Host Configuration supplies effective version and precedence for presentation options; validate settings at activation, reject invalid configuration and retain last approved compatible non-security settings only while authorised. Missing authority/security policy disables affected operation. No credentials, provider endpoints or storage settings in editor options. No direct Configuration dependency when immutable options are supplied; if dynamic configuration is selected the host supplies the effective settings, not a duplicate editor admin store.

Initialisation validates selected contract versions, schema/widget registration, bindings and resource contributions. Do not expose a non-ready selected mode. On shutdown stop new operations, cancel reads, close subscriptions and retain truthful uncertain outcomes; checkpoint durability is the owner's responsibility. Compatible upgrades preserve public identifiers, field values, keyboard behaviour and owner formats; reject incompatible live session protocol/schema epoch, reconnect after owner migration, never reinterpret old snapshots silently. Use separately scoped owner PostgreSQL/other approved resources as required by their contracts. Content Editor requires no independent database, bucket, Temporal worker, queue or operator credential. Collaboration requires a real authenticated bidirectional session facility and owner-scoped durable checkpoint store; the current [infrastructure contract](https://github.com/nuxt-layers/infrastructure/blob/master/CONTRACT.md) supplies scoped PostgreSQL and ingress, not permission to allocate an editor database. Publisher uses its own scoped PostgreSQL persistence, authenticated ingress and owner-managed coordination; no new infrastructure class is needed. Exact transport library and private schema are implementation choices. Prefer permissive open-source components; review exact licences, security and fidelity before adoption; no commercial or reciprocal licence assumed accepted.

**Dependency selection.** The standalone field mode consumes Rich Text, UI, Theme Manager and Error Normalisation; each managed mode additionally consumes Publisher. Media, Metadata, SEO and Export are optional contextual providers with their own scoped contracts. Authentication, Authorisation, Clock, Logging, Help, Search and Localisation are either Publisher-owned prerequisites or separately mounted host/provider facilities: Editor neither calls their services nor receives authority from them. Context links and resource contributions are information exchange. Help independently links to the host-mounted editorial workspace; it does not call or initialise Editor. Selected modes have no return dependency into Editor, and provider-owned operations terminate independently. The host selects compatible provider modes using FAC-10; no optional unrelated provider feature is needed to initialise a managed editing mode.

**Ownership and delivery.** The established Publisher document master owns canonical workbook and whiteboard content, deterministic calculation, collaboration sessions, checkpoint custody, revision commitments and export. The existing registered-type boundary is extended with reusable built-in structured types, not a new domain or new document master. Publisher's reciprocal specification defines the complete owner model and operations. Content Editor is responsible for their usable authoring presentation; the additive owner contract facets are published in §8; their implementation remains future work. No unresolved conceptual ownership or format decisions remain in the conceptual record; the provider-facing target facets in §8 are now published; production readiness remains future implementation work. The exact editing engine, transport implementation and persistence layout are implementation choices subject to the governing standards.

## 6. Presentation, help and internationalisation

Provide the following reusable views, independently embeddable; suggested host route prefix /editor, movable or disabled. A Publisher-labelled sidebar destination and dashboard card may mount the same workspace, or link directly to an Articles filter. Host owns routes, navigation and access guard; no duplicate dashboard. One main landmark in composed screen.

| View / suggested relative route | Information and actions |
|---|---|
| Dashboard / | Authorised types, recent documents, source-derived review/schedule/issue queues and counts, create/open/filter; no hidden counts. |
| Document library /:type | Type, status, locale, supported search/sort/filter, page controls, current revision/provenance, create and open; source pagination. |
| Create/edit /:type/new or /:type/:id | Schema-derived labelled fields, accessible specialist controls, validation, save status, dirty warning, preview, review/lifecycle and optional panels; actual permitted actions. |
| History /:type/:id/history | Versions, authorised authors/times, compare, historical preview, restore with expected version; no hidden revision leakage. |
| Preview /:type/:id/preview | Labelled local/owner/revision preview, safe content, eligibility and return-to-editor; no public access. |
| Review, schedule and issues /queues | Authorised type/state filters, review/approval digest, schedule with zone, safety/hold/backlink issue, source actions; optional case navigation only. |
| Collaboration (embedded) | Participants, connectivity, pending/live/durable/committed status, reconnect, conflict and recovery; read/edit parity and source-confirmed outcomes. |
| Spreadsheet / whiteboard (embedded or owner resource route) | Specialist controls and accessible alternatives in §2, revision, checkpoint, presence, validation and permitted owner actions; unavailable when canonical provider absent. |

All views distinguish loading, confirmed empty, concealed absence, partial coverage, dirty, disabled, pending, uncertain, rejected and confirmed outcomes. Preserve form focus and authorised edits on transient rejection; focus first invalid field or summary, announce status through assistive technology without excessive live chatter, restore focus after dialogs and preserve keyboard navigation. Responsive contained layouts at 320–1920 CSS pixels, tablet orientation, narrow host containers, touch and keyboard, light/dark semantic tokens. Toolbar supports keyboard navigation with labelled controls and pressed states, visible focus, no trap; dialogs have explicit cancel and focus restoration. Grids offer labelled row/column/cell navigation and textual formula/error values; boards provide accessible ordered object editing and keyboard movement, not pointer-only actions. Colour, cursor or badges alone never convey state. Preserve author accessibility information on paste, format conversion and save; prompt for alternative text, meaningful links, headings, table headers and board descriptions; provide accessible correction and disclose unsupported conversions. Apply ATAG and WCAG as in §4, including manual assistive-technology and composed-page review. User-facing text is never hard-coded.

Native help in /help/ with stable IDs content-editor.field, .documents, .schema, .preview, .history, .review, .schedule, .references, .collaboration, .recovery, .spreadsheet, .whiteboard, .access, .configuration and .errors; map each view/control and error family to the relevant context. Explain format limits, paste/accessibility, draft versus durable save, revision conflict, recovery and data-loss limits, permissions/step-up, source ownership, provider absence, review and deletion consequences. Scope help to eligible authors, reviewers, administrators and operators; no restricted examples in public resources. Source owns en-GB help and compatible translations; optional Help resolves context, no manual registration. Developer /docs/ and root CONTRACT.md describe public components/operations, schemas, version support, settings, permissions, source mappings, error outcomes, dependency modes, security, minimal composition and migration without private implementation knowledge.

Own en-GB /i18n/ resources under content-editor: field.*, toolbar.*, schema.*, documents.*, preview.*, history.*, action.*, review.*, schedule.*, reference.*, collaboration.*, recovery.*, spreadsheet.*, whiteboard.*, status.*, configuration.*, help.* and catalogue error keys. Cover every label, accessible name, tooltip, instruction, confirmation, empty/loading/failed/pending and recovery state; parameters only bounded counts, approved field-label references, format tokens and authorised display values, with correct pluralisation. Source messages retain their namespace and parameters. Validate contribution collisions, missing keys and overrides, use effective host BCP 47 locale and approved deterministic en-GB fallback, indicate fallback language for help, support RTL and bilingual editing. Use Intl/CLDR for counts and times; author content and source locale variants remain owner-controlled, not automatically translated. No direct Localisation dependency for interface messages. Essential instructions remain available without optional Help.


## 7. Public TypeScript and component bindings

These are target root exports. All data is read-only to consumers except explicit candidate values. Identifier, digest, version, cursor and watermark are opaque source values; do not construct or interpret them. JSON is finite inert JSON only; references are not credentials. `AbortSignal` is local and must not be serialised. All asynchronous operations settle by the 30-second command deadline with a qualified result; stream lifetime is controlled by unsubscribe, heartbeat, expiry and authority. Provider failures are mapped without changing owner meaning. The following Editor-owned projections are not new Publisher API types; source-owned canonical values remain intact. Context is established by the server; a client cannot choose another resource scope or assert its own authority.

```ts
import type { RichTextProfile, RichTextNode, RichTextVersion,
  RichTextCheckResult, RichTextReadResult } from '@nuxt-layers/rich-text'
import type { Catalogue } from '@nuxt-layers/error-normalisation'
import type { PublisherEditorial as P } from '@nuxt-layers/publisher'
import type { UiRichTextReferences } from '@nuxt-layers/ui'

export type Json = null | boolean | number | string | readonly Json[] |
  { readonly [key: string]: Json }
export type Mode = 'field' | 'document' | 'spreadsheet' | 'whiteboard'
export type Interaction = 'clean' | 'dirty' | 'validating' | 'saving' |
  'conflict' | 'disconnected' | 'uncertain' | 'access-lost' | 'closed'
export type Action = 'save' | 'submit' | 'withdraw' | 'publish' |
  'unpublish' | 'archive' | 'reopen' | 'restore' | 'remove' |
  'schedule'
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
// Selected Publisher target facade; bind only the owner-published editorial-2 client.
// Reusable Editor-owned adapter performs projection and field-level presentation without business logic.
export interface ManagedBinding {
  readonly contractVersion: 2
  readonly client: P.EditorialClient
}
export interface EditorComposition {
  readonly providers: { readonly richText: 1; readonly ui: 1;
    readonly themeContract: 1; readonly themeVocabulary: 2; readonly errorNormalisation: 1 }
  readonly options?: PresentationOptions
  readonly managed?: ManagedBinding
  readonly seo?: import('@nuxt-layers/seo').SeoEditorial.Client
  readonly effectiveOptions?: { readonly revision: string; readonly options: PresentationOptions }
  // Provider-owned independent views, explicitly registered by host selection;
  // no Editor-owned service or credentials.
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

Provider version values identify selected compatible contracts, not authority or proof of readiness. The composition operation verifies the registered actual providers and resource contributions; an incompatible or absent member disables the selected mode even if a consumer supplies the expected number. A widget contribution must be host-approved at composition and resolve to an explicitly registered public component; registerWidget refuses unknown, duplicate conflicting or incompatible IDs. editSpecialist validates and stages a bounded working intent only; durability requires the owner operations. Field operations are bounded and synchronous, with no provider mutation. The controlled component modelValue is the working value; Field.source is the owner-supplied original for reset, replacement of the owner baseline is explicit through props, does not silently discard a dirty value. Emit change/validation per accepted local candidate and no mutation event in read-only/disabled state. Invalid edit text can be returned as a working candidate with rejected validation; it must never be marked saved. Read-only/disabled cannot change/reset a source. Reset emits the supplied original only for an authorised editable field. The validation and preview functions delegate to Rich Text version 1; a safe parse fallback cannot satisfy the save check. Session updates are already PublisherEditorial.EditOperation, using stable owner IDs and expected prior value. The adapter does not invent paths or recalculate formulas. Request ID is the unique operation/deduplication ID, owner watermark/epoch and numeric committed version pass unchanged. A rejected update advances nothing. Map Publisher live acceptance, durable Checkpoint, committed revision and pending/uncertain receipt separately.

### Exact owner adapter mapping

Mount managed mode only with `managed.contractVersion === 2` and `managed.client.contractVersion === 2`, selected through `usePublisher().editorial` or the equivalent independently authorised server binding. Host supplies approved context and the provider client; the Editor implements projection, never host reimplementation. Bind the client's trusted scope to the current context; verify resource owner, scope, locale and type against each owner result, abort and discard on context epoch change. All scalar owner IDs, versions, digests, watermarks, request IDs, checkpoint IDs and source structured values pass unchanged. No parsing opaque IDs. Creation type descriptor uses eligible type, JSON Schema, declared widgets/defaults/paths and allowedActions; rich-text field version 1 (default), no invented schema. Current action hints and source-specific effect determine presentation. The corresponding exact HTTP paths and request/response types are in Publisher's additive editorial-2 contract; client sends X-Publisher-Contract: editorial-2 on reused paths. No independent Editor HTTP interface. Browser never sends a trusted caller, scope or assurance proof.

| Editor operation | Publisher editorial client | Result mapping |
|---|---|---|
| listTypes / listDocuments / openDocument | listDocumentTypes / listDocuments / getDocument | owner descriptors/page/document unchanged; no hidden counts, no local pagination inference |
| history / compare | listHistory / getDocument twice | exact two authorised revision values; local field-level diff, never raw markup |
| backlinks / preview / eligibility | getImpact / getPreview / eligibility | exact impactRevision, count, version, digest and qualified result; safe trees per field with current references; open authorised historical revision only |
| create / act / remove | createDocument / transitionDocument / deleteDocument | preserve request and expectedVersion, acknowledge impact; confirmed=true only UI control, not credential; schedule intent uses publish with publishLocal/unpublishLocal or UTC instants, restore uses version, no parallel action vocabulary |
| reconcile / reconcileCreation | getReceipt / getCreationReceipt | exact receipt; null means unknown/concealed, never rollback |
| join / subscribe | joinSession / subscribeSession | source SessionSnapshot and StreamEvent unchanged; close AbortSignal on unmount, async iteration and callback per event |
| applyUpdate / updatePresence | applyUpdate / updatePresence | same requestId and canonical operation list, live acceptance does not create saved version |
| checkpoint / commitSession / resolveSessionConflict / leaveSession | corresponding owner method | durable Checkpoint distinguished from committed receipt; unchanged version when no content change; new owner epoch after rebase |
| inspectImport / importContent / exportContent | inspectStructuredImport / commitStructuredImport / exportStructuredDocument | bounded exact source request, inspection digest, approved losses, verified released bytes; no direct renderer |

For `Reply<T>`, a confirmed read is source-confirmed value; an authoritative receipt with committed outcome is confirmed only for its stated operation (live update acceptance is not a revision). Rejected/failed/cancelled is safe source failure, pending retains request ID, uncertain outcome retains request ID and safe reason. An unknown read or failure before dispatch reports failed rather than pretending durable outcome; null receipt remains unresolved. Discard late responses on stale context; do not turn a timeout into rejection after dispatch. For creation/import before an ID is known reconcile by type and request ID, not broad search. Local preview uses Rich Text validation and `UiRichText` with owner-qualified references; `UiToolbar` provides keyboard interaction. Map Publisher's safe document-path mapping into UiRichTextReferences.documents[id].destination (site-local route), assets[id].url into src/href only for the authorised field/reference and context. Missing entries inert. No source identity or private URL leakage. Use version 1 semantic theme contract and vocabulary 2; use public stylesheet and semantic utilities only.

Optional contextual panels use independent providers: `MediaPicker` receives source-authorised groupId/audience (and optional kinds/multiple), `select(AttachmentRef[])` stages a candidate; `MetadataTermSelector` takes vocabularyId, modelValue (TermRef[]), schemeVersion?, multiple?, disabled?, resource?, purpose and locale?, returns `update:modelValue`, `validation(AssignmentValidation)` or `unavailable(MetadataError)`; MetadataService owns selection/validation and assignment receipts. SEO uses `createSeoEditorialClient` (public root and `SeoEditorial.Client`) with key and exact sourceRevision, assignment/preview and receipts; Export's `discoverFiles/generateFile` is invoked by Publisher for source-owned generated-file release. The source preview's exportOptions declares current available format and required losses; absent generated format is not offered, and options never constitute authorisation. Owner adapters are bound through their published contracts, not generic host bridge functions. No Editor-owned Metadata/SEO/Export IAM or API. Selection only stages an authorised candidate; Publisher must revalidate upon source write. Disable an absent/unready provider panel while keeping mandatory compatible modes.

### Target composition and contextual inputs

Install and register the selected layers at accepted revisions; target field-only composition (no managed provider or optional panel):

```ts
import { composeEditor } from '@nuxt-layers/content-editor/field'
const registration = composeEditor({ providers: {
  richText: 1, ui: 1, themeContract: 1, themeVocabulary: 2, errorNormalisation: 1
}, options: { enabledModes: ['field'] } })
```

The `/field` overload uses the same field-only Context, Field, FieldChange, Problem, Reply and presentation options limited to `presentationEnabled`, `defaultPageSize`, `enabledModes: readonly ['field']` and `presenceVisible`; field registration exposes only `modes`, `mount('field', Context)` and `unmount`, with mounted `mode`, `contextEpoch`, `unmount`. These declarations contain no optional provider imports. Use the returned successful registration to mount the field with a trusted host context; `ContentEditorField` also accepts the supplied field directly without a business service. For managed mode import root `composeEditor` instead and include `managed: { contractVersion: 2, client: usePublisher().editorial }` from the already composed Publisher layer; select document, spreadsheet and whiteboard modes together for full first-release acceptance. The host controls placement and resolves current context through its authorised application shell. Independently registered provider components and the optional SEO client are selected below. No private API, no host business mapper, no duplicate plugin, no claims of currently importable package. The declared versions must match selected actual providers; a mismatch refuses mount.

```ts
import type { AttachmentRef } from '@nuxt-layers/media/contracts'
import type { TermRef, MetadataResourceRef, AssignmentValidation } from '@nuxt-layers/metadata/contracts'
import type { SeoEditorial } from '@nuxt-layers/seo'
export type ContextualSelection =
  | { provider: 'media'; refs: readonly AttachmentRef[] }
  | { provider: 'metadata'; resource?: MetadataResourceRef; terms: readonly TermRef[]; validation: AssignmentValidation }
export type ContextualResult = ContextualSelection | { provider: 'seo'; result: SeoEditorial.Result<SeoEditorial.PreviewResult | SeoEditorial.Receipt> }
```

The contextual selection is returned as a candidate to the authorised mounted source, which validates it on save. No missing or unknown validation permits use. Context loss discards pending selections, preview and responses. SEO panel requests use the exact selected source key/revision through the bound public client, never forge authority. Per-mode optional client/panel absence disables that panel. Optional Export mode is selected and carried entirely by Publisher's source-owned export capability, not an Editor business dependency in runtime wiring.

### Components (Nuxt `#components`)

Names and interaction payloads below are target identifiers. All components receive optional `disabled?: boolean` and source-scoped accessible `labelKey?: string` unless the label is mandatory. No arbitrary HTML, untrusted component name or server function in serialisable props. The model and events do not write source state independently.

| Component | Props | Events | Slots |
|---|---|---|---|
| ContentEditorField | `field: Field`; `modelValue: string` | `update:modelValue(string)`, `change(FieldChange)`, `validation(RichTextCheckResult)`, `reset()` | `help`, `error({ problem: Problem })` |
| ContentEditorWorkspace | `editor: MountedEditor`; `typeId?: string`; `resource?: Resource` | `open(Resource)`, `receipt(Receipt)`, `problem(Problem)`, `close()` | `toolbar`, `unavailable({ reason: Problem })` |
| ContentEditorLibrary | `editor: MountedEditor`; `query: ListQuery` | `open(Resource)`, `create(typeId: string)`, `update:query(ListQuery)` | `empty`, `unavailable` |
| ContentEditorHistory | `editor: MountedEditor`; `resource: Resource` | `preview(version: number)`, `receipt(Receipt)`, `problem(Problem)` | `empty`, `unavailable` |
| ContentEditorPreview | `editor: MountedEditor`; `resource: Resource`; `version: number`; `candidate?: P.PublisherContentInput` | `close()`, `problem(Problem)` | `unavailable` |
| ContentEditorQueues | `editor: MountedEditor`; `query: ListQuery` | `open(Resource)`, `receipt(Receipt)` | `empty`, `unavailable` |
| ContentEditorSpreadsheet | `editor: MountedEditor`; `session: Session`; `readOnly?: boolean` | `change(Update)`, `receipt(Receipt)`, `problem(Problem)` | `toolbar`, `unavailable` |
| ContentEditorWhiteboard | same as Spreadsheet | same as Spreadsheet | same as Spreadsheet |
| ContentEditorCollaboration | `editor: MountedEditor`; `session: Session` | `status(Interaction)`, `receipt(Receipt)`, `problem(Problem)` | `unavailable` |

Slots are presentation additions, never substitutes for validation or protected action execution. Closing a view with pending/dirty/uncertain work requires the prescribed recovery/confirmation journey; authorised close clears subscriptions. Context epoch change immediately unmounts and does not restore earlier component state. Read-only is a constraint, not an authority grant. No editor-owned route is required; the host may mount these views on the relative routes in §6.

### Canonical specialist projections

Publisher's source models are consumed as read-only versioned data and owner-confirmed calculation values; editor intent and working view must retain every canonical value and stable ID. The following is the required semantic model from Publisher's conceptual record, not a second format:

All structured values use formatVersion 1 and the standard Publisher document envelope (scope, type, opaque document ID, revision, digest, locale, author/provenance and lifecycle). Publisher owns validation, deterministic canonical serialisation and exact revision digest; calculated results are derived from the same canonical inputs and calculation version. Reference identifiers use the governing owner-issued UUID form; within-document element identities are stable, unique and never reused. All text is Unicode, bounded, inert and safely rendered. Optional fields are marked "?"; lists are ordered unless specified otherwise. Unknown fields, unsupported versions, invalid references, cycles in containment, non-finite numbers and excess bounds are rejected, never truncated silently.

| Model | Canonical fields and invariants |
|---|---|
| Workbook | formatVersion, title (1–200 characters), sheets[1..20]; each Sheet has unique ID, name (1–80, unique case-insensitively), rows[1..10000] and columns[1..256] with stable IDs, optional positive finite size, sparse cells keyed by row/column, optional frozen row/column counts within dimensions. Default one sheet with one row and column; maximum 100,000 populated cells across workbook. |
| Cell | rowId, columnId, kind (text, number, boolean, date, datetime, formula; missing cell is blank), value of the matching type, style?; text ≤10,000 characters, finite binary64 number, boolean, ISO calendar date or UTC datetime, formula as defined below. Style optional: number format (general, integer, decimal 0–10 places, percent, date, datetime), bold/italic, alignment start/centre/end, approved foreground/background colour values; no HTML/CSS strings or executable formatting. |
| Formula | version 1, expression of literals, stable cell/range references, operators and allowed functions, maximum 1,024 tokens, 32 nesting levels and 10,000 referenced cells; canonical reference uses sheet/row/column IDs with absolute/relative copy flags. Display A1 references derive from current ordered dimensions. Range endpoints identify an inclusive current rectangle; deleted endpoint yields REF. |
| Calculation | calculated value (blank, finite number, text, boolean, date/datetime or typed error), cell reference, calculationVersion and source watermark/revision. Results are derived and never accepted as user-supplied authoritative facts. Error tokens DIV0, REF, VALUE, NUM, CYCLE, LIMIT; unsupported grammar is a validation refusal, not executable input. |
| Whiteboard | formatVersion, title (1–200 characters), accessible description (≤10,000), ordered objects[0..5000] in back-to-front order; default empty board. Coordinates in logical units, bounded absolute x/y ≤1,000,000, positive width/height ≤1,000,000; finite rotation normalised to [0,360). |
| Board object | unique ID, kind (text, rectangle, ellipse, line, connector, stroke, media, group), geometry, label/description? ≤10,000 each, style? (approved finite stroke width 0–100, fill/stroke colour, opacity 0–1, font size 8–200, alignment); text value for text; stroke ordered points (x,y within bounds); line/connector endpoints either free points or object ID plus normalised anchor (0–1); media owner-qualified asset ID and nonblank alternative text; group child IDs nonempty, each object in at most one group, no self/ancestor cycle. Total 100,000 stroke points and 10,000 connector endpoints. No external URL fetch, script, arbitrary SVG, embedded executable or unsupported object kind. |

Workbook calculations are general authoring aids, not authoritative accounting or business transactions. Version 1 supports numeric, boolean and quoted text literals, reference and range operands, parentheses, unary plus/minus, arithmetic +, -, *, /, ^, comparison =, !=, <, <=, >, >=, concatenation &, and functions SUM, AVERAGE, MIN, MAX, COUNT, IF, AND, OR, NOT, ABS, ROUND. Precedence highest to lowest: parentheses/function/reference, exponent (right associative), unary, multiply/divide, add/subtract, concatenate, compare; comparisons do not chain. Arithmetic uses deterministic finite IEEE 754 binary64 with negative zero normalised to zero, divide by zero DIV0, non-finite NUM. ROUND uses nearest with ties away from zero, digits integer 0–10. Numeric operations require numbers (blank acts as zero for arithmetic); no implicit text/boolean/date conversion. Aggregates flatten ranges in row/column order, ignore blanks/text/booleans/dates, propagate error operands, COUNT counts numeric values, SUM empty = 0, other numeric aggregates empty = DIV0. IF evaluates only the selected branch; AND/OR/NOT require booleans (short-circuit left-to-right), comparisons require like types, concatenate uses canonical non-locale string representations; mismatches VALUE. No volatile time/random, external workbook links, macros, network, code execution or user-defined functions. Recalculate dependency order after accepted edit; cycles return CYCLE for affected formulas, downstream errors propagate, bounded work 1,000,000 primitive evaluation steps per snapshot (LIMIT on excess, no false value). Validation requires well-formed grammar, but ordinary calculation errors are explicit editable results, not successful numeric facts. Save may retain an explicitly displayed calculation error; publishing must disclose it, not substitute a number. Server calculation determines canonical results.

Stable row/column identities preserve references when reordering, sorting or inserting; sorting moves whole rows as one validated operation, filtering is a transient view only. Copy/fill translates relative references by positional offset, preserves absolute components and yields REF for missing/out-of-bounds targets; cross-sheet references retain sheet identity. Deletion invalidates references to deleted identities; no silent retargeting. Board object deletion requires explicit connector/group cleanup in the same operation; groups move together, preserve member relative geometry, and ungroup without deleting children. Reordering/layering maintains unique object order. Media resolves through Media's existing qualified reference contract; unavailable references are withheld, not replaced by arbitrary URLs. Default accessible presentation includes semantic table headers/labels and a board object description/list; authoring UI preserves these fields.

## 8. Provider compatibility and reconciliation

Contract versions refer to published target facets, not operational certification. All referenced facets are available at their owning sources; actual package versions and real-provider conformance remain future implementation gates.

| Provider / compatibility | Consumed public interface | Absence / constraint |
|---|---|---|
| RichText 1 | [CONTRACT.md](https://github.com/nuxt-layers/rich-text/blob/master/CONTRACT.md): validateRichTextField, validateRichText, readRichText, discoverRichTextFields, validateRichTextTree | Required all modes; no legacy parse fallback |
| ErrorNormalisation 1 | [CONTRACT.md](https://github.com/nuxt-layers/error-normalisation/blob/master/CONTRACT.md): Catalogue, resolveDefinition, normaliseError, sanitiseError, prepareMessageReference | Required; safe failure projection and certainty preserved |
| UI 1 | [CONTRACT.md](https://github.com/nuxt-layers/ui/blob/master/CONTRACT.md): existing primitives, additive UiToolbar, UiRichText | Required target facet; no component-library private imports |
| SemanticPresentationTheme 1 | [Theme Manager CONTRACT.md](https://github.com/nuxt-layers/theme-manager/blob/master/CONTRACT.md): public presentation.css, vocabulary 2; capability.json declares SemanticPresentationTheme 1 | Required semantic theme only; no Theme Management operation, internal provider or management configuration; default theme independent of store |
| PublisherService 2 | [CONTRACT.md](https://github.com/nuxt-layers/publisher/blob/master/CONTRACT.md): PublisherEditorial namespace, editorial-2 client, document definitions, revision, lifecycle, approval, query, collaboration, structured content | Required for managed modes, optional to standalone field; source owns all checks and durable effects; no legacy save bypass |
| Media 1 | [CONTRACT.md](https://github.com/nuxt-layers/media/blob/master/CONTRACT.md): MediaPicker, AttachmentRef, authorised eligibility | Optional; disable reference control but preserve owner constraints |
| Metadata 1 | [CONTRACT.md](https://github.com/nuxt-layers/metadata/blob/master/CONTRACT.md): MetadataService, MetadataTermSelector, selection/assignment | Optional contextual panel; exact owner revision and selection validation; no duplicate assignments |
| SEO 1 | [CONTRACT.md](https://github.com/nuxt-layers/seo/blob/master/CONTRACT.md): source-qualified editorial assignment and preview facet, createSeoEditorialClient | Optional inert contextual panel, no public markup or indexing inference |
| Export 1 | [CONTRACT.md](https://github.com/nuxt-layers/export/blob/master/CONTRACT.md): discover-files, generate-file, source-authorised exact revision generation | Optional owner-mediated export; native JSON/CSV/TSV remain Publisher-owned |

Authentication, Authorisation, Localisation, Search, Clock, Logging and Help remain information-exchange relationships, not direct package/service dependencies. Host-mounted contextual views act under their own authority; Editor accepts eligible source reference/revision and reopens through owner. Publisher independently enforces approval, scope and procedures. The scoped provider contracts do not constitute acceptance of unrelated owner features. The Editor's optional assignment and reference panels do not change a source resource unless the selected owner confirms its own command. Existing published signatures remain available; the additive editorial-2 selector explicitly separates target wire shapes from the legacy Publisher wire contract. No reverse dependency or fallback shortcut. All required design-facing public contract reconciliation for Content Editor is complete; implementation, real-provider acceptance, dependency runtime readiness and any wider owner preparation remain separate gates. Do not enable an unimplemented or incompatible provider.

## 9. Mock and compatibility acceptance

A conformant substitute reproduces field profile and bounds, exact context/epoch, schema-preservation, source-authorised discovery and concealment, lifecycle and version preconditions, current permission/assurance, source receipts, disjoint merge/conflict, duplicate/reordered update handling, checkpoint vs commit, expiry/revocation, unavailable/unknown outcomes, optional feature absence, loss acknowledgements and read-only behaviour. It must be isolated in a test-only composition, never provide production authority or replace owner-side checks. No test-double export claims implementation. Real-provider acceptance requires CE-01–CE-12 below; the present target contract is not evidence of implemented G3/G4 satisfaction. G2 documentation review is separate from implementation evidence. Preserve source schema, identifiers, existing version-1 entry points and error meanings; additive optional features only within a compatible version. Any breaking change requires governed review and a published version transition. Source contracts remain authoritative.

## 10. Implementation acceptance criteria

| ID | Gate and observable outcome |
|---|---|
| CE-01 | G2/G3: independent formatted-field consumer mounts using root contract without Publisher, IAM or storage; every profile and maximum, invalid declaration, paste, undo/redo, safe preview, change/reset/read-only and source-side bypass validation behave as specified. |
| CE-02 | G2/G3/G4: real Publisher type discovery, generated and human-authored types, nested schema, optional/repeated values, unknown schema rejection and round-trip preservation, create/list/filter/page/detail, preview and revision comparison/restore; no duplicate persistence; independently usable Publisher when Editor absent. |
| CE-03 | G3/G4: each lifecycle command and actual source receipt, direct API bypass refusal, expected-version conflict, backlink acknowledgement, exact digest approval, consent/holds, scheduling zone ambiguity and destructive confirmation; no optimistic completion or blind retry. |
| CE-04 | G3/G4: real authorised collaborative provider across all mandatory modes, concurrent convergent disjoint edits, conflicting scalar/object edits, duplicate/reordered updates, checkpoint durability and process restart, reconnect/replay, independent external revision, approval invalidation, expiry/revocation and scope switch; verify last acknowledged checkpoint and documented possible loss beyond it. No synthetic provider satisfies this gate. |
| CE-05 | G3/G4: actual owner-backed spreadsheet and board formats, editing operations, formula/reference semantics and errors, object integrity, accessible alternatives, loss-aware exchange and source-confirmed durable revisions; malformed/executable input refused; no private owner store access. |
| CE-06 | G3/G4: multiple accounts, tenants, personal/group/site/organisation contexts, explicit cross-scope authority, no hidden metadata/presence/preview/late result leakage, step-up and revocation; no browser persistent draft, raw content logs or protected caching. |
| CE-07 | G3/G4: dependency absence per mode, read and mutation failure, unknown outcome reconciliation, stale schema/contract, shutdown and compatible upgrade; error catalogue and approved parameters conform to Error Normalisation, diagnostic intake redacted and non-recursive; owner evidence remains authoritative. |
| CE-08 | G3/G4: measure §2 workload/limits including one beyond each applicable bound, 20 participants/resource and ten resources, queue/backpressure, cancellation and provider delays; no silent loss, unauthorised access or false receipt. |
| CE-09 | G3/G4: all §6 views, keyboard/touch/assistive technology and equivalent authorised journeys, ATAG 2.0 AA and WCAG 2.2 AA, responsive widths, light/dark, manual visual and usability approval, no serious/critical axe findings, semantic safe output and accessible errors. |
| CE-10 | G2/G3/G4: resource contribution and en-GB coverage, approved locale/RTL/fallback/overrides, native help context and permissions; optional Help/Localisation absence; correct source vs interface translation boundary. |
| CE-11 | G2/G4: complete independently consumable root contract, actual compatible provider declarations and one composition operation within ADR-0012 50-line ceiling for selected presentation, measured including adapters; selected optional panels use only public contracts, no cycles, headless Publisher and independent field mode remain functional. |
| CE-12 | G2/G4: source-owned checkpoint/revision resources, scoped infrastructure, restart/recovery and owner-defined retention/erasure, actual authorised security/audit outcomes; no independent Editor business schema, durable outbox, Scheduler, index or cache. |

G1 requires owner acceptance of the conceptual record and its reciprocal Publisher design; later gates require actual implementation and real-provider evidence. The design does not certify existing implementation or waive any approved first-release requirement.
