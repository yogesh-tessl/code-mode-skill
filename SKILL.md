---
name: code-mode
description: "Add a 'code mode' tool to an existing MCP server so LLMs can write small processing scripts that run against large API responses in a sandboxed runtime — only the script's compact output enters the LLM context window. Use this skill whenever someone wants to add code mode, context reduction, script execution, sandbox execution, or LLM-generated-code processing to an MCP server. Also trigger when users mention reducing token usage, shrinking API responses, running user-provided code safely, or adding a code execution tool to their MCP server — in any language (TypeScript, Python, Go, Rust, etc.)."
---

# Code Mode for MCP Servers

## Workflow

Interactive planning skill — confirm each step with the user before proceeding. Inspired by [Cloudflare Code Mode](https://blog.cloudflare.com/code-mode-mcp/) and [claude-context-mode](https://github.com/mksglu/claude-context-mode).

---

## Step 1: Understand the Existing MCP Server

Ask the user (or discover by reading their codebase):

- **Server language**: TypeScript/JavaScript, Python, Go, Rust, or other?
- **MCP framework**: XMCP, FastMCP, mcp-go, custom, etc.?
- **Which tools return large responses?** (e.g. list users, get pods, search issues)
- **What APIs do they call?** Well-known APIs (SCIM, K8s, GitHub, Stripe) are ideal
  candidates because the LLM already knows the schema.
- **What languages should the sandbox support for script execution?**
  Usually JavaScript is sufficient. Python is a common second choice.

Summarize your understanding back to the user and confirm before moving on.

---

## Step 2: Select a Sandbox

The sandbox must be **isolated from the host filesystem and network by default**
and **secure by default**. Present the user with options that match their server
language, using the reference in `references/sandbox-options.md`.

### Quick Defaults (by server language)

- **TypeScript/JS**: `quickjs-emscripten` — WASM sandbox, ~1MB, best default
- **Python**: `RestrictedPython` (lightweight) or `pyodide` (stronger WASM isolation)
- **Go**: `goja` — pure Go JS interpreter, zero CGO, used by Grafana/k6
- **Rust**: `boa_engine` (pure Rust JS) or `wasmtime` (strongest WASM isolation)

See `references/sandbox-options.md` for full comparison tables and security analysis. Present 2–3 options to the user filtered to their language. If unsure, recommend the lightest WASM-based option.

---

## Step 3: Plan the Implementation

Once the sandbox is selected, create a concrete plan with the user. The plan
should cover these components:

### 3a. Code Mode Tool

A new MCP tool (e.g. `code_mode` or `<domain>_code_mode`) that accepts:

- **`command`** or **`args`**: The underlying API call / query to execute
  (e.g. kubectl args, SCIM endpoint + params, GraphQL query)
- **`code`**: The processing script the LLM writes
- **`language`** (optional): Script language, defaults to `javascript`

The tool handler:
1. Executes the underlying API call (reusing existing logic)
2. Passes the raw response as a `DATA` variable into the sandbox
3. Runs the script in the sandbox
4. Returns only the script's stdout, plus a size measurement line:
   `[code-mode: 18.0KB -> 6.2KB (65.5% reduction)]`

### 3b. Sandbox Executor

A utility module that:
- Initializes the chosen sandbox runtime
- Injects `DATA` (the raw API response as a string) into the sandbox
- Executes the user-provided script
- Captures stdout and returns it
- Enforces a timeout (e.g. 10 seconds)
- Handles errors gracefully (script syntax errors, runtime errors)

### 3c. Wiring

- Register the new tool in the MCP server's tool list
- Optionally gate behind an env var (ask the user if they want this)

### 3d. Benchmark

A benchmark script that compares tool output size vs. code-mode output size
across realistic scenarios. See `references/benchmark-pattern.md` for the
template.

**Present the plan to the user and confirm before implementing.**

---

## Step 4: Implement

Follow the confirmed plan. Implement in this order:

1. **Install the sandbox dependency** (e.g. `npm i quickjs-emscripten`)
2. **Create the executor module** — the sandbox wrapper
3. **Create the code mode tool** — the MCP tool handler
4. **Wire it into the server** — register the tool
5. **Create the benchmark script**

Keep the implementation minimal — don't over-abstract. The executor and tool
can each be a single file.

### Reference: Minimal Executor (TypeScript + quickjs-emscripten)

```typescript
import { getQuickJS } from "quickjs-emscripten";

export async function executeCodeMode(rawData: string, script: string): Promise<string> {
  const QuickJS = await getQuickJS();
  const vm = QuickJS.newContext();
  try {
    const dataHandle = vm.newString(rawData);
    vm.setProp(vm.global, "DATA", dataHandle);
    dataHandle.dispose();

    let stdout = "";
    const logFn = vm.newFunction("log", (...args) => {
      stdout += args.map(a => vm.getString(a)).join(" ") + "\n";
    });
    const consoleObj = vm.newObject();
    vm.setProp(consoleObj, "log", logFn);
    vm.setProp(vm.global, "console", consoleObj);
    logFn.dispose();
    consoleObj.dispose();

    const result = vm.evalCode(script);
    if (result.error) {
      const err = vm.dump(result.error);
      result.error.dispose();
      throw new Error(`Script error: ${JSON.stringify(err)}`);
    }
    result.value.dispose();
    return stdout.trimEnd();
  } finally {
    vm.dispose();
  }
}
```

### Reference: MCP Tool Handler Pattern

```typescript
server.tool("code_mode", {
  command: z.string().describe("The underlying API call to execute"),
  code: z.string().describe("Processing script to run against the response"),
  language: z.enum(["javascript"]).default("javascript"),
}, async ({ command, code }) => {
  const rawResponse = await executeOriginalTool(command);
  const beforeBytes = Buffer.byteLength(rawResponse, "utf-8");
  const output = await executeCodeMode(rawResponse, code);
  const afterBytes = Buffer.byteLength(output, "utf-8");
  const reduction = ((1 - afterBytes / beforeBytes) * 100).toFixed(1);
  return {
    content: [{
      type: "text",
      text: `${output}\n\n[code-mode: ${(beforeBytes/1024).toFixed(1)}KB → ${(afterBytes/1024).toFixed(1)}KB (${reduction}% reduction)]`,
    }],
  };
});
```

### Implementation Tips

- `DATA` is always a JSON string — the script parses it (`JSON.parse(DATA)` / `json.loads(DATA)`).
- Set a default timeout (10s) and memory limit if the sandbox supports it.
- Return clear error messages on script failure — the LLM uses the error to self-correct.

---

## Step 5: Benchmark and Verify

After implementation, run the benchmark to verify code mode actually reduces
context size. Read `references/benchmark-pattern.md` for the full template.

The benchmark should:

1. **Generate or fetch realistic test data** — use faker/mock data if no live
   API is available, or hit a real endpoint if the user has one.
2. **Run each scenario through both paths:**
   - Regular tool response (full JSON)
   - Code mode with a representative extraction script
3. **Print a comparison table** showing before/after sizes and reduction %
4. **Print a total** across all scenarios

Present the benchmark results to the user. Typical expectations:
- Simple list extractions: 60–80% reduction
- Filtered queries (e.g. "only inactive users"): 90–99% reduction
- Aggregations (e.g. "count per department"): 95–99% reduction

---

## Reference Files

- `references/sandbox-options.md` — Detailed comparison of all sandbox options
  by server language, with security analysis and setup instructions
- `references/benchmark-pattern.md` — Benchmark script template and methodology
