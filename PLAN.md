# PLAN: Fix OpenAI `--ai` Compatibility in `wevm/changelogs`

## Goal

Make the documented OpenAI command work as-is:

`openai api chat.completions.create -m gpt-4o`

when passed to:

`changelogs add --ai "..."`

and when used via `wevm/changelogs/check` action input `ai:`.

This plan is written so another coding agent can implement and validate the fix end-to-end.

---

## 1) Current Problem

### User-facing failure

Using the README example fails with errors like:

- `No such file or directory (os error 2)` (when `openai` executable is missing on PATH)
- `openai ... error: the following arguments are required: -g/--message` (when executable exists)
- `failed to parse changelog ai-generated: missing frontmatter` (when output is JSON, not markdown)

### Where it breaks in code

In `src/cli/add.rs` (`run_ai_generation`):

1. `ai_command` is tokenized with `split_whitespace()`.
   - This breaks quoted args and does not support shell-like escaping.
2. Prompt is sent only through stdin.
   - OpenAI `chat.completions.create` does not consume stdin as the user message.
3. stdout is treated as markdown text.
   - OpenAI CLI returns JSON, so markdown parse fails.

### Why this matters

- The README provider table currently advertises a command that does not work for most users without custom wrappers.
- The GitHub action usage (`with: ai: "..."`) becomes misleading for OpenAI.
- This creates avoidable support churn.

---

## 2) Desired Behavior

Given:

`changelogs add --ai "openai api chat.completions.create -m gpt-4o"`

`changelogs` should:

1. execute the command successfully,
2. pass the generated prompt to OpenAI in the expected format,
3. extract assistant markdown content from OpenAI JSON output,
4. parse and write `.changelog/<id>.md` successfully.

Behavior for non-OpenAI providers should remain unchanged.

---

## 3) Proposed Solution

Implement provider-aware handling for OpenAI in `run_ai_generation`, while keeping generic stdin behavior for all other providers.

### A) Robust command parsing

Replace:

- `ai_command.split_whitespace()`

With:

- `shell_words::split(ai_command)`

Rationale:

- Preserves quoted arguments.
- Avoids subtle bugs with spaces and escaping.

### B) Detect OpenAI `chat.completions.create`

Add helper logic to classify the command as:

- `OpenAiChatCompletions` or
- `Generic`.

Detection should handle at least:

- `openai api chat.completions.create ...`
- absolute-path executable variants ending with `/openai`

Optional (nice to have):

- `python -m openai api chat.completions.create ...`

### C) Prompt delivery strategy

For `OpenAiChatCompletions`:

- If no `-g` / `--message` is present, auto-append:
  - `-g user <prompt>`
- Do **not** rely on stdin for OpenAI prompt delivery.

For `Generic` commands:

- Keep existing stdin piping behavior unchanged.

### D) OpenAI output normalization

When command kind is `OpenAiChatCompletions`:

1. Parse stdout as JSON (`serde_json::Value`).
2. Extract markdown from `choices[0].message.content`.
3. If extraction fails, fall back to raw stdout to preserve debuggability.

Then continue through existing cleanup (`trim`, remove code fences) and frontmatter parsing.

### E) Keep existing error ergonomics

Preserve current API-key hint flow and non-zero exit handling.

Potential small improvement:

- If OpenAI command exits `0` but JSON parse/extraction fails, return a targeted error that includes a short stdout preview.

---

## 4) Files to Modify

1. `src/cli/add.rs`
   - refactor command parsing and execution path
   - add provider detection helper(s)
   - add OpenAI prompt injection logic
   - add OpenAI JSON output extraction helper

2. `Cargo.toml`
   - add dependency: `shell-words`
   - `serde_json` already exists and can be reused

3. `README.md`
   - keep OpenAI command example
   - add a short note that `changelogs` auto-injects prompt and extracts markdown from OpenAI JSON output

4. Tests
   - prefer adding unit tests near `src/cli/add.rs` helper functions
   - optionally add an integration test under `tests/` if command execution path coverage is needed

---

## 5) Detailed Implementation Steps

### Step 1: Add parsing dependency

In `Cargo.toml`:

- Add `shell-words = "1"` under `[dependencies]`.

Acceptance:

- Project compiles with new import available.

### Step 2: Introduce command-model helpers

In `src/cli/add.rs`, add small internal helpers:

- `parse_ai_command(ai_command: &str) -> Result<(String, Vec<String>)>`
  - uses `shell_words::split`
- `detect_ai_command_kind(cmd: &str, args: &[String]) -> AiCommandKind`
- `openai_needs_message_arg(args: &[String]) -> bool`
- `extract_openai_markdown(stdout: &str) -> Option<String>`

