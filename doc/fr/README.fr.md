# ha-maintenance-ui
> <a href="https://elwinmage.github.io/elwintech/"><img src="https://raw.githubusercontent.com/Elwinmage/elwintech/main/assets/icones/ha-house-view-component.webp" height="24" align="absmiddle" alt="ElwinTech" /></a> Fait partie d'[**ElwinTech**](https://elwinmage.github.io/elwintech/) — toute la maison dans Home Assistant, avec sa vue 3D animée : bâtiment, eau, aquarium, entretien et infrastructure.

[![GH-release](https://img.shields.io/github/v/release/Elwinmage/ha-maintenance-ui.svg?style=flat-square)](https://github.com/Elwinmage/ha-maintenance-ui/releases)
[![GH-last-commit](https://img.shields.io/github/last-commit/Elwinmage/ha-maintenance-ui.svg?style=flat-square)](https://github.com/Elwinmage/ha-maintenance-ui/commits/main)
[![tests](https://img.shields.io/github/actions/workflow/status/Elwinmage/ha-maintenance-ui/test.yml?branch=main&style=flat-square&label=tests)](https://github.com/Elwinmage/ha-maintenance-ui/actions/workflows/test.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

**Langues disponibles :**
[<img src="https://flagcdn.com/48x36/fr.png" width="24" height="18" alt="Français" />](README.fr.md)
[<img src="https://flagcdn.com/48x36/gb.png" width="24" height="18" alt="English" />](../../README.md)
[<img src="https://flagcdn.com/48x36/es.png" width="24" height="18" alt="Español" />](../es/README.es.md)
[<img src="https://flagcdn.com/48x36/de.png" width="24" height="18" alt="Deutsch" />](../de/README.de.md)
[<img src="https://flagcdn.com/48x36/pl.png" width="24" height="18" alt="Polski" />](../pl/README.pl.md)
[<img src="https://flagcdn.com/48x36/pt.png" width="24" height="18" alt="Português" />](../pt/README.pt.md)
[<img src="https://flagcdn.com/48x36/it.png" width="24" height="18" alt="Italiano" />](../it/README.it.md)
[<img src="https://flagcdn.com/48x36/nl.png" width="24" height="18" alt="Nederlands" />](../nl/README.nl.md)

Vue d'entretien partagée de [ha-reef-card](https://github.com/Elwinmage/ha-reef-card)
et de [ha-maintenance-hub](https://github.com/Elwinmage/ha-maintenance-hub) : types,
logique pure (état, tri, regroupement, filtres), backends, traductions et
l'élément Lit `<maintenance-view>`.

Il n'est pas publié sur npm : les projets qui l'utilisent dépendent d'un tag de ce dépôt.

```json
"dependencies": {
  "ha-maintenance-ui": "github:Elwinmage/ha-maintenance-ui#v0.1.0"
}
```

<p align="center">
  <img src="../images/view.png" alt="La vue d'entretien, ici dans la carte Maintenance Hub, avec des données de démonstration" width="548">
</p>

## Utilisation

```ts
import {
  define_maintenance_view,
  hub_backend,
  reef_backend,
} from "ha-maintenance-ui";

// Un tag par bundle : deux cartes qui embarquent des versions différentes de ce module
// ne se disputent jamais le même nom d'élément personnalisé.
const TAG = define_maintenance_view("maintenance-hub-view");
```

```ts
html`<maintenance-hub-view
  .hass=${hass}
  .backends=${[hub_backend, reef_backend]}
  .options=${{ sort: "device", title: "Entretien" }}
></maintenance-hub-view>`;
```

Les bundlers doivent dédoublonner `lit` (`resolve.dedupe: ["lit"]` avec Vite).

## Backends

| Backend | Contrat | Entités | Actions |
|---|---|---|---|
| `reef_backend` | `reef_role: maint_*` | bouton + interrupteur `_notify` + nombre `_interval_<unit>` | `button.press`, `switch.turn_on/off`, `number.set_value` |
| `hub_backend` | `maint_role: maint_*` | capteur d'horodatage | `maintenance_hub.reset / set_frequency / set_notify` |

Un backend implémente `MaintenanceBackend` (`collect`, `reset`, `setFrequency`,
`setNotify`) ; la vue ne manipule que des `MaintenanceItem`.

## Développement

```bash
npm install
npm run type-check
npm test
```
