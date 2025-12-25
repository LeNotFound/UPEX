# UPEX (通用人设交换格式)

[English](../README.md) | [中文](README_zh.md)

**UPEX (`.ujson`)** 是一个用于在不同平台和模型之间交换 LLM（大语言模型）人设/Agent 的开放标准。

它的设计目标是 **简单**、**可读** 且 **可扩展**，作为角色创建工具、语境扮演平台（如 SillyTavern）和 AI Agent 之间的“粘合剂”。

## 为什么选择 UPEX？

*   **通用文件后缀 (`.ujson`)**：一眼即识。基于 JSON 语法，拥有明确的 Schema 校验。
*   **开发者友好**：原生支持 JSON Schema，意味着在 VS Code 中无需安装插件即可获得自动补全和校验。
*   **支持多行文本**：解决了 JSON 不支持多行字符串的痛点，允许使用字符串数组来编写长 Prompt。
*   **Schema 优先**：专为稳定性设计，易于集成到第三方工具中。

## 快速开始

一个最小的合法 `.ujson` 文件示例：

```json
{
  "spec": "upex",
  "version": "1.0",
  "character": {
    "name": "Helpful Bot",
    "description": "一个基础助手。",
    "persona_text": [
      "你是一个乐于助人的助手。",
      "你热爱编程。"
    ]
  }
}
```

查看 [examples/](../examples/) 目录获取更多复杂场景的示例。

## 技术规范

完整的技术规范请参阅 [SPEC.md](../SPEC.md) (英文)。

JSON Schema 文件位于 [schema/upex.v1.schema.json](../schema/upex.v1.schema.json)。

## 许可证

*   **规范与 Schema**：[CC0 1.0 Universal](../LICENSE-CC0) (公有领域)
*   **工具与代码**：[MIT License](../LICENSE-MIT)
