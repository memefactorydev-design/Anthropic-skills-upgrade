# Five Skill Patterns with Examples

## Pattern 1: Sequential Workflow Orchestration

**Use:** Multi-step processes in specific order

**Example: skill-creator itself**
```
Step 1: User describes desired skill → Extract requirements
Step 2: Generate SKILL.md template → Include frontmatter
Step 3: Create references/ folder → Add documentation stubs
Step 4: Validate output → Check compliance
Step 5: Return skill + compliance score
```

**Implementation:**
- Explicit ordering (step numbers, not conditional branches)
- Dependencies between steps (output of step N is input to step N+1)
- Rollback instructions (if step fails, what to undo?)
- Validation at each gate

---

## Pattern 2: Multi-MCP Coordination

**Use:** Workflows spanning multiple services

**Example: Notion + Google Drive integration**
```
Phase 1: Notion (get database structure)
  → Call: databases.query()
  → Result: Page IDs, properties
  → Validation: Confirm DB exists

Phase 2: Google Drive (find matching folder)
  → Call: drive.files.list()
  → Result: Folder ID
  → Validation: Confirm folder accessible

Phase 3: Sync (create pages in Drive)
  → Call: drive.files.create() for each page
  → Result: Created file IDs
  → Return: Sync summary
```

**Implementation:**
- Clear phase separation
- Data passing between MCPs (output → input)
- Validation before proceeding to next phase
- Centralized error handling (if any phase fails, rollback all)

---

## Pattern 3: Iterative Refinement

**Use:** Outputs improve with iteration (quality-driven)

**Example: Document polish**
```
Iteration 0: Generate initial draft
  → Quality check: Grammar, structure, clarity
  → Score: 0-100
  → If <70: Refine & retry (Iteration 1)
  → If ≥70: Continue

Iteration 1: Refine based on feedback
  → Quality check again
  → If <80: Refine again (Iteration 2)
  → If ≥80: Continue

Iteration 2+: Continue until satisfied or max iterations reached
```

**Implementation:**
- Explicit quality criteria (scoring function)
- Iterative loops (know when to retry)
- Max iterations (prevent infinite loops)
- Validation scripts (deterministic, not just language guessing)

---

## Pattern 4: Context-Aware Tool Selection

**Use:** Same outcome, different tools by context

**Example: Generate report (different tools for different formats)**
```
User wants: "Create a report"

If input is spreadsheet (.xlsx, .csv):
  → Use Tool: data-processing
  → Output: HTML table

If input is documents (.pdf, .docx):
  → Use Tool: document-extraction
  → Output: Markdown summary

If input is database query result:
  → Use Tool: sql-to-report
  → Output: SQL + visualization

If no input provided:
  → Ask for clarification
```

**Implementation:**
- Clear decision criteria (if/then rules)
- Fallback options (what if no tool matches?)
- Transparent choice (explain why Tool X was selected)
- Test all branches (triggering + functional)

---

## Pattern 5: Domain-Specific Intelligence

**Use:** Specialized knowledge beyond tool access

**Example: Code review skill (embeds best practices)**
```
Step 1: Receive code
Step 2: Check against DOMAIN RULES:
  - Security: SQL injection, auth, encryption
  - Performance: N+1 queries, memory leaks
  - Testing: Coverage >80%, edge cases
  - Documentation: Docstrings, comments
Step 3: If violations found:
  - Severity level (critical, high, medium, low)
  - Rationale (why it matters)
  - Fix recommendation
  - Related standards (industry best practice)
Step 4: Generate report with:
  - Violations + severity
  - Audit trail (who reviewed, when)
  - Recommendations (prioritized)
```

**Implementation:**
- Embed domain expertise explicitly (don't assume Claude knows)
- Provide references (standards, docs, links)
- Compliance gates (enforce before action)
- Document decisions (audit trail)

---

