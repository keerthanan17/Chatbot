# 🧠 Chatbox VS Code Extension

A lightweight and interactive chat panel in VS Code that integrates with [Ollama](https://ollama.com/) and supports custom **tool calls** like `plusOne`, `reverseString`, and `countWords`.

---

## 🚀 Features

- Chat with Ollama from a panel on the right
- White background, black text (clean look)
- Custom **tool call support** via functions in `tools/toolFunctions.js`
- Simple extension structure using plain JavaScript
- Works offline (with mocked Ollama responses)

---

## 🧰 Available Tool Calls

| Tool Function   | Example Prompt                     | Result                       |
|----------------|-------------------------------------|------------------------------|
| `plusOne`       | `plusOne of [9, 9, 9]`             | `[1, 0, 0, 0]`               |
| `reverseString` | `reverse the word keerthana`       | `"anahtreek"`                |
| `countWords`    | `countWords in a sentence`         | `4` (or whatever the count)  |

These tools are defined inside:  
📁 `tools/toolFunctions.js`

---

## 📦 Folder Structure

