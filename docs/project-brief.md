# Sona Project Brief

## Overview

Sona is a personal, local-first voice assistant written in Go.

It allows a user to press and hold a key, speak naturally, release the key, and receive a spoken response from an AI agent.

Sona should initially operate locally without usage-based costs while preserving the ability to replace local providers with cloud providers later.

The project is also intended as a practical learning experience in:

- idiomatic Go;
- interface and package design;
- audio processing;
- HTTP provider integrations;
- structured LLM output;
- cancellation and concurrency;
- provider-neutral architecture;
- local AI inference;
- testing external integrations;
- and progressive performance optimization.

## Project identity

- Name: Sona
- Repository: `github.com/mrchriscarpenter/sona`
- Go module: `github.com/mrchriscarpenter/sona`
- CLI command: `sona`
- License: MIT
- Repository visibility: public
- Description: A local-first voice assistant in Go with pluggable STT, TTS, and LLM providers.

## Current repository state

The repository initially contains:

```text
README.md
LICENSE
.gitignore
AGENTS.md
docs/project-brief.md
```

There is no Go module or application code yet.

The project structure should emerge incrementally. Do not create the complete anticipated package hierarchy before packages have real responsibilities.

## Objective

The intended interaction is:

1. Press and hold a push-to-talk key.
2. Record microphone audio.
3. Release the key.
4. Convert speech to text.
5. Send the transcript to an AI agent.
6. Generate a textual response.
7. Determine an appropriate emotional delivery.
8. Convert the response to speech.
9. Play the audio.
10. Eventually support interruption, cancellation, and barge-in.

The first implementation should run locally. Major components must remain replaceable.

## Development environment

- Language: Go
- Platform: macOS on Apple Silicon
- Hardware: MacBook Pro with M3 Pro and 18 GB unified memory
- Local LLM runtime: Ollama
- Local speech platform: Voicebox
- Initial use: personal tool and portfolio project
- Initial distribution target: the developer’s own Mac

Prefer HTTP-based local sidecars over embedding Python or PyTorch directly into Go.

Keep model names, provider endpoints, voices, timeouts, and provider selections configurable.

Before relying on an external API contract, verify its current behavior using:

1. the installed service;
2. official documentation;
3. or upstream source code.

Do not assume model names, endpoint paths, or request schemas are permanent.

## Initial provider choices

These are initial implementation targets, not core architectural dependencies.

### Speech-to-text

- Provider: Voicebox
- Model: Whisper Turbo
- Acceleration: MLX on Apple Silicon when supported
- Initial behavior: transcribe the completed push-to-talk recording
- Streaming recognition is not required for the MVP

### AI agent

- Provider: Ollama
- Default model: `qwen3.5:9b`
- Optional low-latency model: `qwen3.5:4b`
- Preferred protocol: Ollama native API unless another choice is clearly justified
- Required eventual capabilities:
  - structured output;
  - configurable reasoning behavior;
  - optional tool calling;
  - response timing information.

Reasoning content must never be sent to TTS.

### Expressive TTS profile

- Provider: Voicebox
- Engine: Qwen3-TTS CustomVoice
- Initial model size: 0.6B
- Initial speaker: Aiden or Ryan
- Purpose: emotional delivery, tone, pacing, and prosody
- Initial default profile: expressive

Qwen CustomVoice uses preset voices rather than cloned voices.

### Voice-cloning TTS profile

- Provider: Voicebox
- Engine: Chatterbox Turbo
- Voice source: configured reference audio outside the repository
- Supported initial actions:
  - laugh;
  - chuckle;
  - cough.

- Purpose: voice identity and voice-cloning experimentation

Chatterbox may have higher latency on macOS than Qwen-based TTS.

## Architectural strategies

Sona should eventually support two distinct voice-session strategies.

### Composed voice pipeline

Sona coordinates each stage independently:

```text
Audio input
    ↓
Speech-to-text
    ↓
AI agent
    ↓
Speech planning
    ↓
Text-to-speech
    ↓
Audio playback
```

This is the initial local architecture.

The composed pipeline provides:

- provider flexibility;
- observable stage timings;
- independent substitution;
- straightforward testing;
- explicit control over cancellation;
- and easier experimentation.

### Integrated managed voice session

A future provider may own several or all of these responsibilities:

