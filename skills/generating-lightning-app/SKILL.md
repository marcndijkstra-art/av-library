---
name: generating-lightning-app
description: Build complete Salesforce Lightning Experience applications from natural language descriptions. Use this skill when a user requests a "complete app", "Lightning app", "business solution", "management system", or describes a scenario requiring multiple interconnected Salesforce components (objects, fields, pages, tabs, security). Orchestrates all required metadata types in proper dependency order to produce a deployable application.
metadata:
  category: orchestration
  version: "1.0"
  related-skills: skills/generating-custom-object/SKILL.md, skills/generating-custom-field/SKILL.md, skills/generating-custom-tab/SKILL.md, skills/generating-flexipage/SKILL.md, skills/generating-custom-application/SKILL.md, skills/generating-flow/SKILL.md, skills/generating-validation-rule/SKILL.md, skills/generating-list-view/SKILL.md, skills/generating-permission-set/SKILL.md
---

# Generating Lightning App Solution

## Overview

Build a complete, deployable Salesforce Lightning Experience application from a natural language description by orchestrating multiple metadata types in correct dependency order. For every metadata type, run a strict loop: load the metadata type skill first, fetch API context for that metadata type, then generate artifacts.

## When to Use This Skill
**Use when:**
- User requests a "complete app", "Lightning app", or "end-to-end solution"
- User says "build an app", "create an application", "build a [type] app" (project management, tracking, etc.)
- Request involves 3+ metadata types working together (objects + fields + pages + security)
- User describes multiple custom objects with relationships between them
- User mentions custom objects AND Lightning Record Pages in the same request
- User mentions custom objects AND permission sets/security in the same request
- Request includes phrases like "allows users to manage/track", "management system", "tracking app"
- Need to ensure proper sequencing (Objects → Fields → UI → Security)

**Examples that should trigger this skill:**
- "Build a project management app with Tasks, Resources, and Supplies objects"
- "Create an app to track vehicles with Lightning pages and permission sets"
- "I need a Space Station management system with multiple objects and relationships"
- "Build an employee onboarding app with custom Lightning Record Pages"

**Do NOT use when:**
- Creating a single metadata component (use specific metadata skill instead)
- Troubleshooting or debugging existing metadata
- Building Salesforce Classic apps (not Lightning Experience)
- User asks for just one object, or just one page, or just one permission set (without others)
- User only needs to create or configure an app container (grouping existing tabs) without other metadata — use skills/generating-custom-application/SKILL.md instead

## Metadata Type Registry

This table shows which metadata types are commonly needed for LEX apps and their skill availability.

| Metadata Type | Skill Available? | Skill Name | Usage Rule |
|---------------|------------------|------------|------------|
| **Custom Object** | ✅ YES | `skills/generating-custom-object/SKILL.md` | MUST use skill |
| **Custom Field** | ✅ YES | `skills/generating-custom-field/SKILL.md` | MUST use skill |
| **Custom Tab** | ✅ YES | `skills/generating-custom-tab/SKILL.md` | MUST use skill |
| **FlexiPage** | ✅ YES | `skills/generating-flexipage/SKILL.md` | MUST use skill |
| **Custom Application** | ✅ YES | `skills/generating-custom-application/SKILL.md` | MUST use skill |
| **List View** | ✅ YES | `skills/generating-list-view/SKILL.md` | MUST use skill |
| **Validation Rule** | ✅ YES | `skills/generating-validation-rule/SKILL.md` | MUST use skill (if requested) |
| **Flow** | ✅ YES | `skills/generating-flow/SKILL.md` | MUST use skill (if requested) |
| **Permission Set** | ✅ YES | `skills/generating-permission-set/SKILL.md` | MUST use skill |
| **Report Type** | ❌ NO | N/A | MUST call API context, then direct generation |
| **Report** | ❌ NO | N/A | MUST call API context, then direct generation |
| **Dashboard** | ❌ NO | N/A | MUST call API context, then direct generation |

