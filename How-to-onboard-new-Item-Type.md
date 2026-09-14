# Contributing a New Item Type to fabric-cicd

A quick reference for library users who want to onboard a new Microsoft Fabric item type. **You don't have to do the wiring by hand** — the repo ships a dedicated **New Item Type agent** that walks you through eligibility, implementation, and tests. Start by confirming the prerequisites below, then hand the work to the agent.

---

## 1. Prerequisites (Eligibility Gates)

Before writing any code, confirm **all three** gates. If any gate fails, the item type generally cannot be onboarded (see exceptions).

| # | Gate | How to confirm |
|---|------|----------------|
| **1** | **Git integration / source control support** | Check the *"Definition Details for Supported Item Types"* list in the [item definition overview](https://learn.microsoft.com/en-us/rest/api/fabric/articles/item-management/definitions/item-definition-overview). Because **docs can lag behind the product**, the most reliable check is to create a sample item of that type in a Git-connected Fabric workspace and confirm it has a **Git status** — if it can be committed/synced, it's source-controlled. While you're there, inspect the item's source-control file structure and contents to understand the definition format you'll be deploying. |
| **2** | **REST API deployment support** | The Fabric API exposes either full-definition deploy (`Get/Update [Item] Definition`) **or** shell-only create (`Create/Update [Item]`, like Warehouse). Start from the [Item management overview](https://learn.microsoft.com/en-us/rest/api/fabric/articles/item-management/item-management-overview), **and** check the item-type-specific API page at `https://learn.microsoft.com/en-us/rest/api/fabric/{itemtype-lowercase}/items` for the exact operations it supports. |
| **3** | **Service principal (SPN) auth support** | fabric-cicd runs in CI/CD pipelines, so SPN is required. This is documented **per item type** — open that item type's Create endpoint page and confirm the *"Microsoft Entra supported identities"* table shows **Service principal and Managed identities: Yes**. Don't rely on a generic page; SPN support varies by item type. |


> **Verify against the real API docs** — don't assume from the item name. If a doc URL 404s, try alternate kebab-case patterns or fall back to the [Fabric REST API root](https://learn.microsoft.com/en-us/rest/api/fabric/).

**Exceptions:** Gates 1 and 3 may be waived case-by-case *with fabric-cicd team approval* (e.g., Notebook `.ipynb`). **Gate 2 has no exceptions.** Any approved exception must be documented as a known limitation in `docs/how_to/item_types.md`.

### Details to gather before implementation
Have answers ready for the agent:
- **Dependency order** — which types deploy before/after this one (e.g., Eventhouse → KQLDatabase). Try to distinguish between logical ID and item object ID references.
- **Excluded paths** — definition folders to skip during publish (e.g., `.pbi/`, `.children/`).
- **Definition format** — standard, or a special format string (e.g., `ipynb`). Consult with fabric-cicd team before onboarding in this case. 
- **Destructive delete** — does unpublishing destroy user data (Lakehouse, Eventhouse)?
- **Intra-type references** — can items of this type reference each other (Data Pipeline, Dataflow Gen2)?
- **Custom logic** — special creation payloads, dependency resolution, or parameterization requirements.

---

## 2. Use the New Item Type Agent

Don't wire the integration manually. Launch the **New Item Type** agent (`.github/agents/new-item-type.agent.md`) and tell it which type to add:

> *"Add support for `<ItemType>`"* (PascalCase display name, e.g. `SnowflakeDatabase`, as used by the Fabric API)

The agent will:
1. Run the eligibility gates and ask you to confirm the details above.
2. Register the type in `src/fabric_cicd/constants.py` (`ItemType` enum + `SERIAL_ITEM_PUBLISH_ORDER`, and any exclude/format/dependency mappings).
3. Create a publisher class under `src/fabric_cicd/_items/` and register it in the `_base_publisher.py` factory.
4. Add unit tests, sample workspace files, and documentation updates.
5. Point you to the manual steps it can't do (e.g., regenerating the integration HTTP trace against a real workspace).

> **The agent does not create a sample item — you must.** Valid item definition files can only come from a real Fabric workspace, not from the agent. To validate the new support end-to-end:
> 1. In a Git-connected Fabric workspace, create an instance of the item type and export/sync it. Copy the exported folder into `sample/workspace/` (it follows the `{ItemName}.{ItemType}/` naming convention, e.g., `Hello Copy Job.CopyJob/`).
> 2. Add the item type to `item_type_in_scope` in `devtools/debug_local.py`, set your `workspace_id`/credential, and run a **local deployment** against a test workspace to confirm it publishes correctly:
>    ```
>    uv run python devtools/debug_local.py
>    ```
>    (Uncomment the `publish_all_items(...)` call in that script first.)

**After the agent finishes, always run the validation suite:** import check → `uv run pytest -v` → `uv run ruff format` → `uv run ruff check`.

---

## 3. Bulk Publish Compatibility

fabric-cicd supports an experimental **bulk publish** path (`enable_bulk_publish`, which also requires `enable_experimental_features`) that deploys items via the bulk import definitions API. Every new item type must be classified as bulk-compatible or not.

- **If it works with the bulk import API →** do nothing. New item types are **bulk-compatible by default**.
- **If it is *not* bulk-compatible** (shell-only types or anything the bulk import API can't handle) → **add it to the `BULK_UNSUPPORTED_ITEM_TYPES` exclusion list** in `src/fabric_cicd/constants.py` and add/adjust a test in `tests/test_bulk_publish.py` covering the fallback behavior. When any in-scope type is unsupported, publish transparently falls back to standard serial deployment.

> Note: Most item types are expected to work in the Bulk API, however, there are some exceptions and if you observe incompatibilities, consult with the fabric-cicd team before excluding the item type from bulk publish.

---

## 4. Integration Test Updates (only if a sample item was added to the repo)

If you added a sample item to `sample/workspace/`, wire it into the integration test so it's exercised on every run:

1. **Add the item type** to the `item_types_to_deploy` list in `tests/test_integration_publish.py`.
2. **Regenerate the HTTP trace fixture** (`tests/fixtures/http_trace.json.gz`) against a **real** Fabric workspace — the integration test replays this trace via a mock server, so it must include the new item's API calls. Use `devtools/debug_trace_deployment.py` to capture it. This step requires a live workspace and cannot be done by the agent.

> If the trace isn't regenerated, `test_publish_all_items_integration` either skips (missing trace) or won't cover the new type.

---

### Quick checklist
- [ ] Gate 1 (Git integration) confirmed via docs **or** a sample item's Git status in a Fabric workspace
- [ ] Gate 2 (REST API deploy) confirmed on the item-type-specific API page
- [ ] Gate 3 (SPN auth) confirmed on that item type's Create endpoint page
- [ ] Ran the **New Item Type agent** and answered its detail questions
- [ ] Added a sample item yourself and ran a real deployment via `devtools/debug_local.py`
- [ ] Decided bulk-publish compatibility; added to `BULK_UNSUPPORTED_ITEM_TYPES` if incompatible
- [ ] If sample added to repo: updated `tests/test_integration_publish.py` and regenerated the HTTP trace
- [ ] Validation suite green (import, pytest, ruff format, ruff check)