- streaming audio input;
- speech recognition;
- voice activity detection;
- turn detection;
- agent inference;
- tool calling;
- speech synthesis;
- playback streaming;
- interruption handling.

Such providers should not be forced unnaturally through separate STT, agent, and TTS interfaces.

Sona should eventually expose a higher-level voice-session boundary that can support:

- the composed local pipeline;
- and integrated real-time providers.

Do not implement a managed cloud voice provider during the initial milestones. Preserve a clean extension point and document the likely integration approach after the local architecture is proven.

## Design principles

- Local-first
- Provider-neutral
- Clear separation of orchestration and infrastructure
- Small interfaces defined at the point of use
- Explicit capabilities
- Context cancellation and deadlines
- Safe degradation for unsupported capabilities
- Testability without installed AI services
- Minimal dependencies
- Idiomatic Go
- Small packages with clear ownership
- No persistence of private data by default
- Loopback-only local networking by default
- No unrestricted shell access
- No premature distributed-system architecture
- Optimize for clarity and correctness before latency
- Retain displayed and spoken responses separately
- Avoid speculative abstractions

## Core concepts

### Turn

A turn represents one user utterance and the resulting assistant response.

A turn may contain:

- an identifier;
- recorded audio metadata;
- transcript;
- displayed assistant response;
- structured speech plan;
- generated audio metadata;
- timing measurements;
- cancellation or failure information.

A completed or cancelled turn must not continue producing audible output after a newer turn supersedes it.

### Displayed response

The full textual answer intended for terminal display.

It may include:

- Markdown;
- lists;
- code;
- tables;
- URLs;
- paths;
- detailed explanations.

### Spoken response

A speech-oriented representation derived from the displayed response.

It may:

- remove Markdown syntax;
- simplify code;
- omit raw URLs;
- shorten long explanations;
- expand abbreviations;
- restructure lists;
- summarize content that is unsuitable for literal reading.

The initial implementation may keep displayed and spoken text nearly identical. The distinction should exist in the domain model before complex speech preparation is introduced.

## Structured speech plan

The AI agent should return or be converted into a provider-neutral speech plan.

Example:

```json
{
  "segments": [
    {
      "text": "I found the source of the problem.",
      "emotion": "relieved",
      "intensity": 0.4,
      "actions": []
    },
    {
      "text": "It was the configuration file all along.",
      "emotion": "amused",
      "intensity": 0.3,
      "actions": ["chuckle"]
    }
  ]
}
```

### Initial emotion vocabulary

- neutral
- warm
- happy
- excited
- amused
- relieved
- concerned
- empathetic
- serious
- apologetic

### Initial vocal actions

- laugh
- chuckle
- cough

### Rules

- Most responses should contain no vocal action.
- Strong emotion should be uncommon.
- Intensity should be bounded from `0.0` to `1.0`.
- Unknown emotions should be rejected or converted to neutral.
- Unknown actions should be omitted.
- Provider-specific syntax must not appear in the core speech plan.
- Invalid plans must not be sent directly to TTS.
- Metadata must never be spoken literally.

### Provider translation

Qwen CustomVoice:

- Convert emotion and intensity into a natural-language instruction.
- Example: “Speak warmly and conversationally with mild relief.”

Chatterbox Turbo:

- Preserve supported vocal actions as documented inline tags.
- Use wording and punctuation to support broader emotional delivery.
- Ignore unsupported emotion controls safely.

Neutral providers:

- Speak segment text without provider-specific expression controls.

## Provider capabilities

Not every provider supports every feature.

Potential capability fields include:

- streaming input;
- streaming output;
- structured responses;
- tool calling;
- reasoning output;
- voice cloning;
- emotion instructions;
- inline vocal actions;
- cancellation;
- incremental audio;
- integrated turn detection;
- provider-owned playback.

The first implementation should not create an elaborate universal capability framework.

Start with concrete provider behavior and introduce explicit capability reporting when orchestration decisions actually depend on it.

## State model

Initial conceptual states:

```text
Idle
Recording
Transcribing
Thinking
PreparingSpeech
Synthesizing
Speaking
Failed
```

Likely successful flow:

```text
Idle
  ↓
Recording
  ↓
Transcribing
  ↓
Thinking
  ↓
PreparingSpeech
  ↓
Synthesizing
  ↓
Speaking
  ↓
Idle
```

### Failure behavior

`Failed` should likely be treated as an event or temporary state:

