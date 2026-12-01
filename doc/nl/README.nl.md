# ha-maintenance-ui
> <a href="https://elwinmage.github.io/elwintech/nl/"><img src="https://raw.githubusercontent.com/Elwinmage/elwintech/main/assets/icones/ha-house-view-component.webp" height="24" align="absmiddle" alt="ElwinTech" /></a> Onderdeel van [**ElwinTech**](https://elwinmage.github.io/elwintech/nl/) — het hele huis in Home Assistant, met zijn geanimeerde 3D-weergave: gebouw, water, aquarium, onderhoud en infrastructuur.

[![GH-release](https://img.shields.io/github/v/release/Elwinmage/ha-maintenance-ui.svg?style=flat-square)](https://github.com/Elwinmage/ha-maintenance-ui/releases)
[![GH-last-commit](https://img.shields.io/github/last-commit/Elwinmage/ha-maintenance-ui.svg?style=flat-square)](https://github.com/Elwinmage/ha-maintenance-ui/commits/main)
[![tests](https://img.shields.io/github/actions/workflow/status/Elwinmage/ha-maintenance-ui/test.yml?branch=main&style=flat-square&label=tests)](https://github.com/Elwinmage/ha-maintenance-ui/actions/workflows/test.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

**Beschikbare talen:**
[<img src="https://flagcdn.com/48x36/fr.png" width="24" height="18" alt="Français" />](../fr/README.fr.md)
[<img src="https://flagcdn.com/48x36/gb.png" width="24" height="18" alt="English" />](../../README.md)
[<img src="https://flagcdn.com/48x36/es.png" width="24" height="18" alt="Español" />](../es/README.es.md)
[<img src="https://flagcdn.com/48x36/de.png" width="24" height="18" alt="Deutsch" />](../de/README.de.md)
[<img src="https://flagcdn.com/48x36/pl.png" width="24" height="18" alt="Polski" />](../pl/README.pl.md)
[<img src="https://flagcdn.com/48x36/pt.png" width="24" height="18" alt="Português" />](../pt/README.pt.md)
[<img src="https://flagcdn.com/48x36/it.png" width="24" height="18" alt="Italiano" />](../it/README.it.md)
[<img src="https://flagcdn.com/48x36/nl.png" width="24" height="18" alt="Nederlands" />](README.nl.md)

Gedeelde onderhoudsweergave van [ha-reef-card](https://github.com/Elwinmage/ha-reef-card)
en [ha-maintenance-hub](https://github.com/Elwinmage/ha-maintenance-hub): types,
pure logica (status, sortering, groepering, filters), backends, vertalingen en
het Lit-element `<maintenance-view>`.

Het is niet op npm gepubliceerd: gebruikers hangen af van een tag van deze repository.

```json
"dependencies": {
  "ha-maintenance-ui": "github:Elwinmage/ha-maintenance-ui#v0.1.0"
}
```

<p align="center">
  <img src="../images/view.png" alt="De onderhoudsweergave, hier in de Maintenance Hub-kaart, met demonstratiegegevens" width="548">
</p>

## Gebruik

```ts
import {
  define_maintenance_view,
  hub_backend,
  reef_backend,
} from "ha-maintenance-ui";

// Eén tag per bundel: twee kaarten met verschillende versies van deze module
// vechten nooit om dezelfde naam van een custom element.
const TAG = define_maintenance_view("maintenance-hub-view");
```

```ts
html`<maintenance-hub-view
  .hass=${hass}
  .backends=${[hub_backend, reef_backend]}
  .options=${{ sort: "device", title: "Entretien" }}
></maintenance-hub-view>`;
```

Bundlers moeten `lit` dedupliceren (`resolve.dedupe: ["lit"]` met Vite).

## Backends

| Backend | Contract | Entiteiten | Acties |
|---|---|---|---|
| `reef_backend` | `reef_role: maint_*` | knop + schakelaar `_notify` + getal `_interval_<unit>` | `button.press`, `switch.turn_on/off`, `number.set_value` |
| `hub_backend` | `maint_role: maint_*` | tijdstempelsensor | `maintenance_hub.reset / set_frequency / set_notify` |

Een backend implementeert `MaintenanceBackend` (`collect`, `reset`, `setFrequency`,
`setNotify`); de weergave werkt alleen met `MaintenanceItem`s.

## Ontwikkeling

```bash
npm install
npm run type-check
npm test
```
