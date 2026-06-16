# Pipeline Playground

A safe sandbox to learn Azure Pipelines from scratch.
**No real Azure resources are created.** Every script just prints text and exits.

## Goal

By the end of 5 weeks, you should be able to read and write your own
`azure-pipelines.yml` confidently — including stages, jobs, parameters,
conditions, and tasks.

## Setup

1. Create a new Azure DevOps project (or reuse an existing one)
2. Push this repo to Azure DevOps
3. Pipelines → New Pipeline → Existing YAML file → `azure-pipelines.yml`

## Structure

```text
pipeline-playground/
    azure-pipelines.yml      ← your active pipeline (start with week-1)
    weeks/
        week-1-basics/       ← print things, see logs
        week-2-variables/    ← variables and parameters
        week-3-conditions/   ← failures and conditions
        week-4-tasks/        ← prebuilt tasks
        week-5-stages/       ← full nested structure
    scripts/
        hello.ps1            ← simple helper script
```

## How to use

1. Pick a week folder (start with `week-1-basics`)
2. Read its `README.md`
3. Copy its `azure-pipelines.yml` content to the **root** `azure-pipelines.yml`
4. Commit + push
5. Run the pipeline in Azure DevOps and watch the logs
6. Read the explanations below the YAML in that week's README

## Rules for learning

- Run each pipeline at least once before moving on
- Break it on purpose — change one thing, see what fails
- Read the run log fully (don't just check the green check)
- If stuck, revert to last known working state and retry

## Free tier reminder

Microsoft-hosted agents give 1,800 free minutes/month.
Each pipeline run here is ~30 seconds, so you have effectively unlimited runs.
