# Provider/API reference

[User guide](../README.md) · [Support evidence and limitations](support-and-probes.md#known-evidence-limitations)

Package eligibility means the extension may operate on a route. It does **not** establish model support, account access, authentication compatibility, field delivery, or the tier actually served.

## Route eligibility

The package uses an explicit provider/API allowlist:

| Pi provider ID | Allowed API IDs | Notes |
| --- | --- | --- |
| `openai` | `openai-responses`, `openai-completions` | Model-specific fast/priority, flex, and ultrafast availability. |
| `openai-codex` | `openai-codex-responses` | Legacy ChatGPT route; public API-key documentation does not establish OAuth support. |
| `openrouter` | `openai-completions`, `openai-responses`, `anthropic-messages` | Routing and fallback may change the served tier. |
| `xai` | `openai-completions`, `openai-responses` | Priority is model/account-dependent. |
| `groq` | `openai-completions` | The package covers `auto`/`flex`; Groq's `on_demand`/`performance` are not selectable yet. |

Unlisted providers, custom provider aliases, mismatched APIs, and missing APIs are blocked. An OpenAI-compatible API name alone does not enable a provider. There is no config override.

When a blocked route is selected:

- All package commands/aliases refuse execution; names can remain visible in Pi, but argument completions are disabled.
- Status is hidden, and support prompts, probes, and tier injection are disabled.
- Default-file initialization is deferred. Stored settings and non-preset records are retained; bulk maintenance skips blocked/unresolved-API records. Startup retirement of old preset data still runs.
- A running probe is cancelled when its selected model/API changes, without saving partial results.

This does not block ordinary Pi requests or strip fields supplied by Pi/other extensions.

## OpenRouter routing

OpenRouter accepts the same top-level `service_tier` request field across Chat Completions, Responses, and Messages. Tier availability depends on the model and upstream endpoint. For example, OpenRouter's `priority` and `fast` aliases can select OpenAI Fast or a supported Claude Fast endpoint. Claude's native API controls Fast with `speed`. Check the model's endpoint list for its available tiers. [OpenRouter service tiers](https://openrouter.ai/docs/guides/features/service-tiers)

`priority` can fall back to a default endpoint, and `ultrafast` tries priority before default. `flex` has a price-bounded fallback when Flex endpoints exist. With no Flex endpoint in the eligible pool, the request follows ordinary routing at standard rates. The extension's commands set `service_tier`. Restricting routing to a specific tier endpoint uses a separate OpenRouter setting such as `provider.only` with `openai/fast`. [OpenRouter routing rules](https://openrouter.ai/docs/guides/features/service-tiers#how-routing-works)

The reported tier is top-level `service_tier` on Chat Completions and Responses and `usage.service_tier` on Messages. Messages reports the base tier as `standard`, while the other two report `default`. The support map records Probe results for the Pi provider, model, API, and auth mode. OpenRouter can select a different upstream endpoint on the next request. [OpenRouter response formats](https://openrouter.ai/docs/guides/features/service-tiers#api-response-differences) · [Probe evidence](support-and-probes.md#provider-response-evidence)

## Why native routes remain blocked

| Pi provider/API | Required distinction |
| --- | --- |
| `anthropic` / `anthropic-messages` | Native Messages request tiers are `auto` and `standard_only`. Fast mode uses separate `speed: "fast"`; response labels such as `standard`, `priority`, and `batch` are not request enums. |
| `google` / `google-generative-ai` | The GenerateContent SDK uses `config.serviceTier`, which serializes to REST `serviceTier`. |
| `google-vertex` / `google-vertex` | Vertex Flex and Priority PayGo use the `X-Vertex-AI-LLM-Shared-Request-Type` request header. The response reports the traffic type in `usageMetadata.trafficType`. |
| Gemini Interactions | Its top-level `service_tier` supports `standard`, `flex`, and `priority`. Pi's Google provider uses GenerateContent. |
| `amazon-bedrock` / `bedrock-converse-stream` | Converse uses `serviceTier: { type: "..." }`. InvokeModel uses a separate header. Provider-specific candidates include `reserved`. |

Restoring these routes requires adapters, provider/API-specific probe candidates, serialization tests, and served-tier evidence. [Implementation plan](https://github.com/luxmargos/pi-provider-service-tier/blob/main/TODO.md)

## OpenAI fast and ultrafast

The public OpenAI API documents `fast` as an alias for `priority` on applicable models. This does not establish acceptance of the literal `fast` value on ChatGPT OAuth or legacy Codex routes. Codex's logical Fast mode uses request `priority`; the extension's fast convenience commands also explicitly choose `priority`, without claiming it will actually be applied.

`ultrafast` is a separate, higher-priced tier with its own limits. The public Responses API lists it for eligible models. The public Chat Completions request schema lists `auto`, `default`, `flex`, `scale`, `priority`, and `fast`. [Ultrafast guide](https://developers.openai.com/api/docs/guides/ultrafast-mode) · [Chat Completions schema](https://developers.openai.com/api/reference/resources/chat/subresources/completions/methods/create)

HTTP is supported; OpenAI recommends persistent WebSockets for tool-heavy agentic workflows. This extension does not change Pi's transport.

Public API documentation does not prove eligibility with Sign in with ChatGPT, a particular API-key account, a custom endpoint, or the legacy Codex backend. `scale` is selectable, but Scale Tier access is never inferred.

## User-managed support and authentication

There are no bundled presets, provider-wide support defaults, or refresh-from-preset commands. Configure the desired tier yourself; maintain manual support records or explicitly approve Auto Probe to inspect the current environment.

The same provider/model can accept different `service_tier` values with OAuth versus API-key access, different accounts/plans, or a different API. In Pi 1.1.0, even `openai` can use either public API-key access or ChatGPT OAuth; provider identity and compatible syntax do not prove the authentication contract.

Saved support is provider/model/API/**authentication-mode** scoped. Pi-managed OAuth and API-key records are separate, and the extension reads only non-secret runtime metadata to select the applicable slot. Unknown authentication never reuses stored positives or starts an automatic Probe. After a detected mode change, stale probes/prompts are cancelled and a package-prefixed warning asks for confirmation; explicit tier settings remain unchanged. Account/key changes within one mode and custom request overrides still require user confirmation. Use `/service-tier-unset-support` to forget the selected API/auth slot before choosing a fresh, potentially paid Probe. An accepted/completed request without matching served-tier metadata is not proof of application.

Startup removes former preset information from current user/project settings and the shared map, including obsolete blocked-provider presets. Explicit tier settings and manual/Probe records survive. An actual removal is announced by `[pi-provider-service-tier]` with the reason and verification guidance. See [configuration migration](configuration.md#migration-and-file-io) and [support records](support-and-probes.md#support-map-schema).

## Official references

- OpenAI: [Fast](https://developers.openai.com/api/docs/guides/fast-mode), [Flex](https://developers.openai.com/api/docs/guides/flex-processing), [Ultrafast](https://developers.openai.com/api/docs/guides/ultrafast-mode), [pricing](https://developers.openai.com/api/docs/pricing), [Responses reference](https://developers.openai.com/api/reference/resources/responses/methods/create).
- OpenRouter: [Service tiers](https://openrouter.ai/docs/guides/features/service-tiers).
- xAI: [Priority Processing](https://docs.x.ai/developers/advanced-api-usage/priority-processing).
- Groq: [Service tiers](https://console.groq.com/docs/service-tiers).
- Anthropic: [Service tiers](https://platform.claude.com/docs/en/api/service-tiers), [Fast mode](https://platform.claude.com/docs/en/build-with-claude/fast-mode).
- Google: [Gemini GenerateContent](https://aistudio.google.com/api-reference/generate-content), [Gemini Interactions](https://aistudio.google.com/api-reference/interactions-api), [Vertex Priority PayGo](https://docs.cloud.google.com/gemini/platform/models/consumption-options/paygo/priority), [Vertex Flex PayGo](https://docs.cloud.google.com/gemini/platform/models/consumption-options/paygo/flex).
- AWS: [ServiceTier](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_ServiceTier.html), [InvokeModel](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_InvokeModel.html).
