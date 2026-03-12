# HarmonyOS Project Generator Skill

A Claude Code Skill for generating HarmonyOS (鸿蒙) projects from a template repository.

## Overview

This skill enables Claude to quickly generate complete HarmonyOS projects by:
- Cloning a template repository
- Replacing placeholders with user-provided values
- Setting up the project structure ready for development

## Installation

1. Copy this skill to your Claude Code skills directory:
   ```bash
   cp -r harmony-project-generator-skill ~/.claude/skills/harmony-project-generator
   ```

2. Restart Claude Code or reload skills

## Usage

Simply say any of the following to trigger the skill:
- "创建一个鸿蒙项目"
- "生成 HarmonyOS 应用"
- "创建鸿蒙应用"
- "新建 HarmonyOS 项目"
- "生成鸿蒙项目"
- "harmonyos project"
- "harmony os app"

## What Gets Generated

The skill will ask for:
1. **Project Name** - Display name of your application
2. **Bundle Name** - Package name (e.g., `com.example.myapp`)
3. **Output Directory** - Where to create the project (optional)

Then it will:
1. Clone the template from `git@github.com:xblLab/HarmonyProjectTemplate.git`
2. Replace all placeholders with your values
3. Clean up and move to the target directory

## Modified Files

- `AppScope/app.json5` - App bundle name
- `AppScope/resources/base/element/string.json` - App name
- `products/phone/src/main/resources/base/element/string.json` - Display strings
- `products/phone/src/main/ets/pages/StartPage.ets` - Start page content
- `products/phone/src/main/module.json5` - Module configuration

## Template Source

The template is sourced from:
- Repository: `git@github.com:xblLab/HarmonyProjectTemplate.git`

## Post-Generation Steps

After generating the project, remember to:
1. Configure the `client_id` in `products/phone/src/main/module.json5`
2. Open the project in DevEco Studio
3. Update the app icon in `AppScope/resources/base/media/`

## License

MIT
