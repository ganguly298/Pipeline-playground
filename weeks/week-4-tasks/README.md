# Week 4 — Tasks (the prebuilt building blocks)

## What you will learn

- The difference between `script:` and `task:`
- Common tasks: `PowerShell@2`, `Bash@3`, `PublishBuildArtifacts@1`
- How to read a task's documentation
- Task `inputs:` settings

## Why tasks?

Tasks are **prebuilt steps** that Microsoft (and the community) wrote.
You configure them with `inputs:` instead of writing the logic yourself.

| Use `script:` when | Use `task:` when |
|---|---|
| You just want to run shell/PowerShell commands | You need pre-auth (Azure, GitHub) |
| Quick echo, ls, npm install | You need to publish artifacts, send notifications |
| Learning | You don't want to reinvent something |

## Pipeline for this week

```yaml
trigger: none

pool:
  vmImage: ubuntu-latest

steps:
  # 1. Plain script - same as week 1
  - script: echo "Plain script step"
    displayName: Plain script

  # 2. Bash task - basically same as script, but more options
  - task: Bash@3
    displayName: Bash@3 task with options
    inputs:
      targetType: inline
      script: |
        echo "I am a Bash task"
        echo "I have a working directory option:"
        pwd
      workingDirectory: $(System.DefaultWorkingDirectory)

  # 3. PowerShell task - works on Linux too via pwsh
  - task: PowerShell@2
    displayName: PowerShell@2 task
    inputs:
      targetType: inline
      pwsh: true
      script: |
        Write-Host "I am running PowerShell on Linux"
        Write-Host "Variables: $env:AGENT_OS"

  # 4. PublishBuildArtifacts - saves a file from the run
  - script: echo "I am an artifact" > hello.txt
    displayName: Create a fake artifact

  - task: PublishBuildArtifacts@1
    displayName: Publish hello.txt as an artifact
    inputs:
      pathToPublish: hello.txt
      artifactName: my-first-artifact
```

## Anatomy of a task

```yaml
- task: TaskName@Version       ← which prebuilt task and which version
  displayName: ...             ← UI label (optional)
  inputs:                      ← settings (each task has different ones)
    setting1: value
    setting2: value
  env:                         ← env vars only for this task (optional)
    SECRET: $(MySecret)
  condition: ...               ← run only if (optional)
```

## Where to find tasks

In Azure DevOps editor: open `azure-pipelines.yml`, on the right side click
**"Show assistant"** — search any task name (e.g. "Azure CLI"), pick it,
fill in fields, click "Add". It generates the YAML for you.

That's how `AzureCLI@2` in your real pipeline was originally added.

## What to observe

1. Each task adds a new section in the run timeline
2. After the last step, click the run → **"Artifacts"** tab → you'll see
   `my-first-artifact` containing `hello.txt`
3. The PowerShell task runs `pwsh` on Linux — same output style as Windows

## Experiments to try

1. Replace `Bash@3` with `script:` doing the same thing — both work
2. Find the `DownloadBuildArtifacts@0` task — combine it with the publish task
   in a 2-stage pipeline (you'll need stages for that — that's week 5)
3. Add `condition: failed()` to the PublishBuildArtifacts step and break
   the build on purpose — see if the artifact still gets published

## Done when

- You can read a task block and explain what each input does
- You used the "Show assistant" panel at least once
- You understand: `script:` is fine, `task:` is fine — pick whichever is clearer
