# ha-maintenance-ui
> <a href="https://elwinmage.github.io/elwintech/pl/"><img src="https://raw.githubusercontent.com/Elwinmage/elwintech/main/assets/icones/ha-house-view-component.webp" height="24" align="absmiddle" alt="ElwinTech" /></a> Część [**ElwinTech**](https://elwinmage.github.io/elwintech/pl/) — cały dom w Home Assistant, z animowanym widokiem 3D: budynek, woda, akwarium, konserwacja i infrastruktura.

[![GH-release](https://img.shields.io/github/v/release/Elwinmage/ha-maintenance-ui.svg?style=flat-square)](https://github.com/Elwinmage/ha-maintenance-ui/releases)
[![GH-last-commit](https://img.shields.io/github/last-commit/Elwinmage/ha-maintenance-ui.svg?style=flat-square)](https://github.com/Elwinmage/ha-maintenance-ui/commits/main)
[![tests](https://img.shields.io/github/actions/workflow/status/Elwinmage/ha-maintenance-ui/test.yml?branch=main&style=flat-square&label=tests)](https://github.com/Elwinmage/ha-maintenance-ui/actions/workflows/test.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

**Dostępne języki:**
[<img src="https://flagcdn.com/48x36/fr.png" width="24" height="18" alt="Français" />](../fr/README.fr.md)
[<img src="https://flagcdn.com/48x36/gb.png" width="24" height="18" alt="English" />](../../README.md)
[<img src="https://flagcdn.com/48x36/es.png" width="24" height="18" alt="Español" />](../es/README.es.md)
[<img src="https://flagcdn.com/48x36/de.png" width="24" height="18" alt="Deutsch" />](../de/README.de.md)
[<img src="https://flagcdn.com/48x36/pl.png" width="24" height="18" alt="Polski" />](README.pl.md)
[<img src="https://flagcdn.com/48x36/pt.png" width="24" height="18" alt="Português" />](../pt/README.pt.md)
[<img src="https://flagcdn.com/48x36/it.png" width="24" height="18" alt="Italiano" />](../it/README.it.md)
[<img src="https://flagcdn.com/48x36/nl.png" width="24" height="18" alt="Nederlands" />](../nl/README.nl.md)

Wspólny widok konserwacji dla [ha-reef-card](https://github.com/Elwinmage/ha-reef-card)
i [ha-maintenance-hub](https://github.com/Elwinmage/ha-maintenance-hub): typy,
czysta logika (stan, sortowanie, grupowanie, filtry), backendy, tłumaczenia oraz
element Lit `<maintenance-view>`.

Nie jest publikowany w npm: projekty, które go używają, zależą od tagu tego repozytorium.

```json
"dependencies": {
  "ha-maintenance-ui": "github:Elwinmage/ha-maintenance-ui#v0.1.0"
}
```

<p align="center">
  <img src="../images/view.png" alt="Widok konserwacji, tutaj w karcie Maintenance Hub, dane demonstracyjne" width="548">
</p>

## Użycie

```ts
import {
  define_maintenance_view,
  hub_backend,
  reef_backend,
} from "ha-maintenance-ui";

// Jeden tag na bundle: dwie karty z różnymi wersjami tego modułu
// nigdy nie walczą o tę samą nazwę elementu niestandardowego.
const TAG = define_maintenance_view("maintenance-hub-view");
```

```ts
html`<maintenance-hub-view
  .hass=${hass}
  .backends=${[hub_backend, reef_backend]}
  .options=${{ sort: "device", title: "Entretien" }}
></maintenance-hub-view>`;
```

Bundlery muszą deduplikować `lit` (`resolve.dedupe: ["lit"]` w Vite).

## Backends

| Backend | Kontrakt | Encje | Akcje |
|---|---|---|---|
| `reef_backend` | `reef_role: maint_*` | przycisk + przełącznik `_notify` + liczba `_interval_<unit>` | `button.press`, `switch.turn_on/off`, `number.set_value` |
| `hub_backend` | `maint_role: maint_*` | czujnik znacznika czasu | `maintenance_hub.reset / set_frequency / set_notify` |

Backend implementuje `MaintenanceBackend` (`collect`, `reset`, `setFrequency`,
`setNotify`); widok operuje wyłącznie na obiektach `MaintenanceItem`.

## Rozwój

```bash
npm install
npm run type-check
npm test
```
