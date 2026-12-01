# ha-maintenance-ui
> <a href="https://elwinmage.github.io/elwintech/de/"><img src="https://raw.githubusercontent.com/Elwinmage/elwintech/main/assets/icones/ha-house-view-component.webp" height="24" align="absmiddle" alt="ElwinTech" /></a> Teil von [**ElwinTech**](https://elwinmage.github.io/elwintech/de/) — das ganze Haus in Home Assistant, mit seiner animierten 3D-Ansicht: Gebäude, Wasser, Aquarium, Wartung und Infrastruktur.

[![GH-release](https://img.shields.io/github/v/release/Elwinmage/ha-maintenance-ui.svg?style=flat-square)](https://github.com/Elwinmage/ha-maintenance-ui/releases)
[![GH-last-commit](https://img.shields.io/github/last-commit/Elwinmage/ha-maintenance-ui.svg?style=flat-square)](https://github.com/Elwinmage/ha-maintenance-ui/commits/main)
[![tests](https://img.shields.io/github/actions/workflow/status/Elwinmage/ha-maintenance-ui/test.yml?branch=main&style=flat-square&label=tests)](https://github.com/Elwinmage/ha-maintenance-ui/actions/workflows/test.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

**Verfügbare Sprachen:**
[<img src="https://flagcdn.com/48x36/fr.png" width="24" height="18" alt="Français" />](../fr/README.fr.md)
[<img src="https://flagcdn.com/48x36/gb.png" width="24" height="18" alt="English" />](../../README.md)
[<img src="https://flagcdn.com/48x36/es.png" width="24" height="18" alt="Español" />](../es/README.es.md)
[<img src="https://flagcdn.com/48x36/de.png" width="24" height="18" alt="Deutsch" />](README.de.md)
[<img src="https://flagcdn.com/48x36/pl.png" width="24" height="18" alt="Polski" />](../pl/README.pl.md)
[<img src="https://flagcdn.com/48x36/pt.png" width="24" height="18" alt="Português" />](../pt/README.pt.md)
[<img src="https://flagcdn.com/48x36/it.png" width="24" height="18" alt="Italiano" />](../it/README.it.md)
[<img src="https://flagcdn.com/48x36/nl.png" width="24" height="18" alt="Nederlands" />](../nl/README.nl.md)

Gemeinsame Wartungsansicht von [ha-reef-card](https://github.com/Elwinmage/ha-reef-card)
und [ha-maintenance-hub](https://github.com/Elwinmage/ha-maintenance-hub): Typen,
reine Logik (Status, Sortierung, Gruppierung, Filter), Backends, Übersetzungen und
das Lit-Element `<maintenance-view>`.

Es ist nicht auf npm veröffentlicht: Wer es nutzt, hängt von einem Tag dieses Repositorys ab.

```json
"dependencies": {
  "ha-maintenance-ui": "github:Elwinmage/ha-maintenance-ui#v0.1.0"
}
```

<p align="center">
  <img src="../images/view.png" alt="Die Wartungsansicht, hier in der Maintenance-Hub-Karte, mit Demonstrationsdaten" width="548">
</p>

## Verwendung

```ts
import {
  define_maintenance_view,
  hub_backend,
  reef_backend,
} from "ha-maintenance-ui";

// Ein Tag je Bundle: Zwei Karten mit unterschiedlichen Versionen dieses Moduls
// streiten sich nie um denselben Namen eines Custom Elements.
const TAG = define_maintenance_view("maintenance-hub-view");
```

```ts
html`<maintenance-hub-view
  .hass=${hass}
  .backends=${[hub_backend, reef_backend]}
  .options=${{ sort: "device", title: "Entretien" }}
></maintenance-hub-view>`;
```

Bundler müssen `lit` deduplizieren (`resolve.dedupe: ["lit"]` mit Vite).

## Backends

| Backend | Vertrag | Entitäten | Aktionen |
|---|---|---|---|
| `reef_backend` | `reef_role: maint_*` | Button + Schalter `_notify` + Zahl `_interval_<unit>` | `button.press`, `switch.turn_on/off`, `number.set_value` |
| `hub_backend` | `maint_role: maint_*` | Zeitstempel-Sensor | `maintenance_hub.reset / set_frequency / set_notify` |

Ein Backend implementiert `MaintenanceBackend` (`collect`, `reset`, `setFrequency`,
`setNotify`); die Ansicht arbeitet nur mit `MaintenanceItem`s.

## Entwicklung

```bash
npm install
npm run type-check
npm test
```