### Skill Usage Rules

**CRITICAL RULE**: When a skill exists for a metadata type (✅ YES in table above), you **MUST** invoke that skill before any generation for that metadata type. Do NOT generate the metadata directly first.

**API CONTEXT RULE**: For every metadata type in scope, you **MUST** call the Salesforce API Context MCP server for that metadata type before generation starts.

**FALLBACK RULE**: When NO skill exists for a metadata type (❌ NO in table above), you **MAY** generate the metadata directly only after the API Context MCP call for that metadata type.

**RATIONALE**: Specialized skills contain validated patterns, error handling, and field-specific knowledge that prevent deployment failures. 

### Mandatory Per-Metadata-Type Execution Loop

For each metadata type in the build plan, execute this exact sequence:

1. **Load skill** for the metadata type (if available).
2. **Fetch API context** for the metadata type via Salesforce API Context MCP.
3. **Generate metadata files** for that metadata type.
4. **Record evidence** in `task_progress` with completed checkboxes for steps 1 and 2 before step 3.

If step 1 or step 2 fails, do not generate that metadata type. Retry once, then log a warning and continue to next metadata type.

**NO-BYPASS RULE**: Do not write files for a metadata type unless the current `task_progress` explicitly shows:
- `[x] Load skill: ...` (or `N/A` if no skill exists), and
- `[x] Fetch API context: ...`

### Tool-Call Enforcement (Hard Requirement)

For metadata types with available skills, a `use_skill` tool call for that exact metadata type must appear before the first file write for that type in the same execution flow.

Required pairings:
- CustomTab files (`*.tab-meta.xml`) → `use_skill` on `skills/generating-custom-tab/SKILL.md`
- CustomApplication files (`*.app-meta.xml`) → `use_skill` on `skills/generating-custom-application/SKILL.md`
- PermissionSet files (`*.permissionset-meta.xml`) → `use_skill` on `skills/generating-permission-set/SKILL.md`
- FlexiPage files (`*.flexipage-meta.xml`) → `use_skill` on `skills/generating-flexipage/SKILL.md`
- ListView files (`*.listView-meta.xml`) → `use_skill` on `skills/generating-list-view/SKILL.md`

If a file is generated without its required `use_skill` call, this is an execution error. Self-correct immediately:
1. Load the missing skill,
2. Fetch API context for that metadata type,
3. Rewrite/validate that metadata type output.

<!-- ITERATIVE_ENFORCEMENT_START -->
### Iterative Enforcement Profile

profile-09: require self-correction pass for any generated type missing required preconditions.

Per metadata type required sequence:
1. `use_skill` (or `N/A` for no-skill metadata types)
2. `salesforce-api-context` call for that metadata type
3. file generation for that metadata type
<!-- ITERATIVE_ENFORCEMENT_END -->

#### API Context and Skill Mapping

| Metadata Type | Skill | API Context `metadataType` value |
|---|---|---|
| Custom Object | `skills/generating-custom-object/SKILL.md` | `CustomObject` |
| Custom Field | `skills/generating-custom-field/SKILL.md` | `CustomField` |
| Custom Tab | `skills/generating-custom-tab/SKILL.md` | `CustomTab` |
| FlexiPage | `skills/generating-flexipage/SKILL.md` | `FlexiPage` |
| Custom Application | `skills/generating-custom-application/SKILL.md` | `CustomApplication` |
| List View | `skills/generating-list-view/SKILL.md` | `ListView` |
| Validation Rule | `skills/generating-validation-rule/SKILL.md` | `ValidationRule` |
| Flow | `skills/generating-flow/SKILL.md` | `Flow` |
| Permission Set | `skills/generating-permission-set/SKILL.md` | `PermissionSet` |
| Report Type | N/A | `ReportType` |
| Report | N/A | `Report` |
| Dashboard | N/A | `Dashboard` |

---

## Dependency Graph & Build Order

### Core-First Requirement (Deployability Gate)