```text
Current state
  ↓ error
Failed
  ↓ report and clean up
Idle
```

Sona should remain usable after recoverable failures.

Fatal startup or configuration errors may terminate the process with an actionable message.

### Cancellation behavior

Every active turn should have a context that can be cancelled.

Cancellation may be caused by:

- user interruption;
- shutdown;
- provider timeout;
- new turn superseding the old turn;
- playback stop;
- unrecoverable provider failure.

When cancellation occurs:

1. Stop accepting new output from the cancelled stage.
2. Cancel downstream work.
3. Stop playback when possible.
4. Ensure obsolete audio cannot begin later.
5. release temporary resources;
6. return to a stable state.

Full barge-in is not required for the MVP, but no design choice should make it difficult later.

## MVP interaction assumptions

- Push-to-talk may initially require terminal focus.
- A global system hotkey is deferred.
- Recording completes before STT begins.
- Structured output is fully received and validated before TTS.
- Voicebox may initially own audio playback.
- Go-owned playback is deferred until cancellation and device control require it.
- One TTS profile is used for the full session.
- Speaker identities do not switch automatically between segments.
- The fake-provider vertical slice may simulate push-to-talk using Enter.

## Potential interfaces

These are design prompts, not required final interfaces:

```go
type Recorder interface {
    Record(ctx context.Context) (AudioInput, error)
}

type Transcriber interface {
    Transcribe(ctx context.Context, audio AudioInput) (Transcript, error)
}

type Agent interface {
    Respond(ctx context.Context, request AgentRequest) (AgentResponse, error)
}

type Synthesizer interface {
    Synthesize(ctx context.Context, plan SpeechPlan) (AudioOutput, error)
}

type Player interface {
    Play(ctx context.Context, audio AudioOutput) error
}
```

Questions to evaluate during implementation:

- Should recording use separate `Start` and `Stop` operations?
- Should playback cancellation rely only on context cancellation?
- Should STT or TTS return streams?
- Should the first agent API be synchronous?
- Which package consumes each interface?
- Can speech preparation initially be a pure function?
- Does telemetry initially need an interface?
- When does conversation storage become necessary?
- What higher-level abstraction fits integrated voice providers?

Do not place all interfaces in a generic shared package solely for architectural symmetry.

## Configuration

YAML is the initial preferred format because:

- the planned structure is hierarchical;
- voice profiles are naturally represented as nested mappings;
- it is approachable for a personal project;
- comments are supported;
- it is widely used for application configuration.

A future configuration may resemble:

```yaml
agent:
  provider: ollama
  endpoint: http://127.0.0.1:11434
  model: qwen3.5:9b
  context_length: 8192
  reasoning: auto
  keep_alive: 10m
  timeout: 2m

stt:
  provider: voicebox
  endpoint: http://127.0.0.1:17493
  model: whisper-turbo
  timeout: 1m

speech:
  active_profile: expressive

  profiles:
    expressive:
      provider: voicebox
      endpoint: http://127.0.0.1:17493
      engine: qwen-custom-voice
      model: 0.6B
      speaker: Aiden
      emotion_level: normal
      timeout: 2m

    cloned:
      provider: voicebox
      endpoint: http://127.0.0.1:17493
      engine: chatterbox-turbo
      voice_profile: personal-clone
      emotion_level: subtle
      timeout: 2m

privacy:
  persist_audio: false
  persist_transcripts: false
  log_content: false

telemetry:
  enabled: true
  detailed_timings: true
```

This is conceptual. The first configuration schema should contain only settings needed by implemented behavior.

The active local configuration should live outside the repository, preferably at:

```text
~/.config/sona/config.yaml
```

The repository may contain:

```text
config.example.yaml
```

with safe placeholder values.

## Tools and agent safety

Potential future tools:

- current time;
- clipboard reading;
- system status;
- calendar lookup;
- note search;
- Git repository inspection.

Requirements:

- explicit JSON schemas;
- validated arguments;
- narrow permissions;
- independent testing;
- internal provider-neutral tool-call types;
- explicit approval for destructive actions;
- no unrestricted shell execution.

Tool support is deferred until basic conversation works.

## Privacy

Sona is developed publicly but processes private local data.

Default behavior:

- do not persist recordings;
- do not persist generated audio;
- do not persist transcripts;
- do not log conversation content;
- do not expose services beyond loopback;
- do not include voice samples in the repository;
- do not include secrets in configuration examples;
- clean temporary audio files promptly;
- avoid including sensitive values in errors.

