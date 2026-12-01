# ha-maintenance-ui
> <a href="https://elwinmage.github.io/elwintech/en/"><img src="https://raw.githubusercontent.com/Elwinmage/elwintech/main/assets/icones/ha-house-view-component.webp" height="24" align="absmiddle" alt="ElwinTech" /></a> Part of [**ElwinTech**](https://elwinmage.github.io/elwintech/en/) — the whole house in Home Assistant, with its animated 3D view: building, water, aquarium, maintenance and infrastructure.

[![GH-release](https://img.shields.io/github/v/release/Elwinmage/ha-maintenance-ui.svg?style=flat-square)](https://github.com/Elwinmage/ha-maintenance-ui/releases)
[![GH-last-commit](https://img.shields.io/github/last-commit/Elwinmage/ha-maintenance-ui.svg?style=flat-square)](https://github.com/Elwinmage/ha-maintenance-ui/commits/main)
[![tests](https://img.shields.io/github/actions/workflow/status/Elwinmage/ha-maintenance-ui/test.yml?branch=main&style=flat-square&label=tests)](https://github.com/Elwinmage/ha-maintenance-ui/actions/workflows/test.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

**Supported languages:**
[<img src="https://flagcdn.com/48x36/fr.png" width="24" height="18" alt="Français" />](doc/fr/README.fr.md)
[<img src="https://flagcdn.com/48x36/gb.png" width="24" height="18" alt="English" />](README.md)
[<img src="https://flagcdn.com/48x36/es.png" width="24" height="18" alt="Español" />](doc/es/README.es.md)
[<img src="https://flagcdn.com/48x36/de.png" width="24" height="18" alt="Deutsch" />](doc/de/README.de.md)
[<img src="https://flagcdn.com/48x36/pl.png" width="24" height="18" alt="Polski" />](doc/pl/README.pl.md)
[<img src="https://flagcdn.com/48x36/pt.png" width="24" height="18" alt="Português" />](doc/pt/README.pt.md)
[<img src="https://flagcdn.com/48x36/it.png" width="24" height="18" alt="Italiano" />](doc/it/README.it.md)
[<img src="https://flagcdn.com/48x36/nl.png" width="24" height="18" alt="Nederlands" />](doc/nl/README.nl.md)

Shared maintenance view of [ha-reef-card](https://github.com/Elwinmage/ha-reef-card)
and [ha-maintenance-hub](https://github.com/Elwinmage/ha-maintenance-hub): types,
pure logic (status, sorting, grouping, filters), backends, translations and the
`<maintenance-view>` Lit element.

It is not published on npm: consumers depend on a tag of this repository.

```json
"dependencies": {
  "ha-maintenance-ui": "github:Elwinmage/ha-maintenance-ui#v0.1.0"
}
```

<p align="center">
  <img src="doc/images/view.png" alt="The maintenance view, here inside the Maintenance Hub card, with demonstration data" width="548">
</p>

## Usage

```ts
import {
  define_maintenance_view,
  hub_backend,
  reef_backend,
} from "ha-maintenance-ui";

// One tag per bundle: two cards shipping different versions of this module
// never fight over the same custom element name.
const TAG = define_maintenance_view("maintenance-hub-view");
```

```ts
html`<maintenance-hub-view
  .hass=${hass}
  .backends=${[hub_backend, reef_backend]}
  .options=${{ sort: "device", title: "Entretien" }}
></maintenance-hub-view>`;
```

Bundlers must deduplicate `lit` (`resolve.dedupe: ["lit"]` with Vite).

## Backends

| Backend | Contract | Entities | Actions |
|---|---|---|---|
| `reef_backend` | `reef_role: maint_*` | button + `_notify` switch + `_interval_<unit>` number | `button.press`, `switch.turn_on/off`, `number.set_value` |
| `hub_backend` | `maint_role: maint_*` | timestamp sensor | `maintenance_hub.reset / set_frequency / set_notify` |

A backend implements `MaintenanceBackend` (`collect`, `reset`, `setFrequency`,
`setNotify`); the view only handles `MaintenanceItem`s.

## Development

```bash
npm install
npm run type-check
npm test
```
