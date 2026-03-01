# OpenClaw Conversion Notes

## Overview

This document describes the conversion of the `frontend-slides` skill from Claude Code to OpenClaw.

## Date Converted

2026-03-01

## Original Source

- GitHub: https://github.com/zarazhangrui/frontend-slides
- Original Author: [@zarazhangrui](https://github.com/zarazhangrui)
- Original Platform: Claude Code

## Main Changes

### 1. Frontend Metadata (SKILL.md)

**Changed from Claude Code format to OpenClaw format:**

```yaml
# Claude Code (original)
---
name: frontend-slides
description: ...
---

# OpenClaw (converted)
---
name: frontend-slides
description: "..."  # More structured with "Use when" and "NOT for"
metadata:
  {
    "openclaw":
      {
        "emoji": "🎨",
        "requires":
          {
            "bins": ["python3"],
            "pip": ["Pillow", "python-pptx"],
          },
        "install": [...],
      },
  }
---
```

**Key additions:**
- `metadata.openclaw.emoji`: Visual identifier for the skill
- `metadata.openclaw.requires`: Declares dependencies (Python binaries and pip packages)
- `metadata.openclaw.install`: Installation instructions for dependencies

### 2. Description Field

**Updated to include "Use when" and "NOT for":**

```
Use when: user wants to build a presentation, convert a PPT/PPTX to web, or create slides for a talk/pitch.
NOT for: complex interactive web apps, data visualization dashboards, or document conversion formats other than PPT/PPTX.
```

This follows OpenClaw's convention for clearly defining when a skill should and shouldn't be used.

### 3. Tool References

**Claude Code specific → OpenClaw equivalents:**

| Claude Code | OpenClaw | Description |
|-------------|----------|-------------|
| `AskUserQuestion` | Direct interaction | OpenClaw doesn't have a structured form system; ask directly in conversation |
| Image viewing | `image` tool | Use the `image` tool to analyze user-provided images |
| File operations | `exec` + `read`/`write` | Use `exec` for commands, `read`/`write` for file I/O |
| `open` command | `exec` with `open` | Use `exec` to open HTML files in default browser |

### 4. Directory References

**Updated directory names:**

| Claude Code | OpenClaw |
|-------------|----------|
| `.claude-design/slide-previews/` | `.openclaw-design/slide-previews/` |
| `~/.claude/skills/` | `~/.openclaw/workspace-<name>/skills/` or `/usr/local/lib/node_modules/openclaw/skills/` |

### 5. Installation Instructions

**Updated README.md** to reflect OpenClaw installation:

- Removed Claude Code-specific instructions
- Added OpenClaw workspace installation
- Added global installation option (`/usr/local/lib/node_modules/openclaw/skills/`)

## What Was Preserved

✅ **Core Philosophy:**
- Zero dependencies (single HTML files)
- Show, don't tell (visual style previews)
- Distinctive design (no generic AI slop)
- Production quality code
- Viewport fitting requirements (non-negotiable)

✅ **Full Feature Set:**
- New presentation creation
- PPT/PPTX conversion
- Image processing with Pillow
- Style discovery system
- All 12+ style presets
- Animation patterns and effects

✅ **Documentation:**
- STYLE_PRESETS.md (unchanged)
- All CSS requirements
- All Python examples
- All troubleshooting guides

## What Was Adapted

🔄 **User Interaction:**
- Changed from structured forms (AskUserQuestion) to direct conversational questions
- Maintained the same flow: Context → Evaluation → Style Selection → Generation

🔄 **Tool Usage:**
- Adapted all `exec` calls to use OpenClaw's `exec` tool
- Adapted all file operations to use `read`/`write` tools
- Added `image` tool usage for multimodal image analysis

🔄 **Dependencies:**
- Declared Python dependencies in metadata
- Added Pillow to requirements (for image processing)
- Kept python-pptx (for PPT conversion)

## Testing Checklist

To verify the conversion is complete:

- [x] SKILL.md has OpenClaw-compatible metadata
- [x] Description includes "Use when" and "NOT for"
- [x] All tool references updated (exec, read, write, image)
- [x] Directory paths updated (`.openclaw-design/` instead of `.claude-design/`)
- [x] README.md updated for OpenClaw installation
- [x] Credits acknowledge original author
- [x] All files copied (SKILL.md, STYLE_PRESETS.md, README.md, LICENSE)
- [ ] Test creating a new presentation
- [ ] Test PPT conversion
- [ ] Test style previews
- [ ] Test image processing

## Future Improvements

1. **Add Example Sessions:** Document actual OpenClaw conversation flows
2. **Add Quick Start Guide:** Simple 3-step setup for new users
3. **Add Video Demo:** Show the skill in action
4. **Add Preset Gallery:** Visual showcase of all 12+ style presets
5. **Add Troubleshooting FAQ:** Common issues and solutions

## License

MIT - Original license preserved. This conversion maintains the same license.

## Contact

For issues or questions about this OpenClaw version:
- OpenClaw Community: https://discord.com/invite/clawd
- OpenClaw Docs: https://docs.openclaw.ai

For issues or questions about the original Claude Code version:
- GitHub Issues: https://github.com/zarazhangrui/frontend-slides/issues
- Original Author: [@zarazhangrui](https://github.com/zarazhangrui)
