---
title: Change Log
description: Project change notes for llm-microsoft-foundry
author: Microsoft
ms.date: 2026-12-18
ms.topic: reference
---

## 2026-12-18 - 0.4.1

Fixed structured chat content handling for Mistral thinking responses:

* Normalize text and thinking blocks in sync and async chat responses,
  with and without streaming
* Emit thinking as LLM reasoning so `--hide-reasoning` controls its display
* Preserve answer text from mixed blocks and ordinary string responses
* Prevent response assembly and logging crashes, including subsequent chat turns
* Report unsupported or malformed content blocks as explicit errors

## 2026-11-29 - 0.4.0

Added asynchronous chat models for compatibility with `datasette-llm` and
Datasette Agent.

The plugin now:

* Registers matching synchronous and asynchronous chat models with the same
  model IDs, aliases and opt-in tool and vision capabilities
* Supports asynchronous streaming, tool-call fragments and conversation history
* Uses asynchronous HTTP and moves blocking Entra token acquisition off the
  event loop
* Preserves explicit API errors, malformed tool-argument validation and
  `max_completion_tokens` retries for asynchronous requests
* Documents installation in Datasette's own Python environment and agent setup

Authentication remains keyless through `DefaultAzureCredential`. Existing CLI
chat behavior is preserved; decision models remain synchronous and do not
support agent conversations or tools.

## 2026-10-19

Implemented tool calling for chat deployments configured with
`supports_tools: true`.

Previously the plugin accepted the `--tools` flag but never sent tool
definitions to Foundry or read tool calls from its responses, so prompts using
`--tool` returned plain text.

The plugin now:

* Sends selected LLM tools as OpenAI-style function tools
* Registers tool calls from streaming and non-streaming responses with LLM
* Assembles streamed tool-call fragments by index, including parallel calls
* Sends assistant tool calls and `role=tool` results back to Foundry so LLM's
  tool loop and `llm -c` conversations keep the full history
* Raises a clear error when Foundry returns malformed tool-call arguments

Tools run locally through LLM. The minimum LLM version is now 0.32, the first
release with the `Prompt.messages` history and `llm.parts` types that carry
tool calls and tool results between turns.

## 2026-10-12

Added support for decision model deployments such as
`Microsoft-Decision-1`.

The plugin now:

* Configures deployments as either `chat` or `decision`
* Sends decision requests to the Microsoft provider's `systemone` endpoint
* Accepts complete JSON requests or state text with a `questions` option
* Returns typed decision answers as JSON
* Records decision token usage in LLM response metadata
* Caches Entra tokens separately for chat and decision scopes

Existing model configurations continue to use the chat API by default.

## 2026-08-10

Added compatibility handling for models that reject `max_tokens`.

When a request fails with a Foundry 400 error indicating that `max_tokens`
is unsupported and `max_completion_tokens` must be used, the plugin now
retries the request once with `max_completion_tokens`.

This behavior is applied to both streaming and non-streaming requests.

### Why this change

Some Foundry model endpoints return:

* `unsupported_parameter`
* `param: max_tokens`
* Guidance to use `max_completion_tokens`

Before this update, those requests failed even though a compatible parameter
was available.

### Result

Existing commands that pass `-o max_tokens` continue to work for those models
without requiring command changes.
