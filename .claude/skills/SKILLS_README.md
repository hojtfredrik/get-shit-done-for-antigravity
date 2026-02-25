# Claude Skills Configuration

This directory contains Claude skills and MCP servers for the Adamiro project.

## Installed Skills

### 1. UI/UX Pro Max
**Location:** `.claude/skills/ui-ux-pro-max-skill/`
**Type:** Claude Skill
**Status:** ✅ Active

An AI-powered design intelligence skill that provides:
- 67 UI styles (Glassmorphism, Brutalism, Minimalism, etc.)
- 96 color palettes for various industries
- 57 font pairings with Google Fonts
- 100 industry-specific reasoning rules
- 13 tech stack support (React, Vue, Next.js, SwiftUI, Flutter, etc.)

**Usage:**
Simply request UI/UX work naturally in your prompts:
- "Build a landing page for my SaaS product"
- "Design a dashboard with glassmorphism style"
- "Create a pricing grid for fintech"

The skill is already integrated and available through the Skill tool with name `ui-ux-pro-max`.

### 2. n8n-MCP
**Location:** `.claude/skills/n8n-mcp/`
**Type:** MCP Server
**Status:** ✅ Installed, Configure as needed

A Model Context Protocol server that provides AI access to n8n's workflow automation:
- 1,084 n8n nodes (537 core + 547 community)
- Node properties with 99% coverage
- 2,709 workflow templates
- Real-world configuration examples

**Configuration for Claude Desktop:**

Add to `claude_desktop_config.json`:

**Basic (documentation only):**
```json
{
  "mcpServers": {
    "n8n-mcp": {
      "command": "npx",
      "args": ["n8n-mcp"],
      "env": {
        "MCP_MODE": "stdio",
        "LOG_LEVEL": "error",
        "DISABLE_CONSOLE_OUTPUT": "true"
      }
    }
  }
}
```

**Full (with n8n management - for Adamiro):**
```json
{
  "mcpServers": {
    "n8n-mcp": {
      "command": "npx",
      "args": ["n8n-mcp"],
      "env": {
        "MCP_MODE": "stdio",
        "LOG_LEVEL": "error",
        "DISABLE_CONSOLE_OUTPUT": "true",
        "N8N_API_URL": "YOUR_N8N_INSTANCE_URL",
        "N8N_API_KEY": "YOUR_N8N_API_KEY"
      }
    }
  }
}
```

**Config file locations:**
- **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`
- **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Linux**: `~/.config/Claude/claude_desktop_config.json`

**Alternative: Local Development**

If you need to modify the n8n-mcp source:

```bash
cd .claude/skills/n8n-mcp
npm install
npm run build
npm start
```

## Usage Notes

### For Adamiro Project
Both skills are particularly valuable for Adamiro:

1. **UI/UX Pro Max**: Use for designing the WordPress theme and plugin UI components. The skill understands the HubSpot-inspired premium SaaS aesthetic mentioned in CLAUDE.md.

2. **n8n-MCP**: Essential for working with Adamiro's n8n integration. Use it to:
   - Build workflows for Mia, Coppy, Tindra, Max, Mentor, and Inner Circle modules
   - Access n8n node documentation
   - Get workflow templates
   - Manage n8n integrations

### For Antigravity Project
Create a symlink or reference to these skills in the antigravity project:

```bash
cd /path/to/antigravity/.claude
ln -s ../../dev/.claude/skills skills
```

Or create an antigravity-specific skills directory with references.

## Updating Skills

### UI/UX Pro Max
```bash
cd .claude/skills/ui-ux-pro-max-skill
git pull origin main
```

### n8n-MCP
```bash
cd .claude/skills/n8n-mcp
git pull origin main
npm install
npm run build
```

## Support & Documentation

- **UI/UX Pro Max**: https://uupm.cc
- **n8n-MCP**: https://github.com/czlonkowski/n8n-mcp
