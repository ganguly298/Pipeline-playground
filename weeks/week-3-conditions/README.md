# Week 3 — Conditions and failure handling

## What you will learn

- How to make a step run only if a previous step succeeded/failed
- `condition: succeeded()`, `failed()`, `always()`
- `continueOnError: true`
- How parameters can decide whether a step runs

## Pipeline for this week

```yaml
trigger: none

parameters:
  - name: failOnPurpose
    displayName: Make step 2 fail?
    type: boolean
    default: false

pool:
  vmImage: ubuntu-latest

steps:
  - script: echo "Step 1 - always runs"
    displayName: Step 1

  - script: |
      if [ "${{ parameters.failOnPurpose }}" = "True" ]; then
        echo "Failing on purpose..."
        exit 1
      else
        echo "Step 2 succeeded"
      fi
    displayName: Step 2 (may fail)

  - script: echo "Step 3 - only runs if Step 2 succeeded"
    displayName: Step 3 - on success
    condition: succeeded()

  - script: echo "Step 4 - only runs if any previous step failed"
    displayName: Step 4 - on failure
    condition: failed()

  - script: echo "Step 5 - runs no matter what (cleanup-like)"
    displayName: Step 5 - always
    condition: always()
```

## How conditions work

| Condition | Runs when |
|---|---|
| (default) | All previous steps succeeded |
| `succeeded()` | Same as default |
| `failed()` | At least one previous step failed |
| `always()` | Always, even if previous steps failed |
| `succeededOrFailed()` | Skip only on cancel |
| `eq('${{ parameters.x }}', 'true')` | Only if a parameter equals true |

## What to observe

1. Run with `failOnPurpose = false`:
   - Step 1 ✅ Step 2 ✅ Step 3 ✅ Step 4 ⏭ skipped Step 5 ✅
2. Run with `failOnPurpose = true`:
   - Step 1 ✅ Step 2 ❌ Step 3 ⏭ skipped Step 4 ✅ Step 5 ✅
   - Overall pipeline marked **failed** (because Step 2 failed)

## Why this matters

This is exactly how the **Cleanup stage in your real Portfolio pipeline** works:
```yaml
condition: and(failed(), eq('${{ parameters.cleanupOnFailure }}', 'true'))
```
"Run only if Deploy failed AND user kept the cleanup checkbox on."

## Experiments to try

1. Add a step with `continueOnError: true` that runs `exit 1` — notice the
   pipeline still passes (yellow warning instead of red failure)
2. Use `condition: and(succeeded(), eq('${{ parameters.failOnPurpose }}', 'false'))`
3. Add `condition: ne('${{ parameters.yourName }}', 'World')` from week 2

## Done when

- You can predict which steps run for any combination of failures
- You understand why `condition: failed()` is for cleanup logic
