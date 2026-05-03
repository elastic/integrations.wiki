This page compiles common comments made during reviews of Fleet packages,
providing a single reference point for detailed explanations through shorthand
references. It is a list of frequent issues rather than a comprehensive
development guide.

**Table of Contents**

- Manifests
  - [Don't use the latest package spec version](#dont-use-the-latest-package-spec-version)
  - [Variable shadowing is not allowed](#variable-shadowing-is-not-allowed)
  - [Avoid YAML key names containing dots](#avoid-yaml-key-names-containing-dots)
  - [Ensure `dynamic_dataset` and `dynamic_namespace` are set when using `routing_rules`](#ensure-dynamic_dataset-and-dynamic_namespace-are-set-when-using-routing_rules)
- Ingest Pipelines
  - [Unnecessary null-safe ctx dereference](#unnecessary-null-safe-ctx-dereference)
  - [Convert processors for IP type must have a side effect](#convert-processors-for-ip-type-must-have-a-side-effect)
  - [Grok patterns should be anchored](#grok-patterns-should-be-anchored)
  - [related.ip is populated when any other ECS ip fields are used](#relatedip-is-populated-when-any-other-ecs-ip-fields-are-used)
  - [Pipeline on_failure handler must set event.kind: pipeline_error](#pipeline-on_failure-handler-must-set-eventkind-pipeline_error)
  - [Pipeline on_failure handler must preserve original event](#pipeline-on_failure-handler-must-preserve-original-event)
  - [Pipeline on_failure handler must set error.message](#pipeline-on_failure-handler-must-set-errormessage)
  - [Script processors should have a tag and description](#script-processors-should-have-a-tag-and-description)
  - [Case-insensitive string comparison should use equalsIgnoreCase](#case-insensitive-string-comparison-should-use-equalsignorecase)
  - [Use a terminate processor with inputs that produce failure events](#use-a-terminate-processor-with-inputs-that-produce-failure-events)
  - [CEL input data streams send all numbers as double](#cel-input-data-streams-send-all-numbers-as-double)
  - [GeoIP processors must have an if condition](#geoip-processors-must-have-an-if-condition)
- Field Definitions
  - [Defining an ECS field without using an external definition](#defining-an-ecs-field-without-using-an-external-definition)
  - [Field names must not contain asterisks](#field-names-must-not-contain-asterisks)
  - [Non-ECS root fields must be namespaced by the package name](#non-ecs-root-fields-must-be-namespaced-by-the-package-name)
  - [Optimizing Indices Using Constant Keyword Fields](#optimizing-indices-using-constant-keyword-fields)
- Transforms
  - [Increment transform version on changes](#increment-transform-version-on-changes)
- Agent Config Templates
  - [Variables referenced in Handlebars must be declared in manifests](#variables-referenced-in-handlebars-must-be-declared-in-manifests)
  - [Request trace logging must be safely configured if used](#request-trace-logging-must-be-safely-configured-if-used)
  - [Request trace logging should be configured at the data stream level](#request-trace-logging-should-be-configured-at-the-data-stream-level)
  - [CEL / httpjson: cursor updates require a published event](#cel-httpjson-cursor-updates-require-a-published-event)
  - [CEL: returned state requirements](#cel-returned-state-requirements)
  - [CEL: secrets should use `secret_state` if available for the stack version](#cel-secrets-should-use-secret_state-if-available-for-the-stack-version)
  - [CEL: `redact` must be configured](#cel-redact-must-be-configured)
- Changelog Entries
  - [Versioning changes](#versioning-changes)
  - [Use of `bugfix`/`enhancement`/`breaking-change`](#use-of-bugfixenhancementbreaking-change)
- Documentation
  - [Markdown tables must have a blank line before them](#markdown-tables-must-have-a-blank-line-before-them)
- Git
  - [Commit messages](#commit-messages)

## Manifests

### Don't use the latest package spec version

Use the minimum spec version (`format_version`) that supports all the features needed by the package, because the latest version may not be supported, even by recent or upcoming releases.

See [Guidelines for the format version to use in a package](https://github.com/elastic/elastic-package/blob/main/docs/howto/format_version.md#what-format-version-to-choose-for-a-package) for more information.

### Variable shadowing is not allowed

Variables may be declared in several places within a Fleet package (package,
policy template, input, data_stream). You must not declare a variable with the
same name as a variable in an outer scope.

See [elastic/package-spec#421](https://github.com/elastic/package-spec/issues/421)
for more information.

### Avoid YAML key names containing dots

Always use the proper YAML dictionary representation and avoid non-standard
shortcut key names that employ dots to denote nested structures.

Correct ✅
```yaml
elasticsearch:
  dynamic_dataset: false
```

Incorrect ❌
```yaml
elasticsearch.dynamic_dataset: true
```

See [https://github.com/elastic/package-spec/issues/538](https://github.com/elastic/package-spec/issues/538).

### Ensure `dynamic_dataset` and `dynamic_namespace` are set when using `routing_rules`

When re-routing using `routing_rules.yml`, the source data stream's 
`manifest.yml` must contain following configuration:

```yaml
elasticsearch:
  dynamic_dataset: true
  dynamic_namespace: true
```

Without this, the Elastic Agent will not have permissions to write into the 
target data stream and the indexing operation will fail with following error:

```
"Cannot index event 'REDACTED' (status=403): {\"type\":\"security_exception\",\"reason\":\"action [indices:data/write/bulk[s]] is unauthorized for API key id [REDACTED] of user [elastic/fleet-server] on indices [REROUTE_TARGET], this action is granted by the index privileges [create_doc,create,delete,index,write,all]\"}, dropping event!"
```

See [elastic/package-spec#327](https://github.com/elastic/package-spec/pull/327) for more information.

## Ingest Pipelines

### Unnecessary null-safe ctx dereference

Within Ingest Pipelines, the `ctx` value is always accessible where Painless is
accepted. Instead of writing `ctx?`, directly access `ctx` without the null-safe
operator.

This applies to `if` conditions on all processors and `script` processors using
the Painless language.

### Convert processors for IP type must have a side effect

When using the [`convert`][es_convert_processor] processor with `type: ip`, the
processor will not make any changes to the field; it only validates whether the
value is a valid IP address. Therefore, some action must result from that
validation in order for the processor to have an effect.

Valid uses of `convert` with `type: ip` include:

- Conditionally copying a valid IP to a `target_field`. Using `ignore_failure`
  is valid in this case, assuming the source field is either not mapped as an IP
  or is later removed from the pipeline.
- Validating a source field and handling failures by using an `on_failure`
  handler to delete or rename the source field.

### Grok patterns should be anchored

Grok patterns should include anchors. Anchors pin regular expressions to
specific positions in the string. By adding start (^) and end ($) anchors to our
grok expressions, we ensure that matches occur only against the entire string
from beginning to end.

This is especially important because if anchors are missing and the regex engine
fails to match the entire string, it may attempt to find partial matches within
substrings of the input. This can lead to performance degradation.

### related.ip is populated when any other ECS ip fields are used

The ECS [`related.ip`][ecs_related_ip] field should be populated with an array
of all the associated IP addresses contained in the document.

### Pipeline on_failure handler must set event.kind: pipeline\_error

When an ingest pipeline fails due to an unhandled error the ECS `event.kind`
field should be set to `pipeline_error`. This makes it clear that the pipeline
failed in some way.

### Pipeline on_failure handler must preserve original event

When an ingest pipeline fails, the `preserve_original_event` tag should be
appended to the `tags` field. This tag triggers the retention of the
`event.original` field, which contains the raw event data before processing.
This preserved data is essential for troubleshooting and debugging pipeline
failures, as it allows you to see exactly what input caused the failure.

Without this tag, the `event.original` field may be removed during processing,
making it difficult or impossible to diagnose what went wrong.

### Pipeline on_failure handler must set error.message

When an ingest pipeline fails due to an unhandled error the ECS `error.message`
field should be set to a value that includes the error and any additional
context.

This is the recommended format for the on_failure handler:

```yaml
on_failure:
  - set:
      field: event.kind
      value: pipeline_error
  - append:
      field: tags
      value: preserve_original_event
      allow_duplicates: false
  - append:
      field: error.message
      value: >-
        Processor '{{{ _ingest.on_failure_processor_type }}}'
        {{#_ingest.on_failure_processor_tag}}with tag '{{{ _ingest.on_failure_processor_tag }}}'
        {{/_ingest.on_failure_processor_tag}}failed with message '{{{ _ingest.on_failure_message }}}'
```

### Script processors should have a tag and description

The `description` field documents what the script does which helps other
developers, and it is displayed in the Ingest Pipeline editor in Kibana. The
`tag` field is included in the error message metadata and ingest node stats to
help distinguish it from other processors.

### Case-insensitive string comparison should use equalsIgnoreCase

Instead of using a `x.toLowerCase()` comparison against a lowercase comparand,
use `x.equalsIgnoreCase(y)`. When `x` is the result of a null-safe access chain,
the expression should be compared to `true` to ensure that the final expression
is a boolean. The second form does not allocate a new string and will not fail
to correctly compare strings under case folding, although this latter issue is
likely to be rare in nearly all cases where we use this.

```yaml
if: ctx.field?.equalsIgnoreCase('value') == true
```

```yaml
if: ctx.field.equalsIgnoreCase('value')
```

### Use a terminate processor with inputs that produce failure events

When an input sends a document that represents a collection error as opposed to
event data, then the pipeline should skip processing that expects to operate on
event data. This prevents those steps from introducing new errors that detract
from (or override) the input collection error.

A [`terminate`][es_terminate_processor] processor that is conditional on an
error object from the input should be inserted early in the ingest pipeline.
When this processor executes, then the processing within the current pipeline
will terminate.

The `terminate` processor was introduced in Elasticsearch 8.16.0.

```yaml
  - terminate:
      tag: data_collection_error
      if: ctx.error?.message != null && ctx.message == null && ctx.event?.original == null
```

### CEL input data streams send all numbers as `double`

The CEL input transmits numbers as `float64` within event objects, which are
then serialized and sent to Elasticsearch. Depending on the publication
mechanism, these numbers may be treated as doubles in Elasticsearch.
Specifically, when published via the disk queue, they remain doubles
irrespective of their size. However, when published through the memory queue,
only values with magnitude ≥1e6 are converted to doubles.

When a number is intended to be treated as an integer, it's advisable to convert
them to strings within the CEL program or use a `script` processor in the ingest
pipeline. This prevents Elasticsearch from rendering them in scientific
notation, which occurs for numbers with magnitudes ≥1e7.

To maintain precision, numbers exceeding 0x1p53 should be converted to strings
within the CEL program. For integers, this means the safe range is
[-(2<sup>53</sup> - 1), 2<sup>53</sup> - 1]. This avoids loss of precision
during serialization and deserialization processes.

### GeoIP processors must have an `if` condition

Every `geoip` processor must include an `if` condition that checks whether the
source field exists before executing. Do not rely on `ignore_missing: true` as a
substitute — even with `ignore_missing` set, the processor is still invoked and
performs a [database validity check][es_geoip_processor_code] that traverses
cluster state metadata on every call.

With an `if` condition that evaluates to false, the `ConditionalProcessor` skips
the inner processor entirely — no field resolution and no database validity
check.

The overhead of skipping the `if` check is significant at scale. In a large
deployment processing over 100 billion events/day, `geoip` processors without
`if` conditions accounted for ~60% of total ingest pipeline CPU cost, with ~95%
of invocations being wasted on documents that lacked the relevant IP field.

Correct ✅
```yaml
  - geoip:
      tag: geoip_source_ip_into_source_geo
      if: ctx.source?.ip != null
      field: source.ip
      target_field: source.geo
```

Incorrect ❌
```yaml
  - geoip:
      tag: geoip_source_ip_into_source_geo
      field: source.ip
      target_field: source.geo
      ignore_missing: true
```

See [elastic/integrations#17581](https://github.com/elastic/integrations/issues/17581)
for more information.

## Field Definitions

### Defining an ECS field without using an external definition

ECS fields should be defined by referencing the external ECS definition. If you
declare a field name that exists in ECS you must use the `external: ecs` option.

You may override properties of the ECS definition assuming the field type
remains in a compatible field family.

```yaml
- name: event.dataset
  external: ecs
  type: constant_keyword
  value: uav.adsb
```

### Field names must not contain asterisks

Defining a field name that contains asterisks results in literal field names in
the mapping for `*`. It is not the correct way to define dynamic Elasticsearch
`path_match` mapping rules. It is not expected that field names contain literal
asterisks, therefore, it is always an error to declare one.

See the [`object_type`][package_spec_object_type] fields in elastic/package-spec
for details on how to correctly define dynamic fields.

### Non-ECS root fields must be namespaced by the package name

Any root fields defined in the package that are not part of ECS must be
namespaced by the package name. That is, they must be prefixed with the package
name followed by a dot (`.`).

The purpose of this guidance is to prevent field type conflicts between
packages. Two packages should not declare the same field with different types.
This practice gives each package a namespace over which it has exclusive control
and eliminates data view conflicts.

### Optimizing Indices Using Constant Keyword Fields

A [`constant_keyword`][es_constant_keyword_type] field is a specialized
`keyword` type in Elasticsearch where all documents in the index share the same
value. This data type offers benefits in terms of storage efficiency and query
optimization. However, there's a crucial caveat: once the constant value is set
by the first ingested document, all subsequent documents must either have the
same value or omit the field entirely; otherwise, ingestion will fail.

To avoid issues and optimize storage when using `constant_keyword`, follow these
best practices:

1. Define the constant value for the field within your index mappings.
2. Exclude the field from `_source`. Ensure that the document does not include
   the field, preventing the value from being stored in `_source`.

**Example Field Definition:**

```yaml
# fields/ecs.yml
- name: observer.vendor
  external: ecs
  type: constant_keyword
  value: Elastic
```

If the data shipper (e.g. Elastic Agent) sends the field, add a step to remove
it in the ingest pipeline:

```yaml
# ingest_pipeline/default.yml
- remove:
    field: observer.vendor
    ignore_missing: true
```

**Commonly defined constant keyword fields:**

- `event.dataset`
- `event.module`
- `threat.feed.name`
- `threat.feed.dashboard_id`
- `observer.product`
- `observer.type`
- `observer.vendor`
- `cloud.provider`

**Special considerations for Elasticsearch Transforms:**

1. **Transforms and multiple data streams**: If your transform consumes data
   from multiple data streams, avoid using `constant_keyword` in the transform's
   mappings if it results in documents with varying values being merged into the
   destination index. For instance, use a `keyword` type instead of
   `constant_keyword` for fields like `data_stream.dataset`.
2. **Field visibility in transforms**: If the source index declares a field as
   `constant_keyword` but does not include it in `_source`, the transform will
   not see the field.

## Transforms

### Increment transform version on changes

Any change to the `transform.yml` file requires you to bump
`_meta.fleet_transform_version` otherwise existing installations of the
transform will not be updated.

A change to a transform’s field mappings requires "version" bumps for the
destination index and the transform.

## Agent Config Templates

### Variables referenced in Handlebars must be declared in manifests

Check that any variable referenced in the Handlebars template is declared in the
package's manifest. Any undeclared variable is definitely an error.

### Request trace logging must be safely configured if used

When using inputs that allow request trace logging, and it is added as a feature,
the configuration must be made as safe as possible for the supported stack
version. Inputs that support request trace logging are CEL, HTTP JSON, HTTP
Endpoint, and the Jamf and Okta Entity Analytics providers.

Two forms of the feature enablement exist; for stacks before v8.15, and for
stacks after this version (`<input>` is a placeholder for the input that is used
in the package).

**Before v8.15.x:**

Agent template file:
```
{{#if enable_request_tracer}}
… .tracer.filename: "../../logs/<input>/http-request-trace-*.ndjson"
… .tracer.maxbackups: 5
{{/if}}
```

Manifest file:
```
- name: enable_request_tracer
  type: bool
  title: Enable request tracing
  multi: false
  required: false
  show_user: false
```

**From v8.15.x onward:**

Agent template file:

```
… .tracer:
enabled: {{enable_request_tracer}}
filename: "../../logs/<input>/http-request-trace-*.ndjson"
maxbackups: 5
```

Manifest file:

```yaml
- name: enable_request_tracer
  type: bool
  title: Enable request tracing
  default: false ← NOTE THIS IS REQUIRED
  multi: false
  required: false
  show_user: false
```

### Request trace logging should be configured at the data stream level

When adding a new data stream, or adding request tracing to an existing data
stream, the manifest configuration variable should be placed at the data stream
level if it does not already exist at the input level. Placing the configuration
at the input level increases the load on other agent policies and adds
unnecessary logging of unrelated data streams, increasing risk of secret leakage
and file system load.

### CEL / httpjson: cursor updates require a published event

When using the CEL or HTTPJSON input, cursor updates are not automatically.

When cursor updates are required and either CEL or HTTPJSON are being used as
the input, at least one (potentially dummy) event must be published since cursor
updates only happen when events are published. This may entail that
`response.split.ignore_empty_value` be set to false even when no useful event is
received.

The dummy event can be discarded by using a Beats `drop_event` processor to
prevent publishing it to Elasticsearch.

### CEL: returned state requirements

When using the CEL input, the final returned evaluation state must be usable by
the next interval's evaluation. This means that all fields that are required
for program evaluation must be included in the final state when it is returned,
including in cases where the evaluation returns an error message under the
control of the CEL program — runtime errors that are not under the control of
the CEL program do not need to do this since the input exits under these
conditions.

While it is possible to explicitly set all necessary fields in all return paths,
this may lead to longer programs, and also increases the risk of failure to
update all necessary code paths in future code changes.

The simplest approach to achieve this requirement is to wrap the entire program
with a call to `state.with`. This will guarantee that all of the fields that are
in the input state will be returned in the result and any changed fields will be
updated. In most cases this is the recommended approach, but in some cases it
may be more appropriate to use a more localized `state.with` call, or to
explicitly set fields.

```
program: |-
  state.with(
    <rest of program>
  )
```

### CEL: secrets should use `secret_state` if available for the stack version

When a CEL data stream needs access to secrets — API keys, tokens, or other credentials that are not covered by the input's `auth` configuration — declare them in `secret_state` rather than `state`. Values in `secret_state` are stored encrypted by Fleet (when the manifest variable sets `secret: true`) and are placed at `state.secret` at runtime. The input rejects any configuration where the top-level `state` contains a `secret` key, so the two mechanisms cannot collide.

`state.secret` is unconditionally added to the debug-log redaction list, so secrets placed there are automatically masked without any `redact` configuration. CEL programs that derive transient secrets at runtime (session tokens, etc.) should stash them under `state.secret` for the same reason.

Because secrets must survive between evaluation loops, the program must include `state.secret` in its return value. Using a top-level `state.with(…)` (as recommended in [CEL: returned state requirements](#cel-returned-state-requirements)) handles this automatically.

**Manifest variable example:**

```yaml
- name: api_key
  type: password
  title: API Key
  secret: true
  required: true
```

**Agent template example:**

```yaml
secret_state:
  api_key: {{api_key}}
```

**CEL program usage:**

```
state.secret.api_key    # available in the program
```

> **Availability:** Elastic Agent v8.19.14+, v9.2.8+, v9.3.3+, v9.4.0+.
> Packages targeting older stacks must fall back to `state` and an explicit `redact` entry.

### CEL: `redact` must be configured

Every CEL data stream should include a `redact` block in the agent template. At debug log level the input logs the full `state` object before and after evaluation, which will expose any secrets held in state. Without a `redact` configuration the input emits a warning on each run.

If all secrets are under `state.secret` (via `secret_state`) and no other sensitive fields exist in state, an empty field list silences the warning:

```yaml
redact:
  fields: ~
```

If the program holds sensitive values outside `state.secret` (for example, credentials passed via `state` on older stacks), list them explicitly:

```yaml
redact:
  fields:
    - client_secret
    - access_token
    - client_token
```

Fields under the `auth` configuration are never exposed to `state` and do not need to be redacted.

> **Availability:** Elastic Agent v8.7.0+. All stacks that support the CEL input in practice have this feature.

## Changelog Entries

### Versioning Changes

Changelog entries include a version. We use Semver for package versioning
(vMAJOR.MINOR.PATCH). This means that bugfixes bump patch and enhancements bump
minor. Breaking changes bump major, unless the version is v0.MINOR.PATCH in
which case the major remains at v0. The size of the change is not relevant.

### Use of `bugfix`/`enhancement`/`breaking-change`

Changelog entries must include a set of changes each of which must include
a description, a type and a link to the PR that made the change.

The type of a change can be `bugfix`, `enhancement` or `breaking-change`. In
cases where a change is a breaking change, both `breaking-change` _and_ one of
`bugfix` or `enhancement` should be included. The description for the `bugfix`
or `enhancement` should explain the improvement and the description for the
`breaking-change` should explain how the change breaks users.

```
- version: "2.0.0"
  changes:
    - description: Fix CPU overheating when spacebar is held down.
      type: bugfix
      link: https://github.com/elastic/integrations/pull/1
    - description: CPU temperature rise cannot be configured to signify control with spacebar held down.
      type: breaking-change
      link: https://github.com/elastic/integrations/pull/1
```

## Documentation

### Markdown tables must have a blank line before them

Markdown tables require a blank line immediately before the table header row. Without this blank line, the table will not render correctly and will appear as malformed text.

This applies to all markdown files in the package, including README templates in `_dev/build/docs/`.

Correct ✅
```markdown
The following table describes the available options:

| Option | Description |
|--------|-------------|
| foo    | Does foo    |
| bar    | Does bar    |
```

Incorrect ❌
```markdown
The following table describes the available options:
| Option | Description |
|--------|-------------|
| foo    | Does foo    |
| bar    | Does bar    |
```

See [this issue][doc_markdown_table] on how it actually renders incorrectly without blank line.


## Git

### Commit messages

Commit messages must be included in the PR description and must be manually
applied when squashing and merging the pull request.

A commit message should provide a concise and informative description of the
change, explaining why it was necessary and what it does. If necessary, expand
on the short description to include details such as: "what was not working and
what was done to fix it," "why the feature was needed," and "if the feature is
not obvious, a brief description of it and perhaps briefly how it works."

When tests are added, the provenance of the test cases should be included in the
commit message, either a link to the on-line source or a reasonable description
of how/why to reconstruct the test input.

See r’s [comment on the value of commit messages](https://groups.google.com/g/golang-dev/c/s07ZUR8ZDHo/m/i-rIsknbAwAJ).

[ecs_related_ip]: https://www.elastic.co/docs/reference/ecs/ecs-related#field-related-ip
[es_constant_keyword_type]: https://www.elastic.co/docs/reference/elasticsearch/mapping-reference/keyword#constant-keyword-field-type
[es_convert_processor]: https://www.elastic.co/docs/reference/enrich-processor/convert-processor
[es_terminate_processor]: https://www.elastic.co/docs/reference/enrich-processor/terminate-processor
[es_geoip_processor_code]: https://github.com/elastic/elasticsearch/blob/efff6e27dc2f21acc877ba23ed5d0bc4e7f05a9b/modules/ingest-geoip/src/main/java/org/elasticsearch/ingest/geoip/GeoIpProcessor.java#L103
[package_spec_object_type]: https://github.com/elastic/package-spec/blob/1cc4c47ba53bc1cd3d7385988d582b9ef21a2e49/spec/integration/data_stream/fields/fields.spec.yml#L332-L374
[doc_markdown_table]: https://github.com/elastic/integrations/issues/17796
