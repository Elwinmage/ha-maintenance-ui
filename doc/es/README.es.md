# ha-maintenance-ui
> <a href="https://elwinmage.github.io/elwintech/es/"><img src="https://raw.githubusercontent.com/Elwinmage/elwintech/main/assets/icones/ha-house-view-component.webp" height="24" align="absmiddle" alt="ElwinTech" /></a> Forma parte de [**ElwinTech**](https://elwinmage.github.io/elwintech/es/) — toda la casa en Home Assistant, con su vista 3D animada: edificio, agua, acuario, mantenimiento e infraestructura.

[![GH-release](https://img.shields.io/github/v/release/Elwinmage/ha-maintenance-ui.svg?style=flat-square)](https://github.com/Elwinmage/ha-maintenance-ui/releases)
[![GH-last-commit](https://img.shields.io/github/last-commit/Elwinmage/ha-maintenance-ui.svg?style=flat-square)](https://github.com/Elwinmage/ha-maintenance-ui/commits/main)
[![tests](https://img.shields.io/github/actions/workflow/status/Elwinmage/ha-maintenance-ui/test.yml?branch=main&style=flat-square&label=tests)](https://github.com/Elwinmage/ha-maintenance-ui/actions/workflows/test.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

**Idiomas disponibles:**
[<img src="https://flagcdn.com/48x36/fr.png" width="24" height="18" alt="Français" />](../fr/README.fr.md)
[<img src="https://flagcdn.com/48x36/gb.png" width="24" height="18" alt="English" />](../../README.md)
[<img src="https://flagcdn.com/48x36/es.png" width="24" height="18" alt="Español" />](README.es.md)
[<img src="https://flagcdn.com/48x36/de.png" width="24" height="18" alt="Deutsch" />](../de/README.de.md)
[<img src="https://flagcdn.com/48x36/pl.png" width="24" height="18" alt="Polski" />](../pl/README.pl.md)
[<img src="https://flagcdn.com/48x36/pt.png" width="24" height="18" alt="Português" />](../pt/README.pt.md)
[<img src="https://flagcdn.com/48x36/it.png" width="24" height="18" alt="Italiano" />](../it/README.it.md)
[<img src="https://flagcdn.com/48x36/nl.png" width="24" height="18" alt="Nederlands" />](../nl/README.nl.md)

Vista de mantenimiento compartida de [ha-reef-card](https://github.com/Elwinmage/ha-reef-card)
y [ha-maintenance-hub](https://github.com/Elwinmage/ha-maintenance-hub): tipos,
lógica pura (estado, orden, agrupación, filtros), backends, traducciones y el
elemento Lit `<maintenance-view>`.

No está publicado en npm: los proyectos que lo usan dependen de un tag de este repositorio.

```json
"dependencies": {
  "ha-maintenance-ui": "github:Elwinmage/ha-maintenance-ui#v0.1.0"
}
```

<p align="center">
  <img src="../images/view.png" alt="La vista de mantenimiento, aquí dentro de la tarjeta Maintenance Hub, con datos de demostración" width="548">
</p>

## Uso

```ts
import {
  define_maintenance_view,
  hub_backend,
  reef_backend,
} from "ha-maintenance-ui";

// Un tag por bundle: dos tarjetas que incluyen versiones distintas de este módulo
// nunca se disputan el mismo nombre de elemento personalizado.
const TAG = define_maintenance_view("maintenance-hub-view");
```

```ts
html`<maintenance-hub-view
  .hass=${hass}
  .backends=${[hub_backend, reef_backend]}
  .options=${{ sort: "device", title: "Entretien" }}
></maintenance-hub-view>`;
```

Los bundlers deben deduplicar `lit` (`resolve.dedupe: ["lit"]` con Vite).

## Backends

| Backend | Contrato | Entidades | Acciones |
|---|---|---|---|
| `reef_backend` | `reef_role: maint_*` | botón + interruptor `_notify` + número `_interval_<unit>` | `button.press`, `switch.turn_on/off`, `number.set_value` |
| `hub_backend` | `maint_role: maint_*` | sensor de marca de tiempo | `maintenance_hub.reset / set_frequency / set_notify` |

Un backend implementa `MaintenanceBackend` (`collect`, `reset`, `setFrequency`,
`setNotify`); la vista solo maneja `MaintenanceItem`.

## Desarrollo

```bash
npm install
npm run type-check
npm test
```
