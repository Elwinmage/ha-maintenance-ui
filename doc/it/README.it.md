# ha-maintenance-ui
> <a href="https://elwinmage.github.io/elwintech/it/"><img src="https://raw.githubusercontent.com/Elwinmage/elwintech/main/assets/icones/ha-house-view-component.webp" height="24" align="absmiddle" alt="ElwinTech" /></a> Fa parte di [**ElwinTech**](https://elwinmage.github.io/elwintech/it/) — tutta la casa in Home Assistant, con la sua vista 3D animata: edificio, acqua, acquario, manutenzione e infrastruttura.

[![GH-release](https://img.shields.io/github/v/release/Elwinmage/ha-maintenance-ui.svg?style=flat-square)](https://github.com/Elwinmage/ha-maintenance-ui/releases)
[![GH-last-commit](https://img.shields.io/github/last-commit/Elwinmage/ha-maintenance-ui.svg?style=flat-square)](https://github.com/Elwinmage/ha-maintenance-ui/commits/main)
[![tests](https://img.shields.io/github/actions/workflow/status/Elwinmage/ha-maintenance-ui/test.yml?branch=main&style=flat-square&label=tests)](https://github.com/Elwinmage/ha-maintenance-ui/actions/workflows/test.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

**Lingue disponibili:**
[<img src="https://flagcdn.com/48x36/fr.png" width="24" height="18" alt="Français" />](../fr/README.fr.md)
[<img src="https://flagcdn.com/48x36/gb.png" width="24" height="18" alt="English" />](../../README.md)
[<img src="https://flagcdn.com/48x36/es.png" width="24" height="18" alt="Español" />](../es/README.es.md)
[<img src="https://flagcdn.com/48x36/de.png" width="24" height="18" alt="Deutsch" />](../de/README.de.md)
[<img src="https://flagcdn.com/48x36/pl.png" width="24" height="18" alt="Polski" />](../pl/README.pl.md)
[<img src="https://flagcdn.com/48x36/pt.png" width="24" height="18" alt="Português" />](../pt/README.pt.md)
[<img src="https://flagcdn.com/48x36/it.png" width="24" height="18" alt="Italiano" />](README.it.md)
[<img src="https://flagcdn.com/48x36/nl.png" width="24" height="18" alt="Nederlands" />](../nl/README.nl.md)

Vista di manutenzione condivisa di [ha-reef-card](https://github.com/Elwinmage/ha-reef-card)
e [ha-maintenance-hub](https://github.com/Elwinmage/ha-maintenance-hub): tipi,
logica pura (stato, ordinamento, raggruppamento, filtri), backend, traduzioni e
l'elemento Lit `<maintenance-view>`.

Non è pubblicato su npm: i progetti che lo usano dipendono da un tag di questo repository.

```json
"dependencies": {
  "ha-maintenance-ui": "github:Elwinmage/ha-maintenance-ui#v0.1.0"
}
```

<p align="center">
  <img src="../images/view.png" alt="La vista di manutenzione, qui dentro la scheda Maintenance Hub, con dati dimostrativi" width="548">
</p>

## Utilizzo

```ts
import {
  define_maintenance_view,
  hub_backend,
  reef_backend,
} from "ha-maintenance-ui";

// Un tag per bundle: due schede che includono versioni diverse di questo modulo
// non si contendono mai lo stesso nome di elemento personalizzato.
const TAG = define_maintenance_view("maintenance-hub-view");
```

```ts
html`<maintenance-hub-view
  .hass=${hass}
  .backends=${[hub_backend, reef_backend]}
  .options=${{ sort: "device", title: "Entretien" }}
></maintenance-hub-view>`;
```

I bundler devono deduplicare `lit` (`resolve.dedupe: ["lit"]` con Vite).

## Backends

| Backend | Contratto | Entità | Azioni |
|---|---|---|---|
| `reef_backend` | `reef_role: maint_*` | pulsante + interruttore `_notify` + numero `_interval_<unit>` | `button.press`, `switch.turn_on/off`, `number.set_value` |
| `hub_backend` | `maint_role: maint_*` | sensore di marca temporale | `maintenance_hub.reset / set_frequency / set_notify` |

Un backend implementa `MaintenanceBackend` (`collect`, `reset`, `setFrequency`,
`setNotify`); la vista gestisce soltanto dei `MaintenanceItem`.

## Sviluppo

```bash
npm install
npm run type-check
npm test
```
