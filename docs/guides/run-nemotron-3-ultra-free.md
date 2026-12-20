---
source: "https://hermes-agent.nousresearch.com/docs/guides/run-nemotron-3-ultra-free"
title: "[Run Nemotron 3 Ultra in Hermes Agent](#run-nemotron-3-ultra-in-hermes-agent)"
last_crawled: 2026-12-20
---

# [Run Nemotron 3 Ultra in Hermes Agent](#run-nemotron-3-ultra-in-hermes-agent)

**Nemotron 3 Ultra** is NVIDIA's open frontier model, and Hermes Agent supports it out of the box.

The Nous Portal free promotion has ended

Nemotron 3 Ultra was free on [Nous Portal](https://portal.nousresearch.com) for a limited time (June 4–18, 2026). That offer is over, and the `:free` variant is not part of the Nous Portal model list. Use one of the routes below instead.

| Route | Provider | Model ID | Cost |
|----|----|----|----|
| OpenRouter | `openrouter` | `nvidia/nemotron-3-ultra-550b-a55b:free` | Free variant (OpenRouter's free-tier limits apply) |
| NVIDIA Build | `nvidia` | `nvidia/nemotron-3-ultra-550b-a55b` | NVIDIA Build API key; see NVIDIA's pricing and limits |

## [Option A — OpenRouter (free variant)](#option-a--openrouter-free-variant)

### [1. Install Hermes Agent](#1-install-hermes-agent)

On macOS/Linux/WSL2/Android, run

``` min-w-full
curl -fsSL https://hermesagent.com/install.sh | bash
```

On Windows, run

``` min-w-full
iex (irm https://hermesagent.com/install.ps1)
```

Prefer to review first? Download [`install.sh`](https://hermesagent.com/install.sh), inspect it, then run it. You can also use the [Desktop App](../user-guide/desktop.md) and pick OpenRouter during its setup.

### [2. Add your OpenRouter key](#2-add-your-openrouter-key)

Create a key at [openrouter.ai/keys](https://openrouter.ai/keys), then run `hermes model`, choose **OpenRouter**, and paste the key when prompted. You can also add it to `~/.hermes/.env` yourself:

``` min-w-full
OPENROUTER_API_KEY=sk-or-...
```

### [3. Select the free variant](#3-select-the-free-variant)

In `hermes model`, pick:

``` min-w-full
nvidia/nemotron-3-ultra-550b-a55b:free
```

The `:free` suffix selects OpenRouter's no-cost variant; without it you use the paid listing.

### [4. Start chatting](#4-start-chatting)

``` min-w-full
hermes
```

## [Option B — NVIDIA Build](#option-b--nvidia-build)

Create an API key at [build.nvidia.com/settings/api-keys](https://build.nvidia.com/settings/api-keys) and add it to `~/.hermes/.env`:

``` min-w-full
NVIDIA_API_KEY=nvapi-...
```

Then run:

``` min-w-full
hermes chat --provider nvidia --model nvidia/nemotron-3-ultra-550b-a55b
```

To make it your default, run `hermes model`, choose **NVIDIA NIM**, and select the model. See [NVIDIA NIM](../integrations/providers.md#nvidia-nim) for local and on-premises NIM endpoints.

## [Switching to it later](#switching-to-it-later)

- **Desktop app:** open the model picker, search for **nemotron 3 ultra**, and select it under the provider you connected.
- **CLI / TUI:** inside a session, run `/model nvidia/nemotron-3-ultra-550b-a55b:free --provider openrouter` (or the NVIDIA Build ID with `--provider nvidia`), or run `/model` to open the picker.

## [Troubleshooting](#troubleshooting)

- **Don't see the model in the list?** Check that the matching key (`OPENROUTER_API_KEY` or `NVIDIA_API_KEY`) is set, then run `hermes model` again.
- **Being billed on OpenRouter?** Re-select the ID ending in `:free`.

## [See also](#see-also)

- **[AI Providers](../integrations/providers.md)** — Every supported provider and its setup
- **[Run Hermes Agent with Nous Portal](run-hermes-with-nous-portal.md)** — Portal models, Tool Gateway, and verification
- **[Quickstart](../getting-started/quickstart.md)** — Install-to-chat in under 5 minutes
