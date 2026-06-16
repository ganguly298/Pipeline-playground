# Week 5 — Stages, jobs, and the full nested structure

## What you will learn

- The full hierarchy: **stages → jobs → steps**
- Why stages exist (separation, dependencies, gates)
- `dependsOn:` to control stage order
- How a real-world deploy/build pipeline is laid out

## The hierarchy

```text
pipeline
  └── stages (big chapters)
        └── jobs (work units inside a stage)
              └── steps (commands inside a job)
```

When to use which:

| Level | Use for |
|---|---|
| Stage | Major phases (Build / Test / Deploy / Cleanup) |
| Job | A unit that can run on its own machine, in parallel with sibling jobs |
| Step | One command (script or task) |

## Pipeline for this week

```yaml
trigger: none

parameters:
  - name: failBuild
    displayName: Make the build stage fail?
    type: boolean
    default: false

pool:
  vmImage: ubuntu-latest

stages:
  - stage: Build
    displayName: Build artifact
    jobs:
      - job: Compile
        displayName: Compile and package
        steps:
          - script: echo "Pretending to compile..."
            displayName: Compile

          - script: |
              if [ "${{ parameters.failBuild }}" = "True" ]; then
                exit 1
              fi
              echo "Build successful" > build-output.txt
              cat build-output.txt
            displayName: Package

          - task: PublishBuildArtifacts@1
            displayName: Save build output
            condition: succeeded()
            inputs:
              pathToPublish: build-output.txt
              artifactName: build-output

  - stage: Test
    displayName: Run tests
    dependsOn: Build
    condition: succeeded()
    jobs:
      - job: UnitTests
        steps:
          - script: echo "Running tests..."
          - script: echo "All tests passed"

      - job: Linting
        steps:
          - script: echo "Running linter..."
          - script: echo "No issues found"

  - stage: Deploy
    displayName: Deploy to dev
    dependsOn: Test
    condition: succeeded()
    jobs:
      - job: DeployDev
        steps:
          - task: DownloadBuildArtifacts@0
            inputs:
              buildType: current
              downloadType: single
              artifactName: build-output
              downloadPath: $(System.ArtifactsDirectory)

          - script: |
              echo "Pretending to deploy this file:"
              cat $(System.ArtifactsDirectory)/build-output/build-output.txt

  - stage: Cleanup
    displayName: Cleanup if anything failed
    dependsOn:
      - Build
      - Test
      - Deploy
    condition: failed()
    jobs:
      - job: Teardown
        steps:
          - script: echo "Cleaning up because something failed..."
```

## Reading the structure

```text
stages
├── Build (stage)
│   └── Compile (job)
│       └── Compile, Package, Publish (steps)
├── Test (stage, depends on Build)
│   ├── UnitTests (job)        ← these two jobs run in parallel
│   └── Linting (job)          ←
├── Deploy (stage, depends on Test)
│   └── DeployDev (job)
│       └── DownloadBuildArtifacts, deploy (steps)
└── Cleanup (stage)
    └── Teardown (job)         ← only runs if any earlier stage failed
```

## Why parallel jobs matter

`UnitTests` and `Linting` are siblings inside `Test` stage — by default they
run **at the same time on different agents**. This makes the pipeline faster.

Steps inside a job always run sequentially.

## Mapping back to your real pipeline

Your `azure-pipelines.yml` for the portfolio uses exactly this pattern:

```text
stages:
  - stage: Deploy
      └── job Deploy
            ├── checkout
            ├── AzureCLI@2 → deploy.ps1
            └── AzureCLI@2 → smoke test
  - stage: Cleanup
      └── condition: failed()
```

Now you can read it without help.

## Experiments to try

1. Run with `failBuild = false` — all 3 first stages succeed, Cleanup is skipped
2. Run with `failBuild = true` — Build fails, Test/Deploy skip, Cleanup runs
3. Add a 3rd job inside `Test` (e.g. `Security`) and watch parallelism in the timeline
4. Change `dependsOn: Build` to `dependsOn: []` on Test — see Test starting immediately

## Done when

- You can sketch a stages → jobs → steps tree of any pipeline
- You understand why your real pipeline put Deploy and Cleanup in separate stages
- You can write a 3-stage pipeline without copying from this README

## Where next

After week 5, you can:
- Read your real `azure-pipelines.yml` in the portfolio repo end-to-end
- Add new stages/jobs there confidently (e.g. a separate "Test" stage)
- Build pipelines for other projects from scratch

You are now no longer a beginner.
