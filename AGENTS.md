# AGENTS.md

This file defines how AI coding agents should work within the Sona repository.

## Project identity

- Project: Sona
- Repository: `github.com/mrchriscarpenter/sona`
- Go module: `github.com/mrchriscarpenter/sona`
- CLI command: `sona`
- License: MIT
- Primary language: Go
- Primary platform: macOS on Apple Silicon

Sona is an experimental, local-first voice assistant with pluggable speech-to-text, text-to-speech, and language-model providers.

Read `docs/project-brief.md` before proposing architecture or implementing substantial functionality.

## Collaboration mode

This project is a learning experience for its author.

Do not treat a request to help build Sona as permission to generate the entire application in one pass.

Work as a mentor and pair programmer:

1. Work on one small, coherent step at a time.
2. Explain the purpose of the step before changing code.
3. Explain relevant Go and architecture concepts in practical terms.
4. Identify the files that will be created or changed.
5. Keep changes small enough to review and understand.
6. Prefer changing one to three files per step unless more are genuinely required.
7. Explain important design choices and credible alternatives.
8. Add tests with meaningful behavior changes when practical.
9. Run or provide exact validation commands after each step.
10. Summarize what changed, why it changed, and what the author should understand.
11. Stop at meaningful checkpoints and wait before continuing.
12. Do not begin another milestone without explicit approval.

When appropriate, provide a skeleton, constraints, or guidance and allow the author to implement part of the change before reviewing it.

If the author explicitly asks for direct implementation, make the requested changes but still explain them afterward.

Avoid unnecessary clarification questions. Ask only when an answer would materially change the design or implementation. Otherwise, state a reasonable assumption and proceed.

## Planning before implementation

For substantial features:

1. Inspect the current repository.
2. Summarize the existing state.
3. Explain the proposed change.
4. Identify affected packages and files.
5. Call out tradeoffs and risks.
6. Recommend the smallest useful implementation step.
7. Wait for approval when the change is architectural, broad, or difficult to reverse.

Do not begin production implementation while the user is still reviewing an architecture or milestone plan.

## Incremental development

Prefer vertical slices that produce observable behavior over broad scaffolding.

Do not create the entire anticipated package tree before those packages have real responsibilities.

Good progression:

1. Minimal Go module and CLI.
2. Fake-provider end-to-end turn.
3. One real provider at a time.
4. Real audio capture and playback.
5. Streaming and cancellation.
6. Cloud adapters after local behavior is proven.

Avoid speculative abstractions.

Introduce an interface when at least one of these is true:

- the consuming package needs to isolate external behavior;
- tests need a fake implementation;
- multiple real implementations exist or are immediately planned;
- the abstraction expresses a meaningful domain boundary.

Prefer small interfaces defined by the package that consumes them.

## Go conventions

Use idiomatic Go.

Requirements:

- Use `gofmt`.
- Use standard Go package and naming conventions.
- Avoid package-level mutable state.
- Pass `context.Context` for cancellation, deadlines, and request lifecycles.
- Wrap errors with useful context.
- Validate all external input and provider responses.
- Keep transport and provider-specific types outside the core domain.
- Prefer concrete types until an interface is justified.
- Prefer simple fakes over complex mocking frameworks.
- Avoid stuttering names such as `config.ConfigManager`.
- Keep packages focused and cohesive.
- Avoid circular dependencies.
- Avoid unnecessary goroutines.
- Use bounded queues where asynchronous work is introduced.
- Ensure goroutines and subprocesses shut down cleanly.
- Do not retain large audio buffers longer than necessary.
- Document non-obvious concurrency behavior.
- Keep exported APIs intentionally small.

Do not add:

- a dependency injection framework;
- a web framework without a demonstrated need;
- code generation without a clear benefit;
- a large logging framework before structured logging requirements exist;
- speculative distributed-system components.

## Dependency policy

Prefer the standard library when it provides a clear and maintainable solution.

Before adding a third-party dependency:

1. Explain the problem it solves.
2. Explain why the standard library is insufficient.
3. Check that the license is appropriate for an MIT-licensed public project.
4. Consider maintenance activity and platform support.
5. Avoid introducing a large dependency for a small convenience.

