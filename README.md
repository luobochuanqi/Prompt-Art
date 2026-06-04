# Prompt Art (已弃用)

高质量 Prompt 模板与代码规范集合，用于 AI 辅助开发场景。

## 目录结构

```
prompt-art/
├── art/                 # (预留) AI艺术创作
├── code/                # 代码规范
│   ├── backend/         # 后端代码规范
│   └── frontend/        # 前端代码规范
├── prompt-create/       # Prompt 创建指南
└── template/            # Prompt 模板
```

## 内容

### Prompt 模板

位于 `template/` 目录，提供标准化的 Prompt 文档结构：

- 元数据（版本、日期、标签、用例）
- 系统提示词
- 注意事项

### Prompt 创建指南

位于 `prompt-create/` 目录，指导如何创建结构化、可复用的 Prompt 文档。

### 代码规范

位于 `code/` 目录，包含各技术栈的最佳实践：

| 文件                                                          | 说明                                    |
| ------------------------------------------------------------- | --------------------------------------- |
| [Electron 代码规范](code/frontend/electron-code-standards.md) | Electron 开发的质量、安全与可维护性规范 |

## 使用方法

1. 参考 `template/prompt-template.md` 创建新的 Prompt 文档
2. 遵循 `prompt-create/prompt-creation-guide.md` 中的工作流程
3. 先创建英文版本，再创建中文版本（`.zh-CN.md`）

## 许可证

MIT License