Any persistence feature must be opt-in.

## Observability

Eventually measure:

- recording duration;
- STT duration;
- model load duration;
- prompt evaluation duration;
- time to first token;
- generation tokens per second;
- total LLM duration;
- speech-plan preparation duration;
- TTS generation duration;
- playback duration;
- time from key release to first audible speech;
- provider and model names;
- cancellation reason.

Early milestones should begin with:

- total stage duration;
- provider name;
- model name;
- success or failure.

Do not log private content by default.

## Testing strategy

The central flow must be testable without real external services.

Planned fakes:

- fake recorder;
- fake transcriber;
- fake agent;
- fake synthesizer;
- fake player.

Important test categories:

- successful state transitions;
- stage failures;
- cancellation;
- timeouts;
- malformed speech plans;
- unsupported emotions;
- unsupported actions;
- configuration validation;
- stale output suppression;
- clean shutdown.

Integration tests should be opt-in.

Example distinction:

```text
Unit tests:
go test ./...

Integration tests:
SONA_INTEGRATION=1 go test -tags=integration ./...
```

The exact integration-test mechanism should be selected when the first real provider is added.

## Milestones

### Milestone 0: discovery and design

Deliverables:

- inspect repository;
- inspect Go environment;
- verify Ollama availability;
- verify Voicebox API behavior;
- identify macOS recording options;
- propose initial architecture;
- propose smallest package structure;
- identify deferred decisions;
- document major risks.

Acceptance criteria:

- no production code;
- clear phased plan;
- smallest next step identified;
- unresolved questions limited to high-value decisions.

### Milestone 1: minimal Go foundation

Deliverables:

- initialize `go.mod`;
- add `cmd/sona/main.go`;
- create the smallest useful CLI;
- establish formatting and test commands;
- avoid speculative packages.

Acceptance criteria:

```bash
go test ./...
```

succeeds, and:

```bash
go run ./cmd/sona
```

produces a small, intentional result.

Learning goals:

- Go module structure;
- `cmd` convention;
- package naming;
- basic build and test workflow.

### Milestone 2: fake-provider vertical slice

Deliverables:

- minimum domain types for one turn;
- fake STT;
- fake agent;
- fake TTS;
- fake playback;
- simulated push-to-talk;
- visible end-to-end flow;
- deterministic tests.

Acceptance criteria:

A simulated interaction produces:

1. transcript;
2. agent response;
3. validated speech plan;
4. simulated playback;
5. clear state transitions.

Learning goals:

- dependency inversion;
- small interfaces;
- orchestration;
- test fakes;
- domain modeling.

### Milestone 3: Ollama integration

Deliverables:

- Ollama HTTP adapter;
- configurable endpoint and model;
- health or readiness check;
- structured speech-plan output;
- response validation;
- separation of reasoning and final output;
- basic timing.

Acceptance criteria:

A typed request produces a valid speech plan from the configured local model.

Learning goals:

- HTTP clients;
- JSON encoding;
- provider adapters;
- structured LLM output;
- timeouts;
- external response validation.

### Milestone 4: Voicebox STT

Deliverables:

- verified Voicebox transcription request;
- file-based WAV transcription;
- provider adapter;
- configuration;
- errors and timeouts;
- opt-in integration test.

Acceptance criteria:

A known WAV file produces a validated transcript.

Learning goals:

- multipart requests;
- audio metadata;
- provider integration;
- integration testing.

### Milestone 5: expressive TTS

Deliverables:

- Qwen CustomVoice integration;
- emotion-to-instruction translation;
- known-text synthesis;
- Voicebox-owned playback initially;
- provider validation.

Acceptance criteria:

A speech plan with an emotion produces audible expressive speech.

Learning goals:

- translating provider-neutral domain data;
- TTS provider capabilities;
- synthesis latency;
- failure handling.

### Milestone 6: cloned TTS

Deliverables:

- Chatterbox Turbo integration;
- configured external voice profile;
- supported action translation;
- latency comparison with Qwen;
- privacy-safe configuration.

Acceptance criteria:

A configured cloned voice can speak a validated speech plan.

Learning goals:

- voice cloning workflows;
- provider-specific features;
- capability differences;
- privacy boundaries.

### Milestone 7: real push-to-talk

Deliverables:

