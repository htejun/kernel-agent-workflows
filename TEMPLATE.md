# Module template

Copy the block below to start a module. CONTRIBUTING.md explains each part.

```markdown
# Title in sentence case

- **Load when:** the situation that calls for this module, in one sentence.
- **Parameters:** `$PARAM_ONE`, `$PARAM_TWO` (or none)
- **Depends on:** [area/module](../area/module.md) (or none)

One or two sentences on what the module covers, when the title doesn't say it.

## Always-on rules
- A rule the agent has to know before this module is loaded, in one line.
  Each bullet is copied into CORE.md.
- [GATE] Before <action>: what the gate protects, in a clause
  ([checklist](#before-action)).

## [GATE] Checklist
### Before <action>
- [ ] A condition to verify before an action that can't be undone or that
      reaches other people.

## Checklist
### Before <another action>
- [ ] A condition to verify before any other action.

## Procedure
1. Steps, in order.

## Reference
Facts and idioms that have no order.

## Pitfalls
- A failure mode the sections above don't state, how it shows, and what to
  do instead. Incidents are anonymized.

## Customization
- A non-obvious thing an overlay can change here.
```

## Overlay template

A user's overlay for a module lives outside this repository, in the
overlay directory, named after the module's file. core/overlays.md says
what goes in each section.

```markdown
# <module> overlay

## Local facts
- A machine, an account, a path, a person or a local exception that the
  module leaves out.

## Pending flush
- <date>: a rule learned in use, in plain words, with the user's own words
  when they gave them. It waits here until it is flushed into the module.
```
