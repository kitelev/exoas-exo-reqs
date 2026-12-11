---
exo__Asset_uid: fec5d5b6-8496-4f2a-9ef0-ecf4da75bba6
exo__Asset_createdAt: 2026-12-12T01:04:03
exo__Asset_updatedAt: 2026-12-12T02:02:19
exo__Instance_class:
  - "[[8c5af681-3413-4219-8636-0ac229d1b253]]"
exo__Asset_createdBy: "[[b06d1ad4-6327-465d-9d6d-379d06f214d4]]"
exo__Asset_label: "req(exo): CLI card — every command button carries the fields of its input form, read from the command's own grounding schema"
aliases:
  - "req(exo): CLI card — every command button carries the fields of its input form, read from the command's own grounding schema"
exo__Asset_isDefinedBy: "[[a64ca05b-ed45-4fbc-a8a9-54f9cfcf895c]]"
req__Requirement_status: "[[fccf8fa4-8004-41ee-9102-595a588e9be7]]"
req__Requirement_priority: "[[2c58b8ec-8a68-463b-a694-dfe6afeb861b]]"
req__Requirement_section: "[[702bc34f-ebeb-4665-98c6-c673508afd99]]"
req__Requirement_shortName: Asset card command input fields
req__Requirement_covers: "packages/cli — the command card: the field inputFields on every command button (name, type, label, required, defaultValue, targetClassUid) read from the exocmd__Grounding_inputSchema of the command's own grounding, not from composite steps; needsInput equals a non-empty inputFields; an entry in packages/cli/README.md (RFC 40ada8af, slice 3)"
req__Requirement_bindingClass: "[[f8841786-64c2-42a9-8b45-2d33fd6be87c]]"
req__Requirement_approvedAt: 2026-12-12T01:06:28
req__Requirement_implementedBy:
  - "PR #4738 (card inputFields, v17.56.0)"
req__Requirement_activatedAt: 2026-12-12T02:01:36
---
# req(exo): CLI card — every command button carries the fields of its input form, read from the command's own grounding schema

## Context

RFC `40ada8af` (v2), slice 3 ("Own input text"); extends requirement `5a88440e` (the `card` command). A button of `card --json` already says `needsInput: true` when the command opens an input form before running, but not what the form asks for. A client that runs the command through `apply <command> --input '{…}'` therefore cannot build its own prompt: it does not know the keys `--input` expects, which of them are required, their titles, their types or their static prefills. This requirement adds those fields to every button, so one `card` call is enough to prompt for the input and then call `apply`.

**One named source (the decision of this requirement).** The fields come from the `exocmd__Grounding_inputSchema` of the grounding the command references directly (`exocmd__Command_grounding`), as projected by the command resolver — not from the steps of a composite grounding. Reasons:

