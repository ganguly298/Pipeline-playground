# Week 2 — Variables and parameters

## What you will learn

- The difference between **variables** and **parameters**
- `$(VAR)` vs `${{ parameters.x }}` syntax
- How to take inputs from the user when running the pipeline
- How to pass values to scripts via environment variables

## Pipeline for this week

```yaml
trigger: none

parameters:
  - name: yourName
    displayName: What is your name?
    type: string
    default: World

  - name: shouldGreet
    displayName: Greet you?
    type: boolean
    default: true

variables:
  - name: greeting
    value: Hello

  - name: dayOfWeek
    value: Monday

pool:
  vmImage: ubuntu-latest

steps:
  - script: echo "$(greeting), ${{ parameters.yourName }}! Today is $(dayOfWeek)."
    displayName: Greet using mixed syntax

  - script: |
      echo "Parameter shouldGreet was: ${{ parameters.shouldGreet }}"
      echo "Variable greeting was:    $(greeting)"
    displayName: Show the difference

  - script: echo "MY_NAME from env was: $MY_NAME"
    displayName: Read from env var
    env:
      MY_NAME: ${{ parameters.yourName }}
```

## Two kinds of values

| Kind | Syntax | When the value is filled in |
|---|---|---|
| Parameter | `${{ parameters.x }}` | Before the run starts (template-time) |
| Variable | `$(x)` | While the pipeline is running (runtime) |

## Why two kinds?

- **Parameters** are inputs you choose every time (UI form). They become permanent in that run.
- **Variables** stay the same for everyone unless you override them.

Think of it like:
- Parameter = "What size pizza?" (asked when you order)
- Variable  = "Restaurant name" (always the same)

## What to observe

1. When you click "Run pipeline" you see a form with `yourName` and `shouldGreet`
2. The first step substitutes `${{ parameters.yourName }}` BEFORE bash even sees it
3. The third step reads the same value through an environment variable

## Experiments to try

1. Run the pipeline twice with different names — only the form input changes
2. Inside the script, try `$(yourName)` — it will fail (it's a parameter, not a variable)
3. Add a new variable `repoUrl` and print it
4. Add a parameter of `type: number` for `runCount`, then loop:
   ```bash
   for i in $(seq 1 ${{ parameters.runCount }}); do echo "Run $i"; done
   ```

## Done when

- You can explain `$(...)` vs `${{ ... }}` to yourself
- You have run the pipeline 3+ times with different parameter values
- You can predict what will print without running it