- selected macOS audio-capture implementation;
- microphone permission handling;
- terminal-focused key interaction;
- complete local pipeline;
- useful status output.

Acceptance criteria:

The user can press, speak, release, and hear a response.

Learning goals:

- terminal input;
- audio capture;
- native permissions;
- lifecycle management;
- end-to-end debugging.

### Milestone 8: responsiveness and cancellation

Deliverables:

- streaming model output where useful;
- sentence or segment queue;
- earlier TTS start;
- Go-owned playback;
- cancellation;
- interruption;
- stale audio suppression;
- race and shutdown tests.

Acceptance criteria:

A current response can be interrupted without obsolete audio playing later.

Learning goals:

- goroutines;
- channels;
- contexts;
- bounded queues;
- race detection;
- coordinated cancellation.

### Milestone 9: cloud readiness

Deliverables:

- review interfaces based on actual local integrations;
- identify stable provider contracts;
- add one representative cloud adapter if useful;
- document integrated managed voice sessions;
- avoid speculative multi-provider expansion.

Acceptance criteria:

A provider can be changed through configuration and a new adapter without rewriting central orchestration.

Learning goals:

- architecture validation;
- adapter design;
- local/cloud tradeoffs;
- stable domain boundaries.

## First usable local-version acceptance criteria

A user can:

1. Start Voicebox.
2. Start Ollama.
3. Start Sona.
4. Select an expressive or cloned voice profile.
5. Press and hold a key.
6. Speak a short request.
7. Release the key.
8. See the recognized transcript.
9. Receive a response from Ollama.
10. Validate a structured speech plan.
11. Hear the selected voice profile speak the response.
12. View useful stage timings.
13. Exit cleanly without orphaned goroutines or processes.

Changing the STT, TTS, or LLM provider should require configuration and a provider implementation, not a rewrite of central orchestration.

## Primary risks

### Memory pressure

Ollama, Whisper, and TTS models may compete for 18 GB of unified memory.

Mitigations:

- choose smaller models initially;
- unload unused models;
- avoid large context windows;
- measure real memory behavior;
- avoid loading both TTS engines simultaneously;
- treat swapping and latency as observable performance constraints.

### Voicebox API instability

Voicebox is evolving.

Mitigations:

- verify endpoint behavior before implementation;
- isolate Voicebox types in provider packages;
- validate all responses;
- make endpoints configurable;
- document tested versions;
- keep integration tests opt-in.

### macOS audio capture

Terminal key handling, microphone capture, and permissions may complicate the MVP.

Mitigations:

- begin with file-based transcription;
- defer global hotkeys;
- evaluate dependencies before choosing;
- provide actionable permission errors;
- isolate native audio concerns.

### Latency

A correct but slow assistant may feel unusable.

Mitigations:

- measure every stage;
- begin with small models;
- keep responses concise;
- add streaming only after correctness;
- synthesize segments incrementally later;
- separate cold-start and warm-response measurements.

### Structured-output reliability

Local models may produce malformed JSON or unsupported metadata.

Mitigations:

- use explicit schemas;
- validate all output;
- retry or repair in a bounded way;
- fall back to neutral speech;
- preserve the raw displayed response when speech planning fails.

### Cancellation complexity

Cancellation may cross recording, HTTP requests, inference, synthesis, and playback.

Mitigations:

- propagate contexts;
- model turns explicitly;
- associate generated audio with a turn ID;
- reject output from obsolete turns;
- add cancellation incrementally;
- test shutdown and stale-output behavior.

### Public-repository privacy

Audio and transcripts may be sensitive.

Mitigations:

- ignore runtime directories;
- use external voice-sample paths;
- disable content logging by default;
- commit only safe configuration examples;
- review diffs before commits;
- use synthetic public fixtures.

## Deferred decisions

Do not decide these before implementation evidence exists:

- exact final package tree;
- global hotkey library;
- Go audio playback library;
- long-term conversation persistence;
- vector database or retrieval system;
- cloud provider selection;
- integrated real-time provider API;
- plugin loading at runtime;
- complex capability negotiation;
- web or desktop UI;
- multi-user support;
- remote deployment;
- unrestricted general-purpose tools.

## Definition of success

Sona succeeds initially when it provides a clear, understandable, locally running voice loop and the code remains easy to learn from, test, and extend.

A small, well-understood system is preferable to a feature-rich system whose architecture is difficult to explain.
