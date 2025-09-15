# Claude Intent Commands

A powerful set of Claude Code commands that enable iterative development workflows with improved AI effectiveness and reduced complexity.

## 🎯 Overview

This project provides three essential files that transform how you interact with AI assistants in development workflows:

- **`intent.md`** - Initial intent processing command
- **`intent-clarify.md`** - Intent clarification and refinement command
- **`intent-prompt-engineer.md`** - Specialized agent definition for intent transformation

## 🚀 Why This Matters

### The Problem
Traditional AI interactions often suffer from:
- **Scope creep** - Simple requests become overly complex
- **Ambiguous requirements** - AI makes assumptions about unclear intents
- **Inefficient iteration** - Multiple back-and-forth conversations to clarify needs
- **Inconsistent outputs** - No standardized structure for complex requests
- **Lost context** - Important details get lost across conversation turns

### The Solution
These commands implement a **structured intent transformation methodology** that:

1. **Captures raw intent** without overthinking
2. **Transforms into structured prompts** using proven schemas
3. **Enables iterative refinement** without losing original scope
4. **Prevents scope creep** through validation and focus
5. **Creates executable specifications** ready for AI agent delegation

## 📋 How It Works

### 1. Express Raw Intent (`/intent`)
Start with your natural, unstructured idea:

```
/intent Make app faster
/intent Add notification system
/intent Fix authentication bugs
/intent Create user dashboard with analytics
```

The system immediately transforms this into a structured prompt with:
- **Executive Summary** - Clear project overview
- **Role & Objective** - Specific tasks and deliverables
- **Context** - Technical environment and constraints
- **Requirements** - Detailed feature specifications
- **Success Criteria** - Measurable outcomes
- **Quality Gates** - Verification checkpoints

### 2. Refine Through Clarification (`/intent-clarify`)
Add details and corrections without starting over:

```
/intent-clarify Actually I want it to focus on performance, not features
/intent-clarify Add database integration to the requirements
/intent-clarify The analytics should include real-time metrics
```

Each clarification:
- ✅ Updates only the relevant sections
- ✅ Preserves original intent and scope
- ✅ Removes addressed clarification flags
- ✅ Creates new timestamped version
- ✅ Prevents feature creep

### 3. Execute with Confidence
The final structured prompt is:
- **Ready for AI agent delegation** - Clear instructions for specialized agents
- **Properly scoped** - No ambiguity about what to build
- **Measurable** - Success criteria and quality gates defined
- **Traceable** - Timestamped versions track evolution

## 🎨 The Methodology

### Iterative Development Without Over-Complication

**Traditional Approach:**
```
Human: "Make the app faster"
AI: "I'll optimize the database, implement caching, refactor the API, update the frontend, add monitoring..."
Human: "Wait, I just meant the login page"
AI: "Let me start over..."
```

**Intent Commands Approach:**
```
Human: "/intent Make the login page faster"
AI: Creates structured prompt focused specifically on login performance
Human: "/intent-clarify I want to reduce loading time from 3s to under 1s"
AI: Updates performance targets in existing prompt
Human: Ready to execute focused optimization plan
```

### Key Benefits

1. **🎯 Laser Focus** - Prevents AI from expanding scope unnecessarily
2. **⚡ Faster Iteration** - Clarify without losing progress
3. **📊 Measurable Results** - Clear success criteria from the start
4. **🔄 Consistent Process** - Same methodology for any project size
5. **🧠 Cognitive Load Reduction** - Structured thinking eliminates decision fatigue

## 🛠️ Installation & Setup

### For Claude Code Users

1. **Copy Command Files**
   ```bash
   # Copy to your Claude Code commands directory
   cp intent.md ~/.claude/commands/
   cp intent-clarify.md ~/.claude/commands/
   ```

2. **Add Agent Definition**
   ```bash
   # Add intent-prompt-engineer agent to your system
   # (Integration depends on your Claude Code setup)
   ```

### For Other AI Platforms

The methodology is platform-agnostic. Adapt the commands to your AI tool:

- **ChatGPT** - Use as custom instructions or system prompts
- **GitHub Copilot** - Integrate into your IDE workflow
- **Custom AI Tools** - Implement the schema in your prompt templates

## 📁 File Descriptions

### `intent.md`
The primary command that transforms raw user intents into structured prompts.

**Key Features:**
- Delegates to specialized intent-prompt-engineer agent
- Applies consistent prompting schema
- Queries historical patterns via Oracle integration
- Prevents scope creep through validation
- Creates timestamped intent files

### `intent-clarify.md`
Updates existing structured prompts with user clarifications.

**Key Features:**
- Finds and updates latest intent file
- Incorporates feedback without losing original scope
- Removes addressed clarification flags
- Maintains version history with timestamps
- Preserves intent integrity

### `intent-prompt-engineer.md`
Agent definition that handles the actual intent transformation logic.

**Key Features:**
- Schema-based prompt transformation
- Oracle integration for pattern recognition
- Scope validation and creep prevention
- File management with timestamping
- Clarification workflow support

## 🔄 Workflow Examples

### Simple Feature Addition
```bash
# 1. Express intent
/intent Add dark mode toggle to settings page

# 2. AI creates structured prompt with sections:
# - Executive Summary: Add dark mode functionality
# - Requirements: Toggle component, theme persistence, etc.
# - Success Criteria: User can switch themes, preference saved

# 3. Clarify if needed
/intent-clarify Make sure it works with existing theme system

# 4. Execute with clear, focused specification
```

### Complex System Refactoring
```bash
# 1. Start with high-level intent
/intent Refactor authentication system for better security

# 2. AI structures the complex requirements
# 3. Iterative clarification
/intent-clarify Focus on JWT implementation and session management
/intent-clarify Must maintain backward compatibility
/intent-clarify Add 2FA support

# 4. Execute comprehensive but well-scoped plan
```

## 🎓 Best Practices

### Do's ✅
- Start with natural, unstructured intents
- Use clarifications to add missing details
- Review structured prompts before execution
- Trust the scope validation to prevent creep
- Leverage timestamped versions for complex projects

### Don'ts ❌
- Don't over-engineer initial intents
- Don't bypass the structured transformation
- Don't ignore clarification opportunities
- Don't execute without reviewing the final prompt
- Don't modify prompts manually outside the system

## 🤝 Contributing

We welcome contributions to improve this methodology!

### Areas for Enhancement
- Additional schema templates for different project types
- Integration guides for other AI platforms
- Workflow examples for specific domains
- Performance optimizations for large projects

### How to Contribute
1. Fork the repository
2. Create a feature branch
3. Add your improvements
4. Submit a pull request with clear description

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Inspired by structured prompt engineering methodologies
- Built for the Claude Code community
- Designed for real-world development workflows

---

**Transform your AI interactions from chaotic conversations to structured, executable specifications.**

*Start with `/intent` and watch your development workflow become more focused, efficient, and predictable.*