# Week 1 — Pipeline basics

## What you will learn

- How to write a minimal pipeline that just runs and succeeds
- `trigger`, `pool`, `steps`
- The difference between `script:` and `displayName:`
- How to read pipeline run logs

## Pipeline for this week

Copy the YAML below into the **root** `azure-pipelines.yml`, commit, push, run.

```yaml
trigger: none

pool:
  vmImage: ubuntu-latest

steps:
  - script: echo "Step 1 - I am running on a cloud machine"
    displayName: First step

  - script: |
      echo "Step 2 - multi line script"
      echo "Current folder: $PWD"
      ls
    displayName: List files

  - script: echo "Step 3 - all done"
    displayName: Last step
```

## Line-by-line explanation

| Line | Meaning |
|---|---|
| `trigger: none` | Do NOT auto-run on push. Manual only. |
| `pool: vmImage: ubuntu-latest` | Run on a fresh Linux VM provided by Microsoft. |
| `steps:` | List of things to do, top to bottom. |
| `- script:` | Run a shell command. |
| `\|` after `script:` | Multi-line command follows. |
| `displayName:` | Label shown in the UI for that step. |

## What to observe in the run

1. Each step gets its own collapsible log section
2. `$PWD` shows the working folder (something like `/home/vsts/work/1/s`)
3. `ls` shows your repo files (because `checkout: self` runs automatically)

## Experiments to try

After it works once, change one thing and re-run:

1. Replace `ubuntu-latest` with `windows-latest`
   - Notice `$PWD` becomes a Windows path, `ls` becomes Get-ChildItem-style
2. Add a 4th step that runs `echo "this should never run"` AFTER an `exit 1`:
   ```yaml
   - script: exit 1
     displayName: Fail on purpose
   - script: echo "this should never run"
     displayName: After failure
   ```
   - Notice the run is marked failed AND the last step is skipped
3. Change one of the `echo` commands to a typo (e.g. `ehco`) and see the failure message

## Done when

- You ran the pipeline at least once successfully
- You can explain to yourself what each line does without reading the table above
- You have intentionally broken it and seen the failure
