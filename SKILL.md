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

  This skill clones the HarmonyOS template from git@github.com:xblLab/HarmonyProjectTemplate.git,
  replaces placeholders with user-provided values, and outputs a complete project structure.
---

# HarmonyOS Project Generator

Generate a complete HarmonyOS (鸿蒙) project from a template repository.

## What this skill does

1. Asks for project name, package name (bundleName), and output directory
2. Clones the HarmonyOS template from `git@github.com:xblLab/HarmonyProjectTemplate.git`
3. Replaces template placeholders with user-provided values
4. Cleans up the `.git` directory
5. Moves the generated project to the target directory

## Parameters to collect

Ask the user for:

1. **Project Name** (required): Display name of the application
   - Example: "MyFitness", "智能健身"

2. **Bundle Name** (required): The package name for the app
   - Format: reverse domain notation (e.g., `com.example.myapp`)
   - Example: `com.mycompany.fitness`

3. **Output Directory** (optional): Where to create the project
   - Default: `./{project_name}` (current directory + project name)

## Files to modify

After cloning the template, replace the following placeholders:

### 1. `AppScope/app.json5`
- Replace `fitness.1.xxxxxx` with the user-provided bundle name

### 2. `AppScope/resources/base/element/string.json`
- Replace `ExerciseAndFitness` with the project name
- Replace `agcit_huawei_exercise_and_fitness` with a key derived from bundle name (e.g., `agcit_huawei_{app_name}`)

### 3. `products/phone/src/main/resources/base/element/string.json`
- Replace `运动健身` with the project name (in all occurrences)
- Replace `运动健身模板` with `{project_name}` (in all occurrences)
- Update `agcit_huawei_ExerciseAndFitness` to match bundle name format

### 4. `products/phone/src/main/ets/pages/StartPage.ets`
- Replace `'应用名称'` with the project name (as a quoted string)
- Replace `'应用 slogan'` with user-provided slogan or empty string

### 5. `products/phone/src/main/module.json5`
- Keep the `client_id` as `******` (user will configure later)
- Add a comment reminding user to configure client_id

## Steps

1. **Collect parameters**: Ask user for project name, bundle name, and output directory

2. **Clone template**:
   ```bash
   git clone --depth 1 git@github.com:xblLab/HarmonyProjectTemplate.git <temp_dir>
   ```

3. **Remove .git directory**:
   ```bash
   rm -rf <temp_dir>/.git
   ```

4. **Replace placeholders**:
   - Use file editing tools to replace all placeholders listed above
   - For bundle name: convert to lowercase, replace dots with underscores for keys

5. **Move to target**:
   ```bash
   mv <temp_dir> <output_directory>
   ```

6. **Report success**: Tell user the project was created at the output directory and remind them to:
   - Configure the `client_id` in `products/phone/src/main/module.json5`
   - Open the project in DevEco Studio
   - Update the app icon in `AppScope/resources/base/media/`

## Example usage

User: "创建一个鸿蒙项目"

Claude (using this skill):
- "请输入项目名称："
- "请输入包名（如 com.example.myapp）："
- "请输入输出目录（默认 ./MyApp）："

Then executes the generation steps above.
