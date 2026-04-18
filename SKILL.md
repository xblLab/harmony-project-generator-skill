---
name: harmony-project-generator
description: |
  Generate HarmonyOS (鸿蒙) projects from a template repository.

  TRIGGERS: Use this skill when the user says things like:
  - "创建一个鸿蒙项目"
  - "生成 HarmonyOS 应用"
  - "创建鸿蒙应用"
  - "新建 HarmonyOS 项目"
  - "生成鸿蒙项目"
  - "harmonyos project"
  - "harmony os app"
  - "本地空项目模板" / "使用本地空模板" / "本地空模板"（空模板且从本机目录复制，不拉远程）

  This skill clones the HarmonyOS template from a template repository (or copies a local empty template when requested),
  replaces placeholders with user-provided values, and outputs a complete project structure.

  Available templates:
  - Full template (完整模板): git@github.com:xblLab/HarmonyProjectTemplate.git - Complete project with sample pages and components
  - Empty template (空模板): git@xbl.github.com:xblLab/HarmonyEmptyProjectTemplate.git - Minimal empty project structure
  - Local empty template (本地空模板): fixed path on disk - same as empty template content, no git clone
---

# HarmonyOS Project Generator

Generate a complete HarmonyOS (鸿蒙) project from a template repository or a local empty template directory.

## What this skill does

1. Asks user to choose between **Full template** (完整模板) or **Empty template** (空模板)
2. For **empty template only**: if the user asks for **local empty template** (本地空项目模板 / 使用本地空模板 / 本地空模板), use the fixed local path below instead of cloning the remote empty repo
3. Asks for project name, package name (bundleName), and output directory
4. Obtains template via **git clone** (full / remote empty) or **directory copy** (local empty)
5. Replaces template placeholders with user-provided values
6. Cleans up the `.git` directory in the working copy
7. Moves the generated project to the target directory

## Templates

### Full Template (完整模板)
- Repository: `git@github.com:xblLab/HarmonyProjectTemplate.git`
- Complete project with sample pages, components, and configurations
- Includes: StartPage, HomePage, multiple tab pages, and fitness-related examples
- Best for: Learning from examples or starting a feature-rich app

### Empty Template (空模板) — remote
- Repository: `git@xbl.github.com:xblLab/HarmonyEmptyProjectTemplate.git`
- Minimal project structure with only essential files
- Includes: Basic entry page, minimal configuration
- Best for: Starting a clean project without sample code
- Use when the user wants empty template **without** specifying local template

### Local Empty Template (本地空项目模板)
- **Path (fixed):** `/Users/zhushijie/DevEcoStudioProjects/HarmonyEmptyProjectTemplate`
- Same role as the remote empty template: minimal empty project structure
- Use when the user explicitly says they want the **local** empty template (e.g. 使用本地空项目模板、本地空模板、不要拉远程空模板)
- **Do not** run `git clone` for the empty repo in this case; copy the directory tree from the path above

## Parameters to collect

Ask the user for:

1. **Template Type** (required): Choose the project template
   - `full` - Full template (完整模板) with sample pages and components
   - `empty` - Empty template (空模板) minimal project structure — **remote clone** unless user requests local empty (see below)
   - When the user says **本地空项目模板** / **使用本地空模板** / **本地空模板**: treat as **empty** source = **local copy** from the path above (not a separate third template type in the UI if you already asked full vs empty — interpret as empty + local source)

2. **Project Name** (required): Display name of the application
   - Example: "MyFitness", "智能健身"

3. **Bundle Name** (required): The package name for the app
   - Format: reverse domain notation (e.g., `com.example.myapp`)
   - Example: `com.mycompany.fitness`

4. **Output Directory** (optional): Where to create the project
   - Default: `./{project_name}` (current directory + project name)

## Files to modify (Full Template)

After cloning the full template, replace the following placeholders:

### 1. `AppScope/app.json5`
- Replace `fitness.1.xxxxxx` with the user-provided bundle name

