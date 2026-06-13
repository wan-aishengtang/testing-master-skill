# Project Adaptation

Use this reference when adapting `testing-master` into a specific local project.

## Goal

Keep the public skill generic, then extend it locally with project-specific memory.

## What To Add Locally

When a team wants stronger project continuity, create a local reference file and add:

- project root
- current version boundary
- latest valid source location
- deprecated paths that must not be used
- API docs location
- automation project path
- performance script path
- report path
- defect screenshot path
- account and permission notes
- historical defect hotspots
- execution order or recovery order

## What Not To Publish

Do not expose:

- private local absolute paths
- plaintext passwords
- internal-only URLs
- company-sensitive logs
- private IPs or infrastructure topology
- customer data

## Suggested Local Extension Shape

```md
# Project Assets

## Project Root
`<local path>`

## Current Project Character
- business domain
- current phase
- delivery target

## Important Boundaries
- latest source
- deprecated source
- primary automation entry
- environment notes

## Key Paths
- source
- docs
- automation
- performance
- reports

## Historical Testing Memory
- high-risk modules
- known defect types
- preferred recovery order
```

## Adaptation Rule

If a local project already has strong historical testing assets, read the local extension first, then continue with the normal `testing-master` workflow.
