# Seedance 2.6 API — Release Status, Specs & Python Guide

[![Powered by MuAPI](https://img.shields.io/badge/Powered%20by-MuAPI-6366f1?style=flat-square)](https://muapi.ai)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> ⚠️ **Status (December 11, 2026): Seedance 2.6 is not released.** ByteDance has not officially announced it, and there is no public API, release date or pricing. Reported-but-unconfirmed specs (from a [Renoise announcement](https://renoise.ai/models/seedance-2-6)): single takes up to 45 seconds and up to 70 reference inputs. The `seedance-2.6-*` endpoint IDs in this project are **placeholders** and will not work until MuAPI adds them. Today you can use the live Seedance 2.5 endpoints by overriding the endpoint IDs (below). Track status at [muapi.ai/seedance-2.6](https://muapi.ai/seedance-2.6).

Developer guide for the **Seedance 2.6 API** through [MuAPI](https://muapi.ai/seedance-2.6). It follows the same async submit-and-poll workflow as [Seedance-2-API](https://github.com/Anil-matcha/Seedance-2-API). Get a key at [muapi.ai/access-keys](https://muapi.ai/access-keys).

## What is known about Seedance 2.6

| Item | Status |
| --- | --- |
| ByteDance announcement | None as of 2026-12-11 |
| Max single take | 45 s (reported, unconfirmed; Seedance 2.5 is 30 s) |
| Reference inputs | Up to 70 (reported, unconfirmed; split by type unpublished; Seedance 2.5 is 50) |
| Resolution, audio, aspect ratios | Unknown |
| Pricing, release date | Unknown |

## Related Projects

- [Seedance 2.6 on MuAPI](https://muapi.ai/seedance-2.6) — landing page and launch status
- [MuAPI video generation guide](https://muapi.ai/docs/video-generation) — shared async workflow
- [MuAPI API keys](https://muapi.ai/access-keys) — create a key
- [Seedance-2.6-API](https://github.com/Anil-matcha/Seedance-2.6-API) — Python guide
- [seedance-2.6-mcp](https://github.com/Anil-matcha/seedance-2.6-mcp) — MCP server
- [seedance-2.6-comfyui](https://github.com/Anil-matcha/seedance-2.6-comfyui) — ComfyUI nodes
- [n8n-nodes-seedance26](https://github.com/Anil-matcha/n8n-nodes-seedance26) — n8n node
- [Seedance-3-API](https://github.com/Anil-matcha/Seedance-3-API) — Seedance 3 project
- [awesome-seedance-2.5-api-prompts](https://github.com/Anil-matcha/awesome-seedance-2.5-api-prompts) — Seedance 2.5 prompts
- [awesome-ai-video-models](https://github.com/Anil-matcha/awesome-ai-video-models) — video model hub

## FAQ

**Is the Seedance 2.6 API available?** Not yet. See the [Seedance 2.6 page](https://muapi.ai/seedance-2.6) for status, and join its notification list.

**Can I use Seedance today?** Yes: Seedance 2.5 is live on MuAPI at `seedance-2.5-text-to-video` and `seedance-2.5-image-to-video`.

**How do I get a Seedance 2.6 API key?** Create a MuAPI key at [muapi.ai/access-keys](https://muapi.ai/access-keys) and send it as the `x-api-key` header. One key will work for every model.

## Quick start (works today with Seedance 2.5)

```python
import os, time, requests

BASE = "https://api.muapi.ai/api/v1"
HEADERS = {"x-api-key": os.environ["MUAPI_API_KEY"], "Content-Type": "application/json"}
# Swap to "seedance-2.6-text-to-video" once MuAPI announces it.
ENDPOINT = os.getenv("SEEDANCE_ENDPOINT", "seedance-2.5-text-to-video")

r = requests.post(f"{BASE}/{ENDPOINT}", headers=HEADERS, json={
    "prompt": "A cinematic tracking shot through a city park after rain, soft cloudy light",
    "resolution": "1080p", "duration": 5, "aspect_ratio": "16:9",
})
request_id = r.json()["request_id"]

while True:
    res = requests.get(f"{BASE}/predictions/{request_id}/result", headers=HEADERS).json()
    if res["status"] in ("completed", "failed"):
        break
    time.sleep(5)
print(res["outputs"][0])
```

See the [video generation guide](https://muapi.ai/docs/video-generation) for the full workflow and the [Seedance 2.5 page](https://muapi.ai/seedance-2.5) for supported fields.

<sub>Keywords: Seedance 2.6, Seedance 2.6 API, Seedance 2.6 release date, Seedance 2.6 specs, Seedance 2.6 API key, Seedance 2.6 vs Seedance 2.5.</sub>

> ⚠️ Output must comply with MuAPI's and the underlying provider's terms and applicable law.

## License

MIT. See [LICENSE](LICENSE).
