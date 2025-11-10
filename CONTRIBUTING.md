# Contributing to AI System Prompts Collection

Thank you for your interest in contributing to this collection! This guide will help you understand how to contribute effectively.

## 🎯 What We're Looking For

We welcome contributions that add value to the collection:

### ✅ Accepted Contributions

- **New AI Tool Prompts**: System prompts from AI coding assistants, IDEs, or development tools
- **Updated Prompts**: Newer versions of existing prompts
- **Tool Definitions**: JSON/YAML files defining available tools and functions
- **Documentation**: README files for specific tools or categories
- **Organization Improvements**: Better folder structure or categorization
- **Metadata**: Version numbers, dates, model information

### ❌ Not Accepted

- **Personal Prompts**: Custom prompts you created for your own use
- **Unverified Content**: Prompts without clear source attribution
- **Copyrighted Material**: Content that explicitly states it cannot be shared
- **Low-Quality Submissions**: Incomplete or poorly formatted files

## 📋 Contribution Process

### Adding New Prompts

1. **Create a Directory** for the tool if it doesn't exist
   - Use the official tool name
   - Follow existing naming conventions (capitalization, spacing)

2. **Add the Prompt Files**
   - `Prompt.txt` or `System Prompt.txt` for system prompts
   - `Tools.json` for tool definitions
   - `README.md` for additional context (optional but encouraged)

3. **Include Metadata** in filename or README:
   - Version number or date (if known)
   - Model name (e.g., "gpt-4o", "claude-sonnet-4")
   - Source information

4. **Format Consistently**
   - Use `.txt` for plain text prompts
   - Use `.json` for tool definitions
   - Use `.yaml` for YAML configurations
   - Use `.md` for documentation

### Example Directory Structure

```
NewTool/
├── README.md                 # Overview and context
├── System Prompt.txt         # Main system prompt
├── Tools.json               # Tool definitions
└── Chat Prompt.txt          # Secondary prompts (if applicable)
```

### Updating Existing Prompts

1. **Keep Old Versions** - Don't delete old versions, add new ones with dates/versions
   - Example: `Prompt 2025-11-10.txt` or `Prompt v2.0.txt`

2. **Document Changes** - Note what changed in a README or commit message

3. **Verify Accuracy** - Ensure the update is from an official source

## 🔍 Quality Guidelines

### For System Prompts

- **Complete**: Include the entire prompt, not excerpts
- **Accurate**: Verify it's the actual prompt used by the tool
- **Unmodified**: Don't edit or "improve" official prompts
- **Attributed**: Note the source and date collected

### For Tool Definitions

- **Valid JSON/YAML**: Ensure files are properly formatted
- **Complete**: Include all tool definitions, not just selections
- **Documented**: Add comments or README explaining tool purposes

### For Documentation

- **Clear**: Write concisely and clearly
- **Informative**: Provide context about the tool and prompts
- **Accurate**: Fact-check all claims and information
- **Well-Formatted**: Use proper Markdown syntax

## 📝 Commit Message Format

Use clear, descriptive commit messages:

```
Add: [Tool Name] system prompts
Update: [Tool Name] to version X.X
Fix: Formatting in [Tool Name] prompts
Organize: Restructure [Category] directory
Docs: Add README for [Tool Name]
```

## 🤝 Pull Request Process

1. **Fork the Repository**
2. **Create a Branch**: `git checkout -b add-newtool-prompts`
3. **Make Your Changes**
4. **Test**: Verify files are properly formatted
5. **Commit**: Use clear commit messages
6. **Push**: `git push origin add-newtool-prompts`
7. **Open a Pull Request**
   - Describe what you're adding
   - Explain where you got the prompts
   - Note any special considerations

## ⚖️ Legal Considerations

### Before Contributing

- **Verify Rights**: Ensure you have the right to share the content
- **Check Licenses**: Respect any licensing restrictions
- **Attribute Sources**: Always credit the original source
- **Respect IP**: Don't contribute content explicitly marked as confidential

### Our Stance

This collection is for:
- ✅ Educational purposes
- ✅ Research and analysis
- ✅ Prompt engineering learning
- ❌ Not for commercial exploitation of proprietary prompts

### If You're a Rights Holder

If you believe content should be removed:
1. Open an issue explaining your concerns
2. We'll respond within 48 hours
3. Content will be removed promptly if requested

## 🌟 Recognition

Contributors will be:
- Credited in commit history
- Recognized in the main README (for significant contributions)
- Thanked for helping the community learn

## 📧 Questions?

- **Open an Issue**: For questions or discussions
- **Start a Discussion**: For broader topics
- **Check Existing Issues**: Your question might be answered

## 🎨 Style Guide

### File Naming

- Use clear, descriptive names
- Include version/date when relevant
- Use proper capitalization
- Avoid special characters (except hyphens and underscores)

### Directory Naming

- Match official tool names
- Use title case: `Tool Name/`
- No trailing slashes in documentation

### Text Format

- Use UTF-8 encoding
- Unix line endings (LF)
- No trailing whitespace
- End files with a newline

## 🚀 Getting Started

New to contributing? Here's where to start:

1. **Read existing prompts** to understand the quality and format
2. **Check Issues** for requested prompts or improvements
3. **Start small** with a single tool or update
4. **Ask questions** if you're unsure about anything

---

Thank you for contributing to the AI System Prompts Collection! Your contributions help developers and researchers worldwide understand and improve AI-assisted development tools.