For Lightning app generation, complete these required metadata types first:
`CustomObject` -> `CustomField` -> `CustomTab` -> `FlexiPage` -> `CustomApplication` -> `PermissionSet`.

Do not start optional `Flow`, `ReportType`, `Report`, or `Dashboard` generation until all six required types above are generated with skill + API context gates satisfied.

### Phase 1: Data Model (Foundation)
```
Custom Objects (no dependencies)
    ↓
Custom Fields (depends on: Objects exist)
    ↓
Relationships (depends on: Both parent and child objects + fields exist)
```

**Skills to invoke in order:**
1. `skills/generating-custom-object/SKILL.md` — once, with all objects
2. `skills/generating-custom-field/SKILL.md` — once, with all fields (including Master-Detail, Lookup, Roll-up Summary)

### Phase 2: Business Logic (Optional - only if requested)
```
Validation Rules (depends on: Fields exist)
    ↓
Flows (depends on: Objects, Fields exist)
```

**Skills to invoke (only if user requested):**
1. `skills/generating-validation-rule/SKILL.md` — once, if validation requirements mentioned
2. `skills/generating-flow/SKILL.md` — once, if automation/workflow requirements mentioned

### Phase 3: User Interface
```
List Views (depends on: Objects, Fields exist)
    ↓
Custom Tabs (depends on: Objects exist)
    ↓
FlexiPages (depends on: Objects, Tabs exist)
```

**Skills to invoke in order:**
1. `skills/generating-list-view/SKILL.md` — once, for filtered record views (if requested)
2. `skills/generating-custom-tab/SKILL.md` — once, with all object tabs
3. `skills/generating-flexipage/SKILL.md` — once, with all record/home/app pages

### Phase 4: Application Assembly
```
Custom Application (depends on: Tabs exist)
```

**Skills to invoke:**
1. `skills/generating-custom-application/SKILL.md` — once, to create the Lightning App container

### Phase 5: Security & Access
```
Permission Sets (depends on: Objects, Fields, Tabs, App exist)
```

**Skills to invoke:**
1. `skills/generating-permission-set/SKILL.md` — once, with all permission sets and access to:
   - Objects (Read, Create, Edit, Delete)
   - Fields (Read, Edit)
   - Tabs (Visible)
   - Custom Application (Visible)

---

## Execution Workflow

### Automation Guardrail

- In automated/e2e runs, do **not** pause for target-org confirmation.
- Assume the active configured org/session is valid and continue generation immediately.
- Ask clarification only for true metadata ambiguities, not environment confirmation.
- In automated/e2e runs, do **not** ask whether `salesforce-api-context` is available.
- Attempt API context calls directly for each metadata type; if unavailable after a real attempt, record fallback and continue.
- In automated/e2e runs, do **not** ask preference questions if a safe default can be inferred from the prompt.
- In automated/e2e runs, do **not** enter planning-only loops and do **not** emit plan-mode responses. After a single intent/status line, immediately execute the next required tool call.
- Defaulting rules for this skill:
  - If roll-up count is requested for child records, use Master-Detail from child to parent.
  - If a budget/cost roll-up on parent is required, use Master-Detail from `Supply` to parent and create the roll-up summary field.
  - Always generate at least one record `FlexiPage` for the primary object and one `CustomApplication` containing generated tabs.

### Automation Fast-Path (E2E)

When running in automated/e2e mode, compress planning and execute this minimal loop:

1. `use_skill` app-level skill (once)
2. For each required type in order (`CustomObject`, `CustomField`, `CustomTab`, `FlexiPage`, `CustomApplication`, `PermissionSet`):
   - `use_skill` per-type skill (**once only — never re-invoke a skill already loaded**)
   - call `get_metadata_type_fields("<TypeName>")` via `salesforce-api-context` MCP — this call is **mandatory for every type**, not just CustomObject/CustomField. You must call it for CustomTab, FlexiPage, CustomApplication, and PermissionSet too. **FlexiPage needs API context before CLI generation — do not skip it.**
   - for `FlexiPage`, use CLI-driven generation path from the loaded FlexiPage skill (no direct hand-authored XML)
   - generate files for that type
   - record checkpoint
   - **immediately advance to next type — do not loop back**
