# Research: OpenCode Geert Workflow Analysis

**Date:** 2025-10-23
**Context:** Analyzing Geert Theys' article on shipping real code with OpenCode
**Related Projects:** dotfiles

## Question
How can we implement Geert's production-grade OpenCode workflow in our dotfiles setup?

## Findings

### Core Principles
- **No Vibe Coding:** Production requires specs, reviews, tests
- **Central Knowledge Base:** Git-backed notes system for research, specs, architecture
- **Commit Tagging:** `[AI]` / `[Human]` / `[Hybrid]` for transparency
- **Spec-Driven Flow:** Research → Spec → Build → Review → Finalize

### Key Implementation Details
- Notes structure: `_templates/`, `research/`, `specs/[project]/`, `architecture/[project]/`
- Spec workflow: Stop and update spec when AI drifts
- Precision over vibe: Detailed requirements prevent AI drift
- Knowledge reuse: Cross-project insights in central location

### Architecture Decisions
- Central notes at `~/dev/notes/` (not per-repo)
- Symlink project notes: `~/project/notes -> ~/dev/notes/specs/project/`
- Templates for consistency: spec.md, research.md, architecture.md
- Integration with OpenCode commands: /spec-init, /research, /spec-validate

## Decision

Implement centralized knowledge base at `~/dev/notes/`:
1. Create template-based structure
2. Update OpenCode commands to use central notes
3. Add commit tagging convention to commiter agent
4. Create setup script for future projects

## References
- https://geerttheys.substack.com/p/shipping-real-code-with-opencode
- Geert's dotfiles: https://github.com/gtheys/dotfiles
