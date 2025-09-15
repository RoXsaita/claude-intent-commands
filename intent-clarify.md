# Intent Clarification Command

**Purpose**: Update existing structured prompts with user clarifications and feedback.

## Your Exact Workflow

1. **Find Latest Intent**: Instruct intent-prompt-engineer to find the most recent timestamped file in `.claude/intent/`

2. **Launch Intent Processor**:
   ```
   Use the intent-prompt-engineer agent to update the existing structured prompt with these clarifications: "<user_clarifications>"
   ```

3. **Agent Updates**: The agent will:
   - Read the latest intent file
   - Incorporate user clarifications
   - Update only affected sections
   - Save updated version with new timestamp
   - Remove [Needs Clarification] flags that were addressed

4. **Present Updated Spec**: Show user the refined structured prompt

5. **Final Check**: "Does the updated prompt capture your clarifications correctly?"

## Usage Examples

```
/intent-clarify Actually I want it to focus on performance, not features
/intent-clarify Add database integration to the requirements
/intent-clarify 1) "response to question 1 that needs clarification" 2) "response to question 2 that needs clarification"
```

## Success Criteria

- Existing prompt updated with clarifications
- Original intent preserved
- No scope creep introduced
- Ready for execution