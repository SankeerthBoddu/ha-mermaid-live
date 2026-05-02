# Home Assistant Add-on: Mermaid Live

Official Mermaid Live Editor packaged for Home Assistant.

## About

This add-on runs the official
[Mermaid Live Editor](https://github.com/mermaid-js/mermaid-live-editor)
locally on your Home Assistant instance. Write Mermaid markup on the left,
see the rendered diagram on the right — all without leaving Home Assistant.

## Installation

1. Add this repository to your Home Assistant add-on store.
2. Install **Mermaid Live**.
3. Start the add-on.
4. Open it through the Home Assistant sidebar (ingress) or via the
   optional direct port.

## Features

- Official Mermaid Live Editor UI
- Live side-by-side editing and preview
- Ingress support — opens directly inside Home Assistant
- Optional direct access on `3000/tcp`
- Browser-local history and diagram persistence

## Network

The add-on listens on internal port `3000`.

- **Ingress** is enabled by default — the editor opens inside the
  Home Assistant UI.
- **Direct port** `3000/tcp` can be mapped if you want to access the
  editor outside of Home Assistant.

## Storage

Diagram state and history are stored in your browser (localStorage and
URL state), provided by the upstream editor. Diagrams are not currently
persisted to the add-on's disk storage.

## Known Behavior

Because this add-on ships the official upstream Mermaid Live Editor
as-is, some convenience links or integrations in the editor UI may
reference external Mermaid ecosystem services. The core editing
experience works entirely locally.

## Support

- [Open an issue on GitHub](https://github.com/sankeerthboddu/ha-mermaid-live/issues)
- [Home Assistant community forum](https://community.home-assistant.io)
- [Home Assistant Discord](https://discord.gg/c5DvZ4e)
