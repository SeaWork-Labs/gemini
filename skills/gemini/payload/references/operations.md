## 具体操作（API / CLI / 连接）

> 来源：Gemini CLI 官方文档（`https://ai.google.dev/`）与 `gemini --help`。核对日期 2026-10-01。

### 前置

- 安装 `gemini`：macOS `brew install gemini-cli`；或 `npm i -g @google/gemini-cli`。
- 首次需登录：**交互式**跑一次 `gemini`，按提示完成登录流程后再用无头模式。

### 关键坑：位置参数 ≠ 单次提示

- **裸写位置文本会进入交互模式**（不是一次性问答）。
- 要一次性问答，**必须**用 `-p` / `--prompt`。

```bash
gemini -p "Answer this question..."            # 正确：一次性
gemini "Answer this question..."               # 错误：进交互模式
```

### 常驻用法

```bash
gemini -m <model> -p "Prompt..."                       # 指定模型
gemini -p "Return JSON" --output-format json           # 结构化输出
cat notes.md | gemini -p "Summarize"                   # stdin 会追加到 -p
```

### 扩展 / 技能 / 钩子 / MCP

```bash
gemini --list-extensions
gemini extensions <command>
gemini skills <command>
gemini hooks <command>
gemini mcp <command>
```

### 失败排查

- **提示需要认证**：回到交互模式跑一次完成登录；无头调用不会替你走登录流程。
- **输出不是预期的 JSON**：确认加了 `--output-format json`，并检查模型是否可解析你的 schema 要求。
- 管道内容没被读到：stdin 是**追加**到 `-p` 文本之后的，若提示词依赖文件内容，请把指令写在 `-p` 里、文件交给 stdin。

### 呈现约定

- 一次性调用适合"取一个答案/一段摘要"，不要用它承接多轮对话。
- 涉及调用外部模型计费时，先说明成本与额度再执行。
