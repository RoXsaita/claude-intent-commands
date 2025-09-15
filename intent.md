# Intent Processing Command

**Purpose**: Transform raw user intents into structured, executable prompts using specialized agent. DO NOT EXECUTE THE PROMPT. YOUR ROLE WHEN GIVEN THIS COMMAND IS TO REQUEST intent-prompt-engineer to create the prompt.

## Your Exact Workflow

1. **Launch Intent Processor**:
   ```
   Use the intent-prompt-engineer agent to transform this raw intent: "<user_raw_intent>"
   ```

2. **Agent Creates**: Structured prompt saved to `.claude/intent/intent_[timestamp].md` using the Prompting Schema template

3. **Present to User**: Show the structured prompt clickable path with any [Needs Clarification] flags and include the executive summary as and what needs clarification, if any.

4. **If clarifications needed**: User can use `/intent-clarify` to provide additional details

## Key Points

- **Don't duplicate agent work** - let the specialist handle the transformation
- **Agent handles Oracle queries** - it knows when to check past patterns
- **Agent applies schema** - follows the template precisely
- **Agent prevents scope creep** - validates against original intent

## Examples

```
/intent Make app faster
/intent Add notification system
/intent Fix authentication bugs
/intent Refactor Oracle queries for better performance
```

## Success Criteria

- Raw intent becomes structured schema-based prompt
- Saved in `.claude/intent/` for review and execution
- Ready for agent delegation or clarification