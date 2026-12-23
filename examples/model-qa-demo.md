# Model QA/QC — Parameter validation

[Back to portfolio](../README.md)

> **Demonstration concept:** original, synthetic example for portfolio review. No client data or employer source code is used. The logic below is illustrative C#; it is not a compiled Revit add-in and has not been tested inside Revit.

## Problem

A multidisciplinary model may look coordinated while still containing missing or inconsistent information. Manual review becomes expensive as the number of models and elements increases.

## Workflow

1. Select the agreed categories and information requirements.
2. Extract element identifiers and the required parameter values from the model.
3. Validate the extracted records in a separate, read-only rules layer.
4. Export a report with a clear reason for every failed check.
5. Review failures and rerun the same checks following corrections.

The model is not modified by this audit. A production Revit integration would identify shared parameters by their verified GUIDs, handle instance/type semantics and log model identity and revision.

## Synthetic input

| Element ID | Category | System code | Asset tag |
|---:|---|---|---|
| 10001 | Ducts | SUP-01 | D-001 |
| 10002 | Ducts | *(blank)* | D-002 |
| 10003 | Mechanical equipment | EXH-01 | *(blank)* |
| 10004 | Mechanical equipment | EXH-01 | AHU-01 |

## Illustrative validation logic (C#)

```csharp
using System.Collections.Generic;

public record ModelElement(int Id, string Category,
    string? SystemCode, string? AssetTag);

public record AuditIssue(int ElementId, string Field, string Reason);

public static class ModelAudit
{
    public static IEnumerable<AuditIssue> Validate(ModelElement element)
    {
        if (string.IsNullOrWhiteSpace(element.SystemCode))
            yield return new(element.Id, "System code", "Required value missing");

        if (string.IsNullOrWhiteSpace(element.AssetTag))
            yield return new(element.Id, "Asset tag", "Required value missing");
    }
}
```

## Expected report

| Element ID | Field | Issue |
|---:|---|---|
| 10002 | System code | Required value missing |
| 10003 | Asset tag | Required value missing |

**Expected summary:** 4 inspected elements, 2 passed, 2 failed, 2 issues. No model changes.

## Production considerations

- Keep the Revit extraction adapter separate from the validation rules for independent testing.
- Use explicit scope and categories; do not silently assume every model element needs the same parameters.
- Report skipped and inaccessible elements separately from successful checks.
- Support cancellation, repeated runs and deterministic outputs.

**Testing status:** expected output derived from the four synthetic records above. Revit integration and compiled tests are not yet included.