Use a small enum:

- `enum AiCommandKind { Generic, OpenAiChatCompletions }`

Acceptance:

- Helpers compile and are covered by unit tests.

### Step 3: Refactor `run_ai_generation` execution path

Replace current split/spawn/prompt-write flow with:

1. Parse command with `parse_ai_command`.
2. Detect command kind.
3. Build final args:
   - OpenAI + missing message: append `-g user <prompt>`
   - Otherwise unchanged
4. Spawn child process.
5. Prompt write behavior:
   - Generic: write prompt to stdin (current behavior)
   - OpenAI: skip stdin prompt write
6. Wait for output.
7. If success:
   - OpenAI: convert JSON -> markdown text
   - Generic: keep stdout as text
8. Continue with existing markdown cleanup + changelog parse/write.

Acceptance:

- Existing non-OpenAI behavior remains intact.
- OpenAI example command now creates a changelog.

### Step 4: Preserve/adjust error messages carefully

Keep current authentication hint detection intact.

If adding new parse errors, ensure messages are actionable, for example:

- `Invalid AI command: ...`
- `OpenAI output did not contain choices[0].message.content`

Acceptance:

- Failures remain human-readable and include enough context.

### Step 5: Add tests

Add unit tests for helper functions in `src/cli/add.rs` (`#[cfg(test)]` module):

1. `parse_ai_command_preserves_quoted_args`
   - input includes quoted text with spaces
2. `detect_openai_chat_completions_command`
3. `detect_generic_command`
4. `openai_needs_message_arg_true_when_absent`
5. `openai_needs_message_arg_false_when_present`
6. `extract_openai_markdown_from_json`
7. `extract_openai_markdown_returns_none_for_unexpected_shape`

Optional integration test:

- create temporary mock executable script that outputs known OpenAI-style JSON
- ensure resulting changelog parse path succeeds

Acceptance:

- `cargo test` passes.

### Step 6: Update docs

In `README.md` (Supported AI Providers section):

- Keep current OpenAI command example.
- Add a note similar to:
  - "For OpenAI chat completions, changelogs injects the prompt as a user message and extracts markdown from JSON output."

Acceptance:

- Docs and behavior align.

---

## 6) Test and Validation Plan

Run these checks in the `wevm/changelogs` repo:

1. `cargo fmt --check`
2. `cargo clippy --all-targets --all-features -- -D warnings`
3. `cargo test`

Manual validation matrix:

1. **OpenAI happy path**
   - command: `changelogs add --ai "openai api chat.completions.create -m gpt-4o" --ref origin/main`
   - expected: changelog file created

2. **OpenAI with explicit `-g` already present**
   - ensure no duplicate/incorrect arg behavior

3. **Generic provider still works**
   - command: `changelogs add --ai "echo '---\nmy-pkg: patch\n---\nFixed bug.'"`
   - expected: parse/write works as before

4. **Auth failure remains clear**
   - unset key, run OpenAI command
   - expected: API key hint message still appears

GitHub Actions smoke test (PR branch in fork or test repo):

- workflow `with: ai: "openai api chat.completions.create -m gpt-4o"`
- expected: check action generates preview content instead of failing command invocation.

---

## 7) Risks and Mitigations

### Risk: Overfitting to one OpenAI CLI output shape

Mitigation:

- parse conservative path first (`choices[0].message.content`)
- keep fallback to raw stdout
- add tests for unexpected JSON shape

### Risk: Breaking existing commands with naive parsing

Mitigation:

- use `shell_words::split`
- only special-case known OpenAI chat completions pattern
- keep default path unchanged

### Risk: Prompt injection duplication for advanced users

Mitigation:

- only auto-append `-g user <prompt>` when `-g/--message` is absent

---

## 8) Out of Scope

- Full support for every OpenAI CLI subcommand variant.
- Adding shell pipeline support inside `--ai` command strings.
- Major redesign of provider abstraction.

---

## 9) Deliverables Checklist

- [ ] `Cargo.toml` updated with `shell-words`
- [ ] `src/cli/add.rs` refactored with provider-aware AI execution
- [ ] OpenAI prompt auto-injection implemented
- [ ] OpenAI JSON -> markdown extraction implemented
- [ ] unit tests added and passing
- [ ] README updated to match real behavior
- [ ] `cargo test` / lint / fmt all passing

---

## 10) Suggested PR Metadata

Title:

`fix(add): make OpenAI --ai command work with chat.completions.create`

PR description outline:

1. Explain that README OpenAI example failed due to stdin + JSON mismatch.
2. Describe parser upgrade (`shell_words`) and OpenAI-specific adapter behavior.
3. Mention tests and docs updates.
4. Include before/after CLI examples.
