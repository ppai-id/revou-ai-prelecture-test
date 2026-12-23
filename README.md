# RevoU AI Prelecture Test — Portfolio Website

A portfolio website project built from a person's professional profile and a visual reference.

## Project context

The portfolio subject will be provided through:

- Their LinkedIn profile URL
- One or more URLs showing the desired theme or design system

Use those sources to shape the portfolio content and visual direction. Do not assume the implementation stack or build the full site structure before those references arrive.

## Recommended project structure

This structure is a recommendation from the project brief, not an instruction to create these files immediately. Confirm it against the supplied profile, design references, and chosen stack before implementation.

```text
project/
├── README.md
├── AGENTS.md
├── context/
│   ├── project-brief.md
│   ├── brand-guidelines.md
│   ├── copywriting-style.md
│   ├── sources.md
│   ├── decisions.md
│   └── handoff.md
├── references/
│   └── writing-samples.md
├── assets/
│   ├── images/
│   └── asset-manifest.md
├── outputs/
│   └── demo-presentation.html
└── .gitignore
```

- `context/`: project brief, reusable brand guidance, copywriting style, sources, decisions, and handoff notes.
- `references/`: writing samples and other reference material.
- `assets/`: images plus an asset manifest.
- `outputs/`: generated deliverables; `demo-presentation.html` is example output from the reference, not a required portfolio filename.

## Status

Context only. No application code or folders created yet.
