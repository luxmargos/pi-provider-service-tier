# TODO

Native Anthropic, Google Gemini/Vertex, and AWS Bedrock are **not currently supported**. Their commands, prompts, probes, status, and config-driven tier injection are blocked. Keep the runtime block in place until the provider-specific work below is implemented and verified; upstream tier documentation or a successful ordinary completion is not enough to enable support.

## Restore native Anthropic support

Pi provider id is `anthropic` for both OAuth (Claude Pro/Max via `/login`) and API key (`ANTHROPIC_API_KEY`, `ANTHROPIC_OAUTH_TOKEN`, `ANTHROPIC_AUTH_TOKEN`), so keys are `anthropic/<model-id>` either way. API: `anthropic-messages`, `baseUrl: https://api.anthropic.com`.

Upstream: `service_tier` only accepts `auto` and `standard_only`; Priority Tier is closed to new commitments; fast mode uses `speed: "fast"` instead.

- [ ] Use `auto` and `standard_only` as native request candidates. Reuse the saved `auto` value and evaluate mapping the existing `default` option to `standard_only`. Cover the mapping in config validation, completions, and probes.
- [ ] Implement the native Messages payload adapter for API-key and OAuth routes, scoped to the resolved request model/provider.
- [ ] Design explicit opt-in for native `speed: "fast"`, including model-specific beta headers. Account for the existing `/fast-*` shortcuts saving `priority` when deciding how users opt in.
- [ ] Document native model/account/authentication constraints for user-managed settings and Probe; do not restore bundled support presets.
- [ ] Inspect `usage.service_tier` and `usage.speed` separately. Response tier names such as `standard`, `priority`, and `batch` are not request enum values.
- [ ] Test native serialization, authentication routing, model IDs, blocked/fallback cases, and restore the allowlist entry and README only after verification.

## Restore Google Gemini and Vertex AI support

Pi provider IDs are `google` and `google-vertex`; APIs are `google-generative-ai` and `google-vertex`. The current Pi adapters use GenerateContent, not Gemini Interactions.