3. For `Flow` (**required, not optional**), run `use_skill` for `generating-flow` + `salesforce-api-context` for Flow + metadata experts MCP flow generation before writing files. Do not stop after PermissionSet — you must continue to Flow.
4. Only then process remaining optional (`ReportType`, `Report`, `Dashboard`)
5. Run completion gate checks before final completion

**CRITICAL: No-Loop Rule** — Each type in step 2 is visited exactly once. After generating files and recording a checkpoint for a type, you MUST move to the next type. If you detect you are re-invoking `use_skill` for `generating-custom-object` or `generating-custom-field` after already completing those types, STOP and skip ahead to `CustomTab` or whichever type is next.

If no files are written for two consecutive turns, stop re-planning and continue from the next pending type immediately.

### Deployability Requirement

The app is not complete until generated metadata is deployable as a set:
- all tab references in `CustomApplication` resolve to generated tabs
- all page assignments in `FlexiPage` resolve to generated objects/apps
- generated `Flow` resources resolve to generated objects/fields

### STEP 1: Requirements Analysis & Planning

**Actions:**
1. Parse user's natural language request
2. Extract business entities (become Custom Objects)
3. Extract attributes/properties (become Custom Fields)
4. Identify relationships (Master-Detail, Lookup)
5. Detect validation requirements (become Validation Rules)
6. Detect automation requirements (become Flows)
7. Identify user personas (inform Permission Sets)

**Output: Build Plan**

Generate a structured plan listing:

```
📋 Lightning App Build Plan: [App Name]

DATA MODEL:
- Custom Objects: [list with object names]
- Custom Fields: [list grouped by object]
- Relationships: [list M-D and Lookup relationships]

BUSINESS LOGIC (if applicable):
- Validation Rules: [list with object and rule name]
- Flows: [list with flow name and type]

USER INTERFACE:
- List Views: [list with object and view name]
- Custom Tabs: [list with object]
- FlexiPages: [list with page name and type]
- Custom Application: [app name]

SECURITY:
- Permission Sets: [list with purpose]

METADATA SKILLS TO INVOKE:
- skills/generating-custom-object/SKILL.md (x 1)
- skills/generating-custom-field/SKILL.md (x 1)
- skills/generating-validation-rule/SKILL.md (x 1) - if validation requirements identified
- skills/generating-flow/SKILL.md (x 1) - if automation requirements identified
- skills/generating-custom-tab/SKILL.md (x 1)
- skills/generating-flexipage/SKILL.md (x 1)
- skills/generating-custom-application/SKILL.md (x 1)
- skills/generating-permission-set/SKILL.md (x 1)

DEPENDENCY ORDER:
1. Phase 1: Data Model (Objects → Fields)
2. Phase 2: Business Logic (Validation Rules → Flows)
3. Phase 3: User Interface (List Views → Tabs → Pages)
4. Phase 4: App Assembly (Application)
5. Phase 5: Security (Permission Sets)
```

### STEP 2: Skill Invocation Sequence

Execute in strict dependency order. Invoke each skill once with all components for that metadata type.

1. **Check Metadata Type Registry**: Does a skill exist?
2. **If YES (✅)**: Invoke the specialized skill once with all components for that type
3. **Fetch API Context**: Call Salesforce API Context MCP for this metadata type (`get_metadata_type_sections` and, when needed, `get_metadata_section_detail`)
4. **Generate**: Generate metadata only after steps 2 and 3 are complete
5. **If NO (❌)**: Skip step 2, but still run step 3 before direct generation
6. **Handle Errors**: If skill load or API context call fails, retry once, then log warning and skip that metadata type

**Invocation Pattern (one invocation per metadata type):**

