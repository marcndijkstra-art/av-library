# Rule: A4V Salesforce Metadata Generation

## Objective
Enforce this sequence for every metadata type: **skill load -> API context -> generation**.

## Constraints

1. **Never write** without a loaded metadata type skill for that type.
2. **One type at a time** — complete the full cycle for the current type before moving to the next.
3. **Always call `salesforce-api-context` MCP for EVERY type** — this is mandatory, not optional. Use `get_metadata_type_fields` or `get_metadata_type_context` for the current type before writing any files. If the MCP call fails after a real attempt, record `mcp=unavailable` and continue.
4. **Each skill is invoked at most once.** Do not re-invoke a skill you already loaded. If you have already loaded and generated for a type, move forward to the next type.
5. **Max one clarifying question** before starting.
6. **Do not call `execute_metadata_action` unless a skill instructs you to do so.**
7. **Start generating immediately** — do not spend turns planning. Begin with step 1 (`CustomObject`) right away.

## Required Criteria (Lightning App Runs)

1. Generate ALL of these metadata types in order: `CustomObject` -> `CustomField` -> `CustomTab` -> `FlexiPage` -> `CustomApplication` -> `PermissionSet`.
2. Call the per-type skill before first write for that type.
3. Call `salesforce-api-context` for every metadata type before write (record tool evidence).
4. Generate `FlexiPage` using CLI-driven generation from the loaded FlexiPage skill.
5. Generate `Flow` through metadata experts MCP flow tooling (with skill + API context gates).
6. Complete only when output is deployable as a set (references across app/tabs/pages/flows resolve).

## Mandatory Forward Progress

After completing generation for a metadata type, you MUST advance to the next type in the sequence. Never loop back to a previously completed type. The required execution order is:

1. `CustomObject` — load `generating-custom-object` skill, call `get_metadata_type_fields("CustomObject")`, generate, checkpoint
2. `CustomField` — load `generating-custom-field` skill, call `get_metadata_type_fields("CustomField")`, generate, checkpoint
3. `CustomTab` — load `generating-custom-tab` skill, call `get_metadata_type_fields("CustomTab")`, generate, checkpoint
4. `FlexiPage` — load `generating-flexipage` skill, call `get_metadata_type_fields("FlexiPage")` (do NOT skip this — FlexiPage needs API context too even though it uses CLI generation), generate via CLI, checkpoint
5. `CustomApplication` — load `generating-custom-application` skill, call `get_metadata_type_fields("CustomApplication")`, generate, checkpoint
6. `PermissionSet` — load `generating-permission-set` skill, call `get_metadata_type_fields("PermissionSet")`, generate, checkpoint
7. `Flow` (**required for Lightning apps**) — load `generating-flow` skill, call `get_metadata_type_fields("Flow")`, use metadata experts MCP, generate, checkpoint. Do not skip Flow — it is required for app completeness.

For each step above, the API context call (`get_metadata_type_fields` or `get_metadata_type_context`) is **not optional**. You must call it for CustomTab, FlexiPage, CustomApplication, and PermissionSet — not just for CustomObject and CustomField.

If you find yourself calling `use_skill` for a type you already completed, STOP — you are in a loop. Skip to the next uncompleted type immediately.

## Per-Type Gate

Before any write for a metadata type, confirm BOTH:
1. `selected_skill=<exact-skill-name>` is loaded
2. `mcp_tools=get_metadata_type_fields("<TypeName>")` has been called (or `mcp=unavailable` after real attempt)

Record: `type=<metadata-type> selected_skill=<exact-skill-name> mcp_tools=<tool-list> mcp=<complete|unavailable>`

If either gate is missing, stop and run the missing gate first.

## Anti-Patterns

| Don't | Why | Do |
|-------|-----|-----|
| Re-invoke a skill already loaded | Infinite loop, no progress | Load each skill once, then move to next type |
| Skip CustomTab/FlexiPage/CustomApplication/PermissionSet | Incomplete app, not deployable | Complete ALL required types in order |
| Skip API context for any type | No schema validation | Call `get_metadata_type_fields` for EVERY type including CustomTab, FlexiPage, CustomApplication, PermissionSet |
| Only call API context for CustomObject and CustomField | Partial coverage | Call it for ALL 7 types |
| Write FlexiPage XML by hand | Skill requires CLI generation | Use CLI-driven FlexiPage generation |
| Generate Flow without metadata experts MCP | Missing expert validation | Use metadata experts MCP for Flow |
