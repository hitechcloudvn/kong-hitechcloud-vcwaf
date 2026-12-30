<p align="center"><img src="images/banner-en.png" alt="vCWAF plugin for Kong Gateway"></p>

# vCWAF plugin for Kong Gateway: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

Checks requests inside Kong with the HiTechCloud vCWAF detection engine.

Download: [PowerPoint](kong-hitechcloud-vcwaf-en.pptx) · [PDF](kong-hitechcloud-vcwaf-en.pdf)

## WAF without another proxy

| Before | With this project |
| --- | --- |
| Traffic goes through a WAF proxy and then through Kong | Kong asks the detector itself, no extra HTTP hop |
| Protection is all or nothing | Enable it on one service, one route or globally |
| Going live blocks users by surprise | Monitor mode checks requests and does not block |

## How the plugin behaves

<img src="images/features-en.png" alt="Access phase check; Clear block answer; Three modes; TCP or Unix socket; Short timeouts; Real client address">

## Inside one Kong request

<img src="images/flow-en.png" alt="Request → Detector → Decision → Upstream">

## What is in the package

| Part | What it does |
| --- | --- |
| handler.lua | Access phase logic and the block answer |
| schema.lua | Plugin options and their default values |
| lua-resty-t1k | Dependency that speaks the T1K protocol with the detector |

## Add it to Kong

1. Make the detector listen on TCP port 8000
2. Install the rock and add the plugin name to kong.conf
3. Reload Kong and enable the plugin on a service
4. Send a test attack and look for the 403 answer

```bash
luarocks install kong-hitechcloud-vcwaf

# kong.conf
#   plugins = bundled,hitechcloud-vcwaf

curl -X POST http://kong:8001/services/{name}/plugins \
  --data "name=hitechcloud-vcwaf" \
  --data "config.host=your_detector_host" \
  --data "config.port=8000"
```

## Know before production

- **Detector over TCP.** By default the detector listens on a Unix socket, a gateway on another host needs bind_addr and port 8000
- **Requests pass on errors.** If the detector cannot be reached, Kong logs the error and lets the request through
- **Requests only.** Response bodies are not inspected by this plugin

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](kong-hitechcloud-vcwaf-en.pdf)
