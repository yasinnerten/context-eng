# Context Engineering Framework

A **generalized context structure** for AI-assisted development with Claude Code and other AI coding assistants.

## 🎯 Purpose

This framework helps you:
- **Maintain consistent context** across AI conversations
- **Teach AI assistants** your project structure and conventions
- **Standardize development practices** across multiple projects
- **Document architectural decisions** alongside code

## 🚀 Quick Start

### 1. Copy to Your Project

```bash
# Clone this repo
git clone https://github.com/yourusername/context-eng.git

# Copy .context folder to your project
cp -r context-eng/.context your-project/
cp -r context-eng/commands your-project/
```

### 2. Customize for Your Project

1. **Edit `.context/structure.md`**
   - Replace the template with your actual file structure
   - Fill in your tech stack
   - Document key files and their purposes

2. **Define Rules in `.context/rules.md`**
   - Add project-specific coding conventions
   - Define your team's best practices
   - List forbidden patterns

3. **Update Commands**
   - Customize `commands/generate.txt` for your common generation tasks
   - Modify `commands/execute.txt` for your typical refactoring needs

### 3. Use with AI

When working with Claude Code or other AI assistants:

```
"Check .context/structure.md to understand the project layout"
"Follow the conventions in .context/rules.md"
"Use the commands from commands/generate.txt"
```

## 📁 Framework Structure

```
context-eng/
├── .context/              # Core context files
│   ├── structure.md      # Project structure template
│   ├── rules.md          # Coding conventions & rules
│   └── decisions.md      # Architecture Decision Records
├── commands/             # Common AI commands
│   ├── generate.txt     # Code generation commands
│   └── execute.txt      # Refactoring/execution commands
├── examples/            # Example implementations
│   ├── web-app/
│   ├── api-backend/
│   └── cli-tool/
└── README.md           # This file
```

## 🎓 Context Engineering Principles

### 1. **Explicit is Better Than Implicit**
Don't assume the AI knows your conventions. Document everything.

### 2. **Keep Context Close to Code**
Store context files in the repository, version-controlled with your code.

### 3. **Update Context as You Build**
Treat `.context/` files as living documentation—update them when architecture changes.

### 4. **Reference, Don't Repeat**
Instead of re-explaining in every prompt, reference context files:
```
"Following the structure in .context/structure.md, create..."
```

### 5. **Layered Context**
- **Global**: Framework-level rules (this repo)
- **Project**: Project-specific conventions (.context/ in your project)
- **Module**: File-level comments for complex logic

## 📚 Context Engineering Best Practices

### For New Projects

1. **Start with Structure**
   ```
   "Based on .context/structure.md template, I'm building a [type] project.
   Create the initial file structure for [description]"
   ```

2. **Define Rules Early**
   ```
   "Review my .context/rules.md and suggest any missing conventions
   for a [language/framework] project"
   ```

3. **Use Command Templates**
   ```
   "Using commands/generate.txt as reference, create a new [component]"
   ```

### For Existing Projects

1. **Document Current State**
   ```
   "Analyze the codebase and generate a structure.md file
   documenting the current file organization"
   ```

2. **Extract Conventions**
   ```
   "Review the code and identify coding patterns to add to rules.md"
   ```

3. **Create ADRs**
   ```
   "Document the decision to use [technology] in .context/decisions.md"
   ```

## 🔧 Advanced Techniques

### Context Inheritance

```
project-root/
├── .context/          # Project-wide context
├── src/
│   ├── api/
│   │   └── .context/ # API-specific context
│   └── ui/
│       └── .context/ # UI-specific context
```

### Dynamic Context Updates

```bash
# Add to your git hooks
#!/bin/bash
# .git/hooks/pre-commit
echo "Reminder: Update .context/ files if structure changed"
```

### AI-Friendly Formatting

- Use **Markdown** for all context files
- Include **code examples** in rules
- Use **tables** for tech stack and file purposes
- Add **mermaid diagrams** for complex relationships

## 🌟 Benefits

### For Solo Developers
- ✅ Consistent code style across sessions
- ✅ Faster onboarding when returning to old projects
- ✅ Better AI code generation quality

### For Teams
- ✅ Shared understanding of conventions
- ✅ Reduced code review friction
- ✅ Onboarding documentation for new members
- ✅ Consistent AI assistance across team

### For Learning
- ✅ Document your learning journey
- ✅ Track architectural decisions
- ✅ Build better prompting skills

## 📖 Examples

See `examples/` directory for:
- **Web Application** (React/Vue)
- **API Backend** (Node.js/Python)
- **CLI Tool** (Go/Rust)
- **Mobile App** (React Native)

## 🤝 Contributing

Contributions welcome! Please:
1. Follow the structure in `.context/structure.md`
2. Add examples for new project types
3. Share your context engineering tips

## 📄 License

MIT License - feel free to use in your projects!

## 🔗 Resources

- [Anthropic's Prompt Engineering Guide](https://docs.anthropic.com/claude/docs/prompt-engineering)
- [OpenAI Best Practices](https://platform.openai.com/docs/guides/prompt-engineering)
- [Context Window Management](https://arxiv.org/abs/2309.17453)

---

**Pro Tip**: Start each AI conversation with:
```
"Review .context/ folder to understand project structure and conventions"
```