# UPEX v1.0 Specification

**Version:** 1.0
**Status:** Draft
**Extension:** `.ujson`
**MIME Type:** `application/upex+json` (Proposed)

## 1. Introduction

The Universal Personality Exchange Format (UPEX) is a JSON-based standard for defining Large Language Model (LLM) characters and agents. It aims to unify the fragmented landscape of character cards (V1/V2), JSON dumps, and platform-specific formats into a single, interoperable standard.

## 2. File Structure

A valid UPEX file MUST be a valid JSON object with the following top-level keys:

| Field | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `spec` | String | **Yes** | Must be exactly `"upex"`. |
| `version` | String | **Yes** | The version of the spec, e.g., `"1.0"`. |
| `meta` | Object | No | Metadata about the file (author, license, etc.). |
| `character` | Object | **Yes** | The core character definition. |
| `custom` | Object | No | Vendor-specific extensions. |

## 3. The `character` Object

This is the heart of the format.

### 3.1. Core Fields

*   **`name`** (string, required): The display name of the character.
*   **`description`** (string, required): A short, one-line summary.
*   **`persona_text`** (string | string[]): The main instruction/prompt defining the character's personality.
    *   *Note:* If an array is provided, parsers MUST join elements with a newline character (`\n`).
*   **`greeting`** (string | string[]): The first message sent by the character.
*   **`system_prompt`** (string | string[]): Technical instructions for the model (e.g., "Write in markdown", "Do not use emojis").

### 3.2. Examples

The `examples` field is an array of dialogue examples to guide the model's style.

Each item in the array can be:

**Type A: Object (Explicit)**
```json
{
  "user": "Hello",
  "char": "Hi there!"
}
```

**Type B: Array (Shorthand)**
```json
["Hello", "Hi there!"]
```
*Index 0 is user, Index 1 is character.*

## 4. Extensions

Tools utilizing UPEX MAY store proprietary data in the `custom` object. Keys should be namespaced to avoid collision (e.g., `silly_tavern`, `oobabooga`).

```json
"custom": {
  "my_app": {
    "render_mode": "3d"
  }
}
```

## 5. Schema Validation

Implementers SHOULD use the official JSON Schema provided in `schema/upex.v1.schema.json` to validate files.

```
