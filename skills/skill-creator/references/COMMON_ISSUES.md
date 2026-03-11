# Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| "Could not find SKILL.md" | Wrong filename (case/spelling) | Rename to `SKILL.md` exactly |
| "Invalid frontmatter" | YAML syntax error | Fix YAML (missing `---`, unclosed quotes) |
| "Invalid skill name" | Spaces/capitals in folder name | Use kebab-case only |
| Skill never loads | Description too vague | Add specific trigger phrases |
| Skill loads for unrelated queries | Description too broad | Narrow scope, add negative triggers |
| MCP calls fail | Tool name wrong, auth issue | Verify tool names, test MCP independently |
| Slow/expensive | Skill too large, too many skills enabled | Move docs to references/, reduce size |
| Instructions not followed | Too verbose, buried, ambiguous | Keep concise, prioritize critical instructions |

