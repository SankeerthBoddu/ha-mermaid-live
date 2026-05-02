# Home Assistant Add-on: Mermaid Live

[![GitHub Release][releases-shield]][releases]
[![License][license-shield]](LICENSE)

![Supports amd64 Architecture][amd64-shield]
![Supports aarch64 Architecture][aarch64-shield]

Self-hosted [Mermaid Live Editor][mermaid-live] for creating and
previewing diagrams locally, running as a Home Assistant add-on.

[![Open Home Assistant and add repository.][add-repo-shield]][add-repo]

## About

[Mermaid][mermaid] is a popular open-source tool for writing diagrams as
code — flowcharts, sequence diagrams, Gantt charts, and more. The
official [Mermaid Live Editor][mermaid-live] gives you a browser-based
workspace to write Mermaid markup and see the rendered diagram
side-by-side.

This add-on packages that same official editor so it runs entirely on
your Home Assistant instance. No sign-ups, no external services needed
for the core editing experience.

- Write and preview Mermaid diagrams from the Home Assistant sidebar.
- Ingress support — opens directly inside the Home Assistant UI.
- Optional direct access on port `3000` for use outside Home Assistant.
- Automatic updates track the official upstream editor releases.

## Installation

1. Click the button above to add this repository to your Home Assistant
   instance.
2. Navigate to **Settings → Add-ons → Add-on Store**.
3. Find and install **Mermaid Live**.
4. Start the add-on.
5. Open it from the Home Assistant sidebar or the add-on page.

For detailed configuration and networking options, see
[DOCS.md](./mermaid-live/DOCS.md).

## Support

Got questions?

- Open an [issue on GitHub][issues].
- Check the [Home Assistant community forum][forum].
- Join the [Home Assistant Discord][discord-ha].

## License

MIT License — see [LICENSE](LICENSE) for details.

[add-repo]: https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fsankeerthboddu%2Fha-mermaid-live
[add-repo-shield]: https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg
[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
[discord-ha]: https://discord.gg/c5DvZ4e
[forum]: https://community.home-assistant.io
[issues]: https://github.com/sankeerthboddu/ha-mermaid-live/issues
[license-shield]: https://img.shields.io/github/license/sankeerthboddu/ha-mermaid-live
[mermaid]: https://github.com/mermaid-js/mermaid
[mermaid-live]: https://github.com/mermaid-js/mermaid-live-editor
[releases]: https://github.com/sankeerthboddu/ha-mermaid-live/releases
[releases-shield]: https://img.shields.io/github/v/release/sankeerthboddu/ha-mermaid-live