1. It is exactly the schema the plugin's input form opens before running the command (the command execution flow reads the schema of the command's own grounding), so the CLI card and the asset page ask for the same fields (UI/CLI parity, #3417).
2. `needsInput` (requirement `5a88440e` item 7) is already defined on the same schema, so `needsInput` is true exactly when the field list is non-empty — by construction, with no second rule to keep in step.
3. In the command assets shipped in `exoas-exocmd` and at the time of writing, every declared input schema sits on a command's own grounding; no composite step declares one.

The steps of a composite grounding stay outside the list: `apply`'s pre-flight (requirement `656bd2d9`) still checks a schema declared on a step and refuses a call that misses a required key — see Known limits.

## Requirement

1. Every button of `card --json` — in `buttons.groups[].buttons` and in `buttons.hidden` — has the field `inputFields`: an array with one element per property of the input schema of the command's own grounding, in the order the schema declares them (an integer-like key is the exception — see Known limits). Without a declared schema, with a schema whose `properties` is empty or missing, or with a schema that is not valid JSON, `inputFields` is an empty array.
2. An element of `inputFields`:

```json
{ "name": "…", "type": "text", "label": "…", "required": true, "defaultValue": null, "targetClassUid": null }
```

   - `name` — the property key of the schema; it is the key `apply --input` expects for this field;
   - `type` — the form field type as the resolver projects it for the plugin form: `text` for `"type": "string"`, `assetRef` for `"type": "string"` with `"format": "asset-reference"`, otherwise the declared `type` as written (for example `integer`, `date`, `assetRef`; a `format` on a non-string type changes nothing); `null` when the property declares no `type` or a `type` that is not a string;
   - `label` — the property's `title` when it is a string, otherwise `name`;
   - `required` — `true` exactly when the schema's `required` array lists `name`;
   - `defaultValue` — the property's static prefill as text (`defaultValue`, otherwise `default`), `null` when it declares none or `null`;
   - `targetClassUid` — the property's `targetClassUid` (the class whose instances a reference picker offers) when it is a string, otherwise `null`.
   No other key of the schema property (for example `enum`, `description`) appears in the element.
3. `needsInput` (requirement `5a88440e` item 7) is `true` exactly when `inputFields` is non-empty.
4. The fields of a composite grounding's steps are not listed: a command whose own grounding declares no schema has `inputFields` `[]` and `needsInput` `false`, even when a step declares one.
5. Without `--json`, the text output names the fields of each button that needs input, visible or hidden; its exact form is not fixed by this requirement.
6. Everything else in the `card` document is unchanged: the output of a button without input differs from before only by `"inputFields": []`, and `resolve-buttons --json` is byte-identical to before.
7. `packages/cli/README.md` describes `inputFields`.

## Non-goals

- Ready-made value options for a field — a separate ontology RFC.
- The fields the plugin adds to the form at click time beyond the declared schema (see Known limits).
- Running the command — that is `apply`.
- Changing the plugin or `apply`.

## Known limits

- A schema declared only on a step of a composite grounding is not listed (item 4); `apply` refuses a call that misses a required key declared there (requirement `656bd2d9`), so a client learns of it from the refusal.
- The fields are the resolver's projection of the schema, shared with the plugin's input form, and inherit its limits: properties are taken in `Object.entries` order, so an integer-like key (`"1"`, `"2024"`) comes before the others; a `default` that is an object or an array becomes JavaScript's text of it (`[object Object]`, `1,2`); a property whose value is not an object (for example `null`) makes the whole schema unreadable — no fields and `needsInput` `false`. A `properties` that is a string yields one field per character; a property that declares `defaultValue: null` next to a `default` has no prefill (the declared `defaultValue` wins, even when it is `null`).
- At click time the plugin can extend the form beyond the declared schema: a date prefill of `label` for a `create_instance` grounding with `exocmd__Grounding_prefillLabelWithDate`, and the class's required properties for the host-as-class "Create Instance" grounding. `inputFields` lists the declared schema only.

## Gherkin

```gherkin
Feature: the input fields of a command button in the asset card

  Background:
    Given a test vault with classes, property definitions and commands
      And a task asset that shows a command whose grounding declares an input schema with fields of every projected kind
      And the task shows a command whose grounding declares an empty input schema
      And the task shows a command whose composite grounding declares no schema while one of its steps does
      And the task hides by precondition a command whose grounding declares an input schema

  Scenario: the fields of a command's own input schema
    When the user runs card with the task path and --json
    Then the button of the command with the schema has inputFields in schema order
      And each field has name, type, label, required, defaultValue and targetClassUid as the schema declares them
      And a string with format asset-reference has type assetRef and its targetClassUid
      And a property without a title has its name as label
      And a property without a type has type null
      And needsInput is true

  Scenario: no fields without a declared schema
    When the user runs card with the task path and --json
    Then the button of the command with the empty schema has inputFields [] and needsInput false
      And every button without a schema has inputFields [] and needsInput false

  Scenario: the steps of a composite grounding are not read
    When the user runs card with the task path and --json
    Then the button of the composite command has inputFields [] and needsInput false

  Scenario: hidden buttons carry their fields
    When the user runs card with the task path, --json and --show-hidden
    Then the hidden button has the inputFields of its command's schema

  Scenario: resolve-buttons is unchanged
    When the user runs resolve-buttons with --json --show-hidden on the task
    Then its output is byte-identical to the output before this requirement
```

## Acceptance axes

- **I1.** The `inputFields` of every task button (visible and hidden) are compared with an expectation written by hand from the fixture's schemas, not with the output of the same function — as a whole and attribute by attribute (required, defaultValue, targetClassUid, type, label, order, the six keys), so each mutant reddens its own attribute axis. Must go red on mutants "required always false", "defaultValue always null", "targetClassUid always null", "label always the name", "type always text", "fields in reverse order", "read the fields over the composite tree".
- **I2.** `needsInput` equals "`inputFields` is non-empty" on every button; the mutant "needsInput true whenever a schema is declared" (the empty schema) turns it red.
- **I3.** `resolve-buttons --json --show-hidden` on the task equals a hand-written expectation (no `inputFields`); the card's whole task document of requirement `5a88440e` axis A1 is extended only by `inputFields`. No mutant of `card` can reach `resolve-buttons`: its byte identity holds because this change does not touch `resolve-buttons` or the core button set.
- **I4.** The text output names the fields of a visible and of a hidden button that needs input; the mutants "visible line without field names" and "hidden line without field names" turn it red.

## Approval

Approved 2026-12-12 by the orchestrating session of the RFC `40ada8af` delivery, under the founder's standing mandate for this RFC (not by the founder in person; `approvedBy` is left empty on purpose).
