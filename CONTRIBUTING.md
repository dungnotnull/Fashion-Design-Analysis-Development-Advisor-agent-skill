# Contributing to Fashion Design Analysis Advisor

Thank you for your interest in contributing! This document provides guidelines for contributing to the Fashion Design Analysis Advisor skill.

---

## Contribution Guidelines

### Code of Conduct

Be respectful, inclusive, and collaborative. We welcome contributors from diverse backgrounds and experience levels.

### Types of Contributions

We welcome contributions in these areas:

- **Bug fixes**: Report and fix issues
- **New frameworks**: Add additional design methodologies
- **Tool development**: Create new analysis tools
- **Template expansion**: Add output templates for new use cases
- **Documentation**: Improve existing documentation
- **Test cases**: Add diverse test scenarios
- **Translation**: Language localization
- **Examples**: Add usage examples

---

## Getting Started

### Development Setup

1. **Fork the repository**
   ```bash
   # Fork on GitHub, then clone your fork
   git clone https://github.com/your-username/fashion-design-analysis-advisor.git
   cd fashion-design-analysis-advisor
   ```

2. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make your changes**
   - Edit files following existing patterns
   - Add test cases for new functionality
   - Update documentation as needed

4. **Test your changes**
   - Add test cases to `evals/evals.json`
   - Verify changes work as expected
   - Check documentation accuracy

5. **Submit pull request**
   ```bash
   git add .
   git commit -m "Description of changes"
   git push origin feature/your-feature-name
   ```

---

## Development Standards

### Code Style

- **Markdown**: Use consistent markdown formatting
- **JSON**: Validate JSON against schemas before committing
- **Documentation**: Follow existing documentation patterns
- **Comments**: Add clear comments for complex logic

### File Naming

- Use lowercase with hyphens: `color-theory-palettes.md`
- Reference files: `{framework}-theory.md` or `{framework}-methodology.md`
- Tools: `{tool-name}.md` in `scripts/tools/`
- Templates: `{purpose}-{format}.md` in `assets/templates/`

### Documentation Standards

When adding new frameworks, tools, or templates:

1. **Add to SKILL_REGISTRY.md**: Document the new component
2. **Update README.md**: Add to appropriate sections
3. **Create reference file**: For frameworks, include methodology
4. **Add test cases**: Test the new functionality
5. **Update CHANGELOG.md**: Record the addition

---

## Adding New Frameworks

### Framework Template

When adding a new framework, follow this structure:

```markdown
# Framework Name — Fashion Analysis Framework

> Source foundation: [Citations]

This reference operationalizes [framework description] for [purpose].

---

## Core Concepts

[Define key concepts and terminology]

---

## Framework Methodology

[Step-by-step explanation of how to apply the framework]

---

## Analysis Framework

[Structured approach for analysis]

---

## Integration with Other Frameworks

[How this framework connects to others]

---

## Key Terms

| Term | Definition |
|------|------------|
| **Term 1** | Definition |
| **Term 2** | Definition |

---

## For Further Reference

[Links to related framework files]
```

### Framework Requirements

- Grounded in established theory or industry practice
- Include source citations where applicable
- Provide clear application methodology
- Connect to other frameworks
- Include key terms glossary

---

## Adding New Tools

### Tool Template

When adding a new tool, follow this structure in `scripts/tools/tool-definitions.md`:

```markdown
### Tool: tool_name

**Purpose**: [Clear description of what tool does]

**Input Schema**:
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Tool Name",
  "type": "object",
  "properties": {
    "parameter": {
      "type": "string",
      "description": "Parameter description"
    }
  },
  "required": ["parameter"]
}
```

**Output Schema**:
```json
{
  "type": "object",
  "properties": {
    "result": {
      "type": "string"
    }
  }
}
```

**Execution Handler**: [Description of processing logic]
```

### Tool Requirements

- Clear purpose and description
- JSON Schema input validation
- JSON Schema output structure
- Execution handler description
- Integration with reference files
- Timeout specification

---

## Adding Test Cases

### Test Case Template

Add test cases to `evals/evals.json`:

```json
{
  "id": 8,
  "name": "test-case-name",
  "prompt": "User's task prompt",
  "expected_output": "Description of expected result",
  "files": [],
  "frameworks": ["framework1", "framework2"],
  "template": "template-name",
  "assertions": [
    {
      "name": "assertion_name",
      "description": "What this assertion checks",
      "check_type": "content_includes",
      "expected_value": "expected_value"
    }
  ]
}
```

### Test Case Requirements

- Clear, descriptive name
- Realistic user prompt
- Detailed expected output
- Framework specification
- Template specification
- Specific assertions with checkable conditions

---

## Documentation Updates

When making changes, update documentation:

1. **SKILL_REGISTRY.md**: Add new components
2. **README.md**: Update feature lists
3. **CHANGELOG.md**: Record changes
4. **This file**: Update contribution guidelines if needed

---

## Pull Request Process

### Before Submitting

1. **Test thoroughly**: Ensure changes work as expected
2. **Document updates**: Update all relevant documentation
3. **Add test cases**: Test new functionality
4. **Check formatting**: Ensure consistent formatting

### Pull Request Template

```markdown
## Description
[Clear description of changes]

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Test case addition
- [ ] Other (please describe)

## Testing
[How you tested the changes]

## Documentation
[What documentation you updated]

## Checklist
- [ ] Code follows project style guidelines
- [ ] Self-reviewed the code
- [ ] Commented complex code
- [ ] Updated documentation
- [ ] Added test cases
- [ ] All tests pass
```

---

## Review Process

### What We Look For

- **Clarity**: Clear, well-documented changes
- **Consistency**: Follows existing patterns
- **Testing**: Adequate test coverage
- **Documentation**: Complete and accurate
- **Value**: Meaningful improvement to the skill

### Timeline

We aim to review pull requests within 1-2 weeks. Complex changes may take longer.

---

## Getting Help

### Questions?

- **GitHub Discussions**: Start a discussion
- **GitHub Issues**: Report bugs or request features
- **Email**: your-email@example.com

### Resources

- `SKILL.md`: Main skill documentation
- `SKILL_REGISTRY.md`: Complete technical documentation
- `README.md`: Project overview
- `CLAUDE.md`: Operating instructions

---

## Recognition

Contributors will be recognized in:

- `CONTRIBUTORS.md`: List of contributors
- Release notes: Notable contributions
- Documentation: Attribution for significant contributions

---

## License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

**Thank you for contributing to the Fashion Design Analysis Advisor!**

Together we're building better tools for fashion design education and practice.
