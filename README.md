<div align="center">

# Stirling PDF Home Assistant Add-on

Run the Stirling PDF toolkit directly inside your Home Assistant instance.

[![GitHub Stars](https://img.shields.io/github/stars/pablodelarco/stirling_pdf_addon?style=flat&logo=github)](https://github.com/pablodelarco/stirling_pdf_addon/stargazers)
[![License](https://img.shields.io/github/license/pablodelarco/stirling_pdf_addon)](LICENSE)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-Add--on-41BDF5?logo=home-assistant&logoColor=white)](https://www.home-assistant.io/addons/)
[![Docker](https://img.shields.io/badge/base%20image-frooodle%2Fs--pdf-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/frooodle/s-pdf)

</div>

## Why this add-on?

[Stirling PDF](https://github.com/Stirling-Tools/Stirling-PDF) is a locally hosted web application for PDF operations such as merging, splitting, converting, and editing documents. Running it usually means managing a separate Docker host or server. This add-on packages Stirling PDF as a native Home Assistant add-on, so your PDF toolbox lives on the same box as the rest of your smart home.

- **Fully local processing.** Your documents never leave your network. All PDF operations run on your own hardware.
- **One-click install.** Add the repository, install the add-on, and start it from the Home Assistant UI. No manual Docker or reverse proxy setup.
- **Zero configuration.** The add-on works out of the box. No options to tune before first use.
- **Wide hardware support.** Builds for aarch64, amd64, armhf, armv7, and i386, so it runs on everything from a Raspberry Pi to an x86 server.
- **Managed lifecycle.** Home Assistant supervises the add-on, starts it on boot, and exposes the web UI on a predictable port.

## How it works

The add-on wraps the official `frooodle/s-pdf` fat image and adds [Tini](https://github.com/krallin/tini) as the init process for clean signal handling, then launches the Stirling PDF Java application:

```text
Home Assistant Supervisor
        |
        v
+---------------------------+
|  Stirling PDF add-on      |
|  (frooodle/s-pdf base)    |
|                           |
|  tini --> java /app.jar   |
+---------------------------+
        |
        v
  Web UI on port 8080
```

### Supported architectures

| Architecture | Supported |
|--------------|-----------|
| aarch64      | Yes       |
| amd64        | Yes       |
| armhf        | Yes       |
| armv7        | Yes       |
| i386         | Yes       |

## Quick Start

1. Add this repository to your Home Assistant add-ons:
   - Go to **Settings > Add-ons > Add-on Store**
   - Click the three-dot menu in the top right and select **Repositories**
   - Add the URL of this GitHub repository: `https://github.com/pablodelarco/stirling_pdf_addon`
2. Install the **Stirling PDF** add-on from the list of available add-ons.
3. Start the add-on.
4. Access the web UI at `http://<home_assistant_ip>:8080`.

## Configuration

No additional configuration options are required. The add-on starts automatically on boot and exposes the application on port `8080/tcp`.

| Setting | Value |
|---------|-------|
| Port    | `8080` |
| Web UI  | `http://<home_assistant_ip>:8080` |
| Ingress | Disabled |
| Boot    | Automatic |

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
