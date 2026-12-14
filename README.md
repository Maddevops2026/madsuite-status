# MADSuite — Page de statut externe hors-BHS5 (`ADR-MAD-008` / Étage 13)

Ce dépôt public (sans aucun code propriétaire ni secret) héberge la page de statut indépendante de MADSuite sur **GitHub Pages**, en dehors de l'infrastructure OVHcloud `BHS5`, afin de satisfaire `serviceStateCommunicationProven` (`stage13-closure@1`).

## Endpoints publics

- Page de statut : `https://maddevops2026.github.io/madsuite-status/` *(et `https://status.madsuite.ca/` après CNAME DNS)*
- Flux JSON consommé par `ServiceStatusBanner.tsx` (`VITE_EXTERNAL_STATUS_URL`) :
  `https://maddevops2026.github.io/madsuite-status/status.json`

## Valeurs supportées dans `docs/status.json`

- `operational` — bannière masquée côté application
- `degraded` — bannière avertissement (`role="status"`)
- `read_only` — bannière lecture seule pendant bascule contrôlée (`role="status"`)
- `outage` — bannière alerte (`role="alert"`)

## Simulation d'incident ou exercice Stage 13 (`workflow_dispatch`)

Utiliser le workflow `.github/workflows/status-check.yml` (`workflow_dispatch`) avec `manual_status` (`degraded` / `read_only` / `outage`) et `manual_message`, puis repasser à `operational` à la fin de l'exercice.

## Branchement DNS personnalisé (`status.madsuite.ca`)

Configurer un enregistrement DNS `CNAME` :

```
status.madsuite.ca.   IN CNAME   maddevops2026.github.io.
```

Puis ajouter `docs/CNAME` contenant `status.madsuite.ca` et activer *Enforce HTTPS* dans Settings → Pages.
