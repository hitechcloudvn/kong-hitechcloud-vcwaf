<p align="center"><img src="docs/presentation/images/banner-en.png" alt="vCWAF plugin for Kong Gateway: Checks requests inside Kong with the HiTechCloud vCWAF detection engine"></p>

# vCWAF plugin for Kong Gateway

**English** · [Tiếng Việt](README.vi.md)

A Kong plugin that sends each request to the [HiTechCloud vCWAF](https://github.com/hitechcloudvn/HiTechCloud_vCWAF) detector in the access phase. When the detector says attack, Kong answers with 403 and an event ID, and the upstream service never sees the request.

**Showcase**: [features, flow, components](docs/presentation/SHOWCASE.md) · **Overview deck**: [PowerPoint](docs/presentation/kong-hitechcloud-vcwaf-en.pptx), [PDF](docs/presentation/kong-hitechcloud-vcwaf-en.pdf)

<p align="center"><img src="docs/presentation/images/features-en.png" alt="How the plugin behaves: Access phase check; Clear block answer; Three modes; TCP or Unix socket; Short timeouts; Real client address"></p>

## How it works

<p align="center"><img src="docs/presentation/images/flow-en.png" alt="Request → Detector → Decision → Upstream"></p>

## HiTechCloud vCWAF Prepare

The detection engine of the HiTechCloud vCWAF provides services by default via Unix socket. We need to modify it to use TCP, so it can be called by the plugin.

1. Navigate to the configuration directory of the HiTechCloud vCWAF detection engine:

   ```shell
   cd /data/hitechcloud-vcwaf/resources/detector/
   ```

2. Open the `detector.yml` file in a text editor. Modify the bind configuration from Unix socket to TCP by adding the following settings:

   ```yaml
   bind_addr: 0.0.0.0
   listen_port: 8000
   ```

   These configuration values will override the default settings in the container, making the HiTechCloud vCWAF engine listen on port 8000.

3. Next, map the container's port 8000 to the host machine. First, navigate to the HiTechCloud vCWAF installation directory:

   ```shell
   cd /data/hitechcloud-vcwaf
   ```

4. Open the compose.yaml file in a text editor and add the ports field to the detector container to expose port 8000:

   ```yaml
   ...
   detect:
     ports:
       - 8000:8000
   ...
   ```

5. Save the changes and restart HiTechCloud vCWAF with the following commands:

   ```shell
   docker-compose down
   docker-compose up -d
   ```

   This will apply the changes and activate the new configuration.

## Plugin Installation

To install the plugin, run the following command in your Kong server:

```shell
$ luarocks install kong-hitechcloud-vcwaf
```

## Plugin Configuration

You can add the plugin to your API by making the following request:

```shell
# if your detector is running on tcp port
$ curl -X POST http://kong:8001/services/{name}/plugins \
    --data "name=hitechcloud-vcwaf" \
    --data "config.host=your_detector_host" \
    --data "config.port=your_detector_port"
# if your detector is running on unix socket
$ curl -X POST http://kong:8001/services/{name}/plugins \
    --data "name=hitechcloud-vcwaf" \
    --data "config.host=unix:/path/to/your/unix/socket"
```

## Test

You can test the plugin by sending a request to your API with malicious content. If the request is blocked, you will receive a `403 Forbidden` response.

```shell
$ curl -X POST http://kong:8000?1=1%20and%202=2

# you will receive a 403 Forbidden response
{"code": 403, "success":false, "message": "blocked by HiTechCloud vCWAF Web Application Firewall", "event_id": "8b41a021ea9541c89bb88f3773b4da24"}
```

## License

Apache License 2.0, see [LICENSE](LICENSE).

## Project documents

[License](LICENSE) · [Security policy](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Support](SUPPORT.md)
