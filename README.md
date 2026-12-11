# Hoops Habits

PWA de suivi d'habitudes inspirée d'Habitify, pensée pour un basketteur : shoot, prépa physique, récupération, sommeil, lycée.
React 18 + Vite + TypeScript (strict) + Tailwind + Lucide + Recharts + vite-plugin-pwa. Aucune donnée ne quitte l'appareil.

## Démarrer

```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # typecheck + build de production (dist/)
npm run preview    # tester le build, y compris le service worker
```

## Déployer

**Vercel** : importer le dépôt GitHub sur vercel.com. Preset « Vite » détecté automatiquement (build `npm run build`, sortie `dist`). Aucune variable d'environnement.

**GitHub Pages** : Settings > Pages > Source « GitHub Actions », puis lancer le workflow « Deploy to GitHub Pages » (onglet Actions). Il définit `VITE_BASE=/nom-du-repo/` automatiquement.

## Installer sur le téléphone

- **iPhone (Safari)** : Partager > « Sur l'écran d'accueil ». Les notifications exigent iOS 16.4 minimum et l'app installée.
- **Android (Chrome)** : menu ⋮ > « Installer l'application ».

## Règles de calcul (src/utils/streakEngine.ts)

- Série = jours **programmés** consécutifs validés. Un jour non programmé ne casse jamais la série.
- Jour « passé » (skipped) ou en Mode Repos : série **gelée** (ni +1, ni retour à 0). À la désactivation du mode, la période reste figée.
- Aujourd'hui non terminé : la série affiche la valeur jusqu'à hier, +1 dès la validation.
- Mauvaise habitude : réussie par défaut (jours passés sans écart). Un écart (`failed`) remet la série à 0. Aujourd'hui, elle compte +1 après « Objectif tenu ».
- Habitude « x fois par semaine » : série en **semaines** (lundi → dimanche) où l'objectif est atteint. Un jour n'entre dans le taux quotidien que lorsqu'il devient indispensable pour tenir l'objectif (ou s'il est validé).
- Les taux (7 j / 30 j, heatmap) excluent les jours gelés.

## Notifications

Rappels **locaux** (pas de serveur Push) : ils partent à l'heure choisie tant que l'app est ouverte ou active en arrière-plan.

## Sauvegarde

Réglages > Exporter / Importer (.json, validé avant import). Les données vivent dans le `localStorage` : exporte régulièrement.

## Structure

```
src/types/habit.ts            modèles de données
src/utils/streakEngine.ts     séries, taux, heatmap, classements
src/utils/notifications.ts    permissions et rappels locaux
src/data/seedData.ts          démo : 8 habitudes + 30 jours
src/hooks/useHabitStore.ts    état, localStorage, export/import
src/components/               journal, progress, habits, settings, ui
```