### 2. `AppScope/resources/base/element/string.json`
- Replace `ExerciseAndFitness` with the project name
- Replace `agcit_huawei_exercise_and_fitness` with a key derived from bundle name (e.g., `agcit_huawei_{app_name}`)

### 3. `products/phone/src/main/resources/base/element/string.json`
- Replace `运动健身` with the project name (in all occurrences)
- Replace `运动健身模板` with `{project_name}模板` (in all occurrences)
- Update `agcit_huawei_ExerciseAndFitness` to match bundle name format

### 4. `products/phone/src/main/ets/pages/StartPage.ets`
- Replace `'应用名称'` with the project name (as a quoted string)
- Replace `'应用 slogan'` with user-provided slogan or empty string

### 5. `products/phone/src/main/module.json5`
- Keep the `client_id` as `******` (user will configure later)
- Add a comment reminding user to configure client_id

## Files to modify (Empty Template)

After cloning **or** copying the empty template (remote or local), replace the following placeholders:

### 1. `AppScope/app.json5`
- Replace default bundle name with the user-provided bundle name

### 2. `AppScope/resources/base/element/string.json`
- Replace default app name with the project name

### 3. Entry page files (e.g., `EntryAbility/pages/Index.ets` or similar)
- Replace default app name references with the project name

### 4. Module configuration files
- Update bundle name references as needed

## Steps

1. **Collect parameters**:
   - Ask user to choose template type (`full` or `empty`)
   - If **empty** and user wants **local empty template** (phrases above), set `empty_source=local`; otherwise `empty_source=remote`
   - Ask for project name, bundle name, and output directory

2. **Obtain template**:
   - **Full template:**
     ```bash
     git clone --depth 1 git@github.com:xblLab/HarmonyProjectTemplate.git <temp_dir>
     ```
   - **Empty template, remote:**
     ```bash
     git clone --depth 1 git@xbl.github.com:xblLab/HarmonyEmptyProjectTemplate.git <temp_dir>
     ```
   - **Empty template, local (用户要求使用本地空项目模板时):**
     - Verify the directory exists: `/Users/zhushijie/DevEcoStudioProjects/HarmonyEmptyProjectTemplate`
     - Copy recursively into `<temp_dir>` (not a symlink), e.g.:
       ```bash
       mkdir -p "$(dirname <temp_dir>)"
       cp -R "/Users/zhushijie/DevEcoStudioProjects/HarmonyEmptyProjectTemplate" "<temp_dir>"
       ```
     - If the path does not exist, tell the user and either fall back to remote empty clone (only if they agree) or stop

3. **Remove .git directory** (applies after clone or copy if present):
   ```bash
   rm -rf <temp_dir>/.git
   ```

4. **Replace placeholders**:
   - For **full template**: Use file editing tools to replace all placeholders listed in "Files to modify (Full Template)"
   - For **empty template**: Use file editing tools to replace placeholders listed in "Files to modify (Empty Template)"
   - For bundle name: convert to lowercase, replace dots with underscores for keys

5. **Move to target**:
   ```bash
   mv <temp_dir> <output_directory>
   ```

6. **Report success**: Tell user the project was created at the output directory and remind them to:
   - Configure the `client_id` in module configuration files if needed
   - Open the project in DevEco Studio
   - Update the app icon in `AppScope/resources/base/media/`

## Example usage

User: "创建一个鸿蒙项目"

Claude (using this skill):
- "请选择模板类型：\n  1. full - 完整模板（包含示例页面和组件）\n  2. empty - 空模板（最小项目结构）"
- "请输入项目名称："
- "请输入包名（如 com.example.myapp）："
- "请输入输出目录（默认 ./MyApp）："

User: "空模板，使用本地空项目模板"

Claude:
- Uses **local path** `/Users/zhushijie/DevEcoStudioProjects/HarmonyEmptyProjectTemplate` with `cp -R` (no `git clone` of the empty remote), then continues with placeholder replacement as for empty template.

Then executes the generation steps above based on the selected template and empty source.
