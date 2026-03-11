# Testing Guide for Skills

## Three Testing Approaches

### 1. Manual Testing (Claude.ai) — Fast Iteration
- Test in Claude.ai directly
- Try 10–20 realistic queries
- Iterate quickly based on feedback
- Best for rapid prototyping

### 2. Scripted Testing (Claude Code) — Repeatable
- Create test case files (.txt, .csv)
- Run tests in Claude Code
- Collect results automatically
- Compare with/without skill
- Best for validation at scale

### 3. Programmatic Testing (API) — Systematic
- Use `/v1/skills` endpoint
- Automate test suites
- Monitor production performance
- Track metrics over time
- Best for production monitoring

---

## Testing Checklist

### Triggering Tests
- [ ] Obvious queries trigger the skill (e.g., "Create a design spec")
- [ ] Paraphrased queries trigger (e.g., "How do I make a design doc?")
- [ ] Unrelated queries do NOT trigger
- [ ] Success rate: ≥90% on 10–20 test queries

### Functional Tests
- [ ] Outputs are valid (grammar, structure, format correct)
- [ ] API calls succeed (MCP integration works)
- [ ] Error handling works (graceful, not crashes)
- [ ] Edge cases covered (missing inputs, invalid data, timeouts)

### Performance Tests
- [ ] Token count measured (with vs. without skill)
- [ ] API calls counted (number, retries, failures)
- [ ] Completion time measured (end-to-end duration)
- [ ] Memory usage reasonable (if applicable)

---

## When to Revise

| Signal | Problem | Solution |
|--------|---------|----------|
| Never triggers | Undertriggering | Expand description, add keywords |
| Triggers on unrelated topics | Overtriggering | Narrow scope, add negative triggers |
| Inconsistent results | Execution issue | Improve instructions, add examples |
| API calls fail | Tool integration | Verify tool names, test independently |
| Slow/expensive | Bloat | Move docs to references/, reduce size |