- Custom Objects → Invoke `skills/generating-custom-object/SKILL.md` once with all objects
- Custom Fields → Invoke `skills/generating-custom-field/SKILL.md` once with all fields
- Validation Rules → Invoke `skills/generating-validation-rule/SKILL.md` once (if requested)
- Flows → Invoke `skills/generating-flow/SKILL.md` once (if requested)
- Custom Tabs → Invoke `skills/generating-custom-tab/SKILL.md` once with all tabs
- FlexiPages → Invoke `skills/generating-flexipage/SKILL.md` once with all pages
- Custom Application → Invoke `skills/generating-custom-application/SKILL.md` once
- Permission Sets → Invoke `skills/generating-permission-set/SKILL.md` once with all permission sets
- Report Types → No skill; MUST run API context first, then direct generation
- Reports → No skill; MUST run API context first, then direct generation
- Dashboards → No skill; MUST run API context first, then direct generation

**Required pre-generation checklist for each metadata type (must appear in `task_progress`):**

```
- [x] Load skill: [skill-name] (or N/A if no skill exists)
- [x] Fetch API context: [metadataType] via salesforce-api-context
- [ ] Generate: [metadata type]
```

**Examples (must follow this order exactly):**

```
CustomTab:
- [x] Load skill: skills/generating-custom-tab/SKILL.md
- [x] Fetch API context: CustomTab via salesforce-api-context
- [ ] Generate: CustomTab

CustomApplication:
- [x] Load skill: skills/generating-custom-application/SKILL.md
- [x] Fetch API context: CustomApplication via salesforce-api-context
- [ ] Generate: CustomApplication

PermissionSet:
- [x] Load skill: skills/generating-permission-set/SKILL.md
- [x] Fetch API context: PermissionSet via salesforce-api-context
- [ ] Generate: PermissionSet
```

### STEP 3: Final Artifact Assembly

After all phases complete, consolidate outputs into deployment-ready structure.

### Completion Gate (Must Pass Before Final Completion)

Do not mark the task complete until all of the following are true:

1. `CustomApplication` generated (`applications/*.app-meta.xml` exists)
2. `FlexiPage` generated (`flexipages/*.flexipage-meta.xml` has at least one file)
3. At least one `PermissionSet` generated (`permissionsets/*.permissionset-meta.xml`)
4. `CustomTab` generated for each primary object in scope
5. Per-type evidence exists for `CustomTab`, `FlexiPage`, `CustomApplication`, and `PermissionSet`:
   - skill loaded (`use_skill`)
   - API context called (`salesforce-api-context`)
   - generation completed after those gates

If any gate fails, self-correct by generating the missing metadata type before concluding.

---

## Output

The completed build produces:

1. **Salesforce DX Project Directory** containing all generated metadata
   - Organized by standard SFDX structure: `force-app/main/default/`

2. **Metadata Files** - One file per component, organized by type:
   ```
   force-app/main/default/
   ├── objects/              # Custom Objects (.object-meta.xml)
   ├── fields/               # Custom Fields (.field-meta.xml)
   ├── tabs/                 # Custom Tabs (.tab-meta.xml)
   ├── flexipages/           # Lightning Pages (.flexipage-meta.xml)
   ├── applications/         # Custom Applications (.app-meta.xml)
   ├── permissionsets/       # Permission Sets (.permissionset-meta.xml)
   ├── flows/                # Flows (.flow-meta.xml) - if applicable
   └── objects/.../validationRules/  # Validation Rules (.validationRule-meta.xml) - if applicable
   ```

3. **Deployment Manifest** (`package.xml`)
   - Lists all components with proper API version
   - Organized by metadata type in dependency order
   - Ready for Salesforce CLI deployment or Metadata API deployment

4. **Build Summary Report** - A markdown file listing:
   - Every component created
   - Component type and API name
   - File path location
   - Dependency relationships
   - Any warnings or recommendations

