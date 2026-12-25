# Muken for Dify

Use Qwen4 35B-A3B, DeepSeek V4 Flash, DeepSeek V4.1 Flash and Muse Glimmer 1.5 30B Abliterated in Dify chat, workflow and agent nodes. This plugin supports text, streaming and function calls. Dify runs the tools, not the plugin.

## Setup

**Connection requirements:** Allow outbound HTTPS to `api.muken.ai` on port 443 from the Dify plugin runtime. The API endpoint is fixed.

1. Create a [Muken project API key](https://muken.ai/docs/getting-started/quickstart).
2. Install the Muken model provider. In **Settings → Model Provider**, select **Muken**, enter the key and save it. Validation calls `GET /v1/models`. The key must have access to at least one supported model.
3. Optionally enter a comma-separated list of published Muken policy IDs.
   These apply to every request with this credential in addition to project and organization policies. Muken checks policy access during inference.
4. Add an LLM node, choose **Muken → Qwen4 35B-A3B**, and ask it to summarize a paragraph. This calls `POST /v1/chat/completions`. Muken bills your account for inference. The plugin itself is free.

## Model settings

All four models have a 1,048,576-token context window. Output limits are 32,768 tokens for Qwen4 and Muse and 65,536 for both DeepSeek models.

**Qwen4, DeepSeek and Muse Glimmer** use `qwen4-35b-a3b-base`, `deepseek-v4-flash-base`, `deepseek-v4.1-flash-base` and `muse-glimmer-1.5-30b`. Only Qwen4 and the two DeepSeek models have fallback settings.

- **Fallback on refusal** is off by default. When enabled, Muken can retry a model refusal with the same family's abliterated variant. This changes model behavior and buffers the answer before streaming. It does not disable policies or retry API errors.
- **Fallback strength** adjusts only that retry (0–2). Leave it unset for the variant default. See [variant controls](https://muken.ai/docs/api/variant-controls).

**Prompt cache key** is optional for all four models. Use an opaque ID unique to one conversation or agent run to help Muken route repeated prefixes to the same worker. Leave it blank if the setting is shared across users. It is not an access control.

Dify estimates costs using the uncached rates in the plugin. Check [current prices](https://muken.ai/pricing) and your Muken account for actual usage costs, including cache discounts.

[Privacy](PRIVACY.md) · [Support](mailto:support@muken.ai) ·
[Plugin source](https://github.com/CITGuru/dify-plugins/tree/muken-source/muken/muken)