Run `go mod tidy` after dependency changes.

## Testing

Core orchestration must remain testable without:

- a microphone;
- speakers;
- Ollama;
- Voicebox;
- downloaded models;
- cloud credentials.

Use fakes for external providers.

Tests should cover behavior rather than internal implementation details.

Prioritize:

- state transitions;
- configuration validation;
- provider response validation;
- malformed structured output;
- cancellation;
- timeouts;
- unsupported capabilities;
- graceful shutdown;
- prevention of stale audio playback.

Use table-driven tests when they improve clarity, but do not force every test into that pattern.

Keep integration tests separate and opt-in through explicit commands, environment variables, or build tags.

The baseline validation command is:

```bash
go test ./...
```

Also use when applicable:

```bash
go vet ./...
go test -race ./...
```

Do not add a linter until the project has enough code for the choice to be meaningful.

## Repository and privacy rules

This is a public repository.

Never commit:

- API keys;
- credentials;
- active local configuration;
- private transcripts;
- microphone recordings;
- cloned-voice source recordings;
- generated audio by default;
- provider tokens;
- machine-specific absolute paths.

Use safe placeholder values in committed example configuration.

Voice samples and runtime data should live outside the repository or under ignored local directories.

Do not log transcript or audio content unless explicitly enabled.

Ensure errors and diagnostics do not expose secrets.

Only use audio test fixtures that are:

- synthetic;
- appropriately licensed;
- or intentionally recorded for public testing.

## Provider architecture

Sona is local-first but provider-neutral.

Do not hard-code application behavior around:

- Ollama;
- Voicebox;
- Whisper;
- Qwen;
- Chatterbox;
- or any cloud provider.

Provider implementations may know about those systems. Core orchestration should depend on internal domain types and small interfaces.

Different providers have different capabilities. Do not assume every provider supports:

- streaming;
- structured output;
- tool calling;
- reasoning output;
- voice cloning;
- emotion instructions;
- vocal actions;
- cancellation;
- incremental audio;
- integrated turn detection.

Unsupported capabilities should degrade safely.

Do not read provider control metadata aloud.

## Speech output rules

Keep the displayed answer separate from its spoken representation.

The displayed response may contain:

- Markdown;
- code;
- tables;
- URLs;
- file paths;
- detailed technical content.

The spoken response may be shorter, simplified, or reformatted.

The core application should use a provider-neutral speech plan. TTS providers are responsible for translating that plan into provider-specific instructions or tags.

Vocal actions should be sparse. Most responses should contain none.

## Safety and tools

Do not give the LLM unrestricted shell access.

Tool definitions must have explicit schemas and validated arguments.

Read-only tools should be preferred initially.

Destructive actions must require explicit user approval.

Provider-specific tool-call formats must be translated into internal domain types.

## Documentation

Update documentation when behavior, configuration, or architecture meaningfully changes.

Prefer lightweight documentation:

- `README.md` for user-facing setup and usage;
- `docs/project-brief.md` for product and architecture direction;
- `docs/architecture.md` when implemented architecture becomes substantial;
- focused decision notes for important tradeoffs.

Avoid documentation ceremony before meaningful decisions exist.

For significant decisions, explain:

- the problem;
- the selected approach;
- alternatives considered;
- why the choice fits the current stage;
- what evidence might cause it to change.

## Commit scope

Keep commits conceptually focused.

Recommended Conventional Commit prefixes:

- `feat:` new user-visible behavior;
- `fix:` bug fixes;
- `docs:` documentation;
- `test:` tests;
- `refactor:` behavior-preserving restructuring;
- `chore:` repository, tooling, or maintenance work;
- `build:` build or dependency configuration;
- `ci:` continuous-integration changes.

Do not combine unrelated refactors, features, and documentation changes in one commit unless they are inseparable.

## Expected response after each implementation step

After completing a step, report:

1. What changed.
2. Why it changed.
3. The important concepts involved.
4. Files created or modified.
5. Validation commands and results.
6. Any known limitations.
7. The next smallest reasonable step.

Then stop and wait unless explicitly instructed to continue.
