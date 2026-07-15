# z-cursor-rules-vue

面向 **Vue 3 + TypeScript + Vite + Ant Design Vue + Tailwind CSS v4** 项目的 Cursor Rules 规则库，便于复制到目标项目的 `.cursor/rules/`。

## 目录结构

```text
z-cursor-rules-vue/
├── README.md                 # 本说明
├── common/
│   └── general.mdc           # 通用协作约定（始终生效）
├── vue/
│   ├── vue-core.mdc          # 技术栈、路径别名、包管理（始终生效）
│   └── vue-structure.mdc     # 页面 / 组件 / 布局拆分
├── css/
│   └── tailwind-css.mdc      # Tailwind v4 与存量 Less
└── api/
    └── api-model-auth.mdc    # API / Model / Auth 分层
```

## 规则一览

| 文件 | 作用域 | 匹配文件 |
|------|--------|----------|
| `common/general.mdc` | `alwaysApply: true` | —（全会话） |
| `vue/vue-core.mdc` | `alwaysApply: true` | —（全会话） |
| `vue/vue-structure.mdc` | 按文件 | `src/views|components|layouts/**/*.{vue,ts,less}`，`src/router/**/*.{ts,js}` |
| `css/tailwind-css.mdc` | 按文件 | `**/*.{vue,css,less}` |
| `api/api-model-auth.mdc` | 按文件 | `src/api|model|auth/**/*.{ts,js}`，以及 `src/views|components/**/*.{vue,ts}` |

## 导入到 Cursor 项目

### 1. 复制到项目规则目录（推荐）

```bash
mkdir -p your-vue-app/.cursor/rules
cp -r common vue css api your-vue-app/.cursor/rules/
```

Windows PowerShell：

```powershell
New-Item -ItemType Directory -Force -Path your-vue-app\.cursor\rules
Copy-Item -Recurse common, vue, css, api your-vue-app\.cursor\rules\
```

### 2. 导入后务必按项目调整

本库是**模板**，不是某一仓库的精确快照。复制后请检查并修改：

- **`vue-core.mdc`**：实际 UI 库、HTTP 客户端路径、包管理器命令
- **各规则 `globs`**：若目录不是 `src/views`、`src/api` 等，改成项目真实路径
- **`tailwind-css.mdc`**：全局样式文件、`@theme` 位置、是否仍有存量 Less
- **`api-model-auth.mdc`**：鉴权字段名、`skipAuth` 等价选项、存储方式

### 3. 在 Cursor 中手动添加

1. 打开目标项目 → **Cursor Settings → Rules**
2. 新建 Project Rule，或在 `.cursor/rules/` 下新建 `.mdc`
3. 粘贴内容并保留 YAML frontmatter

导入后：`general` 与 `vue-core` 始终生效；其余规则在编辑匹配文件时注入。

## Frontmatter 约定

```yaml
---
description: 规则简要说明（规则选择器中展示）
globs: "**/*.{vue,ts}"   # 按文件生效时使用；可逗号分隔多模式
alwaysApply: false       # true 时对所有会话生效（此时不必再写 globs）
---
```

- **始终生效**：跨任务协作与项目底座（`general`、`vue-core`）
- **按文件生效**：领域规则用 `globs`，避免无关上下文

## 维护说明

- 一条规则一类关注点；正文精简、可执行；避免跨文件重复堆砌
- 始终生效的规则保持短小；细节放在带 `globs` 的领域规则
- 调整匹配范围时同步更新本 README「规则一览」
