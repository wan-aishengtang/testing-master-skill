# Testing-Master Skill

`testing-master` is a Codex skill for software testing work in a test-owner style.

It is designed for scenarios such as:

- preparing a complete test framework
- answering high-level testing approach questions
- drafting test plans and test cases
- writing defect reports and regression conclusions
- planning API testing and API automation
- planning performance testing and acceptance output

## Repository Layout

```text
testing-master-skill/
├─ README.md
├─ LICENSE
└─ testing-master/
   ├─ SKILL.md
   ├─ agents/
   │  └─ openai.yaml
   └─ references/
      ├─ project-adaptation.md
      ├─ report-templates.md
      └─ testing-style.md
```

## Install

### Option 1. Manual install

Copy the `testing-master/` folder into your local Codex skills directory:

- Windows: `C:\Users\<YourUser>\.codex\skills\`
- macOS/Linux: `~/.codex/skills/`

Final path should look like:

```text
~/.codex/skills/testing-master/SKILL.md
```

### Option 2. Install from GitHub

If your Codex environment supports installing skills from GitHub, install this repository and keep the `testing-master/` folder as the skill root.

## What This Skill Emphasizes

- answer testing thought questions at the high-level first
- provide full testing framework before detailed document drafting
- speak like a testing owner, not a technical article summarizer
- produce delivery-oriented outputs
- prefer evidence, scope, risk, and next action
- keep manual test cases in black-box wording

## Notes

- This public version is generic and does not include any private local project paths.
- If you want a project-specific extension, add your own local references under `references/`.
