# Architecture Decision Records (ADR)

## Template

```markdown
## ADR-XXX: [Decision Title]

**Date**: YYYY-MM-DD
**Status**: [Proposed | Accepted | Deprecated | Superseded]

### Context
What is the issue we're facing?

### Decision
What did we decide to do?

### Consequences
What are the positive and negative outcomes?

### Alternatives Considered
What other options did we evaluate?
```

---

## ADR-001: Project Structure Organization

**Date**: 2026-01-15
**Status**: Accepted

### Context
Need a consistent way to organize context files for AI assistance across projects.

### Decision
Use `.context/` directory with:
- `structure.md`: File organization and tech stack
- `rules.md`: Coding conventions and guidelines
- `decisions.md`: This file for tracking decisions

### Consequences
**Positive:**
- Centralized context information
- Easy to reference in AI conversations
- Version controlled with the project

**Negative:**
- Extra maintenance overhead
- Needs discipline to keep updated

### Alternatives Considered
- Comments in code files (rejected: too scattered)
- External wiki (rejected: not version controlled with code)