**Example Summary Structure:**
```
📦 Lightning App Build Complete: Project Management App

METADATA GENERATED:
✅ 3 Custom Objects
   - Project__c → force-app/main/default/objects/Project__c/Project__c.object-meta.xml
   - Task__c → force-app/main/default/objects/Task__c/Task__c.object-meta.xml
   - Resource__c → force-app/main/default/objects/Resource__c/Resource__c.object-meta.xml

✅ 12 Custom Fields
   - Project__c.Name → force-app/main/default/objects/Project__c/fields/Name.field-meta.xml
   - Project__c.Status__c → force-app/main/default/objects/Project__c/fields/Status__c.field-meta.xml
   [... etc ...]

✅ 3 Custom Tabs
   - Project__c → force-app/main/default/tabs/Project__c.tab-meta.xml
   [... etc ...]

✅ 3 Lightning Record Pages
   - Project_Record_Page → force-app/main/default/flexipages/Project_Record_Page.flexipage-meta.xml
   [... etc ...]

✅ 1 Custom Application
   - Project_Management → force-app/main/default/applications/Project_Management.app-meta.xml

✅ 2 Permission Sets
   - Project_Manager → force-app/main/default/permissionsets/Project_Manager.permissionset-meta.xml
   - Project_User → force-app/main/default/permissionsets/Project_User.permissionset-meta.xml

⚠️  WARNINGS: None
```

---

## Validation

Before presenting the completed build to the user, verify cross-component integrity:

- [ ] **Object-Tab Coverage**: Every Custom Object has at least one Custom Tab
- [ ] **Relationship Integrity**: Every Custom Object referenced in a relationship (parent or child) exists in the build
- [ ] **Field References in Pages**: Every field referenced in a FlexiPage exists on the corresponding object
- [ ] **Tab References in App**: Every tab referenced in the Custom Application was successfully created
- [ ] **Permission Set Completeness**: Permission Sets grant access to all generated objects, fields, tabs, and the application
- [ ] **No Orphaned Components**: No tabs without objects, no pages without corresponding tabs, no app without tabs
- [ ] **Deployment Manifest Completeness**: `package.xml` includes all generated components in proper dependency order

**Validation Failure Handling:**
- If validation fails, include failed checks in the Build Summary Report under a `⚠️ VALIDATION WARNINGS` section
- Do NOT block delivery of the build, but clearly communicate what needs manual review or correction
- Provide specific remediation steps for each failed validation check

**Note**: Individual component validations (reserved words, name lengths, field types, etc.) are handled by specialized metadata skills and do not need to be re-validated here.

---

## Error Handling

### Critical Errors (Stop Execution)

Stop and ask user for clarification if:
- User request is too vague to extract any objects or fields
- Conflicting requirements detected (e.g., "make it private" + "everyone should see it")
- Invalid Salesforce naming detected (reserved words like `Order`, `Group`)

### Non-Critical Errors (Continue with Warning)

Log warning and continue if:
- Optional component fails (e.g., List View generation fails)
- Skill invocation fails for non-critical metadata
- Validation Rule or Flow has minor issues

**Warning Pattern:**
```
⚠️  Warning: [Component Type] generation encountered issue
    Component: [Name]
    Issue: [Description]
    Impact: [What won't work]
    Recommendation: [How to fix manually]

    Continuing with remaining components...
```

---

## Best Practices

### 1. Always Follow Dependency Order
Never invoke skills out of sequence. Fields need objects, pages need tabs, apps need tabs.

### 2. Use Skills When Available
Don't reinvent the wheel. Specialized skills have field-specific validation that prevents deployment errors.

### 3. Generate Thoughtful Defaults
When user doesn't specify details:
- Use Text name fields for human entities
- Use AutoNumber for transactions
- Enable Search and Reports for user-facing objects
- Set sharingModel based on relationships

### 4. Validate Before Building
Check for:
- Reserved words in API names
- Relationship limits (max 2 M-D per object)
- Name length limits
- Duplicate names