- [ ] For the Gemini Developer API, set GenerateContent SDK `config.serviceTier` and assert that it serializes to top-level REST `serviceTier`. Reuse `priority` and `flex` where eligible and evaluate mapping `default` to `standard`. Check whether Pi exposes Google's documented `x-gemini-service-tier` response header on this streaming path. [Google Gemini API examples](https://blog.google/innovation-and-ai/technology/developers-tools/introducing-flex-and-priority-inference/)
- [ ] For Vertex PayGo, send `X-Vertex-AI-LLM-Shared-Request-Type` with `priority` or `flex`. Decide whether to preserve Provisioned Throughput before PayGo or explicitly select PayGo-only with `X-Vertex-AI-LLM-Request-Type: shared`. Verify the requested headers and read `usageMetadata.trafficType` to distinguish `ON_DEMAND_PRIORITY`, `ON_DEMAND_FLEX`, and standard or provisioned traffic. Check model, region, and account eligibility. [Priority PayGo](https://docs.cloud.google.com/gemini/platform/models/consumption-options/paygo/priority) · [Flex PayGo](https://docs.cloud.google.com/gemini/platform/models/consumption-options/paygo/flex)
- [ ] If adding Gemini Interactions, implement its separate top-level `service_tier` request field and documented `standard`, `flex`, and `priority` values. [Interactions reference](https://aistudio.google.com/api-reference/interactions-api)
- [ ] Add mocked serialization/probe tests, guard tests, and user-verification guidance before restoring either provider/API route and updating README; do not add presets.

## Restore AWS Bedrock support

Pi provider ID is `amazon-bedrock`; its API is `bedrock-converse-stream`.

- [ ] Inject the Converse/ConverseStream SDK field `serviceTier: { type: "..." }` rather than top-level `service_tier`, and verify serialization without live calls.
- [ ] If adding InvokeModel support, implement its separate `X-Amzn-Bedrock-Service-Tier` header path instead of reusing the Converse shape.
- [ ] Use Bedrock-specific `default`, `flex`, `priority`, and `reserved` candidates. Reserved capacity and model/account eligibility must not be inferred.
- [ ] Check the served tier, SDK streaming responses, IAM/bearer routing, and unsupported/fallback cases in mocked tests.
- [ ] Add user-managed configuration/Probe guidance and restore the allowlist entry and README only after verification, without bundled presets.

## Shared prerequisites for expanding support

- [x] Separate package eligibility, request completion, and provider-reported tier observations on allowed routes; require a prepared payload plus matching served-tier metadata for positive probe verification. Missing metadata, stripping, and fallback must not manufacture positive support.
- [x] Use provider/API-specific probe candidates and complete-cycle rules instead of a universal OpenAI-oriented tier cycle.
- [ ] Preserve existing commands and saved values when adding route-specific request mappings. Keep each choice tied to its documented processing and pricing semantics. Add a value only when an existing option cannot express it faithfully.
- [x] Make invalid or missing configured tiers fail closed without an implicit `priority`; normalize invalid overrides to off without reviving lower-scope tiers, preserving model keys, unrelated valid settings, and support records.
- [x] Distinguish missing config from read/JSON/whole-schema errors; preserve invalid originals, suspend tier application rather than inherit another scope, and defer migration/command writes until both scopes are healthy.
- [x] Cancel running probes on off/toggle-off and config errors, propagate abort to SDK streams, stop subsequent requests, and discard cancelled/late results and stale prompt choices with per-instance isolation.
- [x] Match stored provider/model/API evidence in every consumer, keep independent v3 API slots, and migrate v1/v2 forward without guessing missing APIs or promoting historical probe success.
- [x] Keep historical acceptance-only probes at legacy/unknown evidence, including blocked-provider records; restored routes still require appropriate new evidence.
- [x] Test commands/aliases, completions, prompt gating, manual config, model/API changes during prompts/probes, unset-all, migration/write faults, and request routing. Recheck the exact resolved provider/model/API before nested probe requests.
- [x] Verify current work offline with mocked streams/HTTP and the Pi 1.1.0 loader. Live model calls, account probes, and paid benchmarks continue to require fresh explicit authorization.

- [x] Remove bundled presets, seeding/refresh commands, and startup knowledge refresh; retire existing preset data at startup with an extension-identified OAuth/API caution, preserving explicit settings and manual/Probe evidence.
- [x] Separate provider/model/API support by Pi-managed OAuth/API-key mode, retain old data as unclassified history, and cancel stale work on mode transitions without changing explicit tier settings or starting probes.
- [ ] Evaluate account/workspace or key-change scoping within one authentication mode separately; method detection does not identify plans/accounts or independently prove per-request auth overrides.

## Other tier-aware routes

- [ ] For Groq, evaluate `on_demand` and enterprise `performance`. Verify what Pi receives in the streaming path before enabling positive Probe evidence. Groq's Chat Completions response schema lists `service_tier` and says strict compatibility deployments can report Groq-specific tiers as `default`. [Groq API reference](https://console.groq.com/docs/api-reference)
- [ ] Extend the offline Pi SDK serialization and response tests to OpenRouter, including the Messages path used by Claude models. Cover a matching tier, a fallback to another tier, and a response without tier metadata. [OpenRouter service tiers](https://openrouter.ai/docs/guides/features/service-tiers)
- [ ] Evaluate additional routes individually. For Azure OpenAI, check the existing `default`, `priority`, and `flex` options against the deployment and Pi API path. For Databricks, check `default` and `priority` on supported pay-per-token endpoints. For Mistral, evaluate `auto`, a `default` → `standard_only` mapping, and `usage.service_tier` in streaming responses. Verify route IDs, request serialization and served-tier evidence before adding any route. [Azure OpenAI](https://learn.microsoft.com/en-us/azure/foundry/openai/how-to/flex-processing) · [Databricks](https://docs.databricks.com/gcp/en/machine-learning/foundation-model-apis/api-reference) · [Mistral](https://docs.mistral.ai/inference/priority-tier)
