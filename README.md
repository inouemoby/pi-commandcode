# pi-commandcode

A dynamic Command Code provider for Pi.

Command Code API documentation: <https://commandcode.ai/docs/provider>

## Behavior

- Registers the `commandcode` provider with no built-in model list, mirroring `pi-ollama-cloud`.
- Pi's native `/login` flow is used: choose **Sign in with an API key**, select **Command Code**, then enter the key in the standard login dialog.
- The live catalog is fetched from `/provider/v1/models` and cached at `~/.pi/agent/commandcode-models.json` (or `COMMANDCODE_MODELS_CACHE`). Cached models are used on restart while the live catalog refreshes.
- After authentication, Pi automatically refreshes the dynamic model catalog and persists the successful result.
- **Transport (default `generate`)**: every turn goes to `POST /alpha/generate`, the official `cmd` CLI's own endpoint, which is billed against the subscription allowance. This makes the provider work on the **Go** plan, where `/provider/v1/*` is paid from credits only and returns `403 upgrade_required` without credits. The request uses the CLI envelope (`config`/`params`, Vercel AI SDK messages) and parses its NDJSON stream; see `generate.ts`. `x-command-code-version` defaults to `1.93.4` and can be overridden with `COMMANDCODE_CLI_VERSION`.
- Set `COMMANDCODE_TRANSPORT=provider` to use the Provider API instead: Claude model IDs then use the Anthropic `/messages` endpoint and other models OpenAI `/chat/completions`.
- Tools and the system prompt are read from Pi's system-message transcript (`toolsAdded`/`toolsRemoved`), falling back to `context.tools`/`context.systemPrompt` on older Pi.
- Model names and context windows come from the live `/models` response. Known Command Code reasoning efforts and image-input capabilities supplement fields missing from that response. Prices remain zero when Command Code does not publish pricing in that response; this is not a billing claim.
- Known reasoning models, including Gemini, GLM, Claude, DeepSeek, Qwen, Kimi, and GPT families, receive valid Pi thinking-level mappings so selected thinking levels are sent as `reasoning_effort`.
- With `COMMANDCODE_TRANSPORT=provider`, OpenAI-compatible models use Pi's native `openai-completions` adapter; Claude models use Pi's native `anthropic-messages` adapter. The package does not load internal Pi modules or require a package-local `node_modules` directory.
- `COMMAND_CODE_API_KEY` and the legacy `COMMANDCODE_API_KEY` environment variable are supported.
- `CMD_ZDR=1` or `COMMANDCODE_ZDR=1` sends Command Code's documented `x-cmd-zdr: 1` header.

## Install

```text
pi install git:github.com/inouemoby/pi-commandcode
```

Then reload Pi and run `/login`.

## Development

```bash
npm install
npm run check
```

## Credits

`generate.ts` is adapted from [safzanpirani/pi-commandcode-provider](https://github.com/safzanpirani/pi-commandcode-provider) (MIT), whose `docs/wire-protocol.md` documents the `/alpha/generate` format.
