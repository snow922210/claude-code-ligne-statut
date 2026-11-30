# ligne-statut

Mod pour l'app de bureau Claude Code : une ligne compacte au-dessus de la zone de saisie.

- **Contexte** : barre fine, pourcentage et tokens utilisés sur la fenêtre de compactage (par ex. `101k / 400k`).
  La couleur suit les seuils de l'app : bleu sous 70 %, jaune de 70 à 90 %, rouge au-delà.
- **Session** : coût cumulé en euros. Il est mémorisé et survit aux redémarrages de l'app.
- **Prompt** : coût du dernier prompt et moyenne de la session.
- **Limites** : deux anneaux qui se remplissent, l'un pour la limite sur 5 heures (`5h`), l'autre pour la limite sur 7 jours (`7d`).

## Installation

Ajoute le dossier du mod dans `~/.claude/settings.json` :

```json
"env": {
  "CLAUDE_CODE_PLUGIN_DIRS": "C:\\chemin\\vers\\ligne-statut"
}
```

Redémarre ensuite l'app.

## Réglages

Dans `hooks/register.tsx` :

- `USD_TO_EUR` : taux de conversion du dollar en euro.
- `ctxColor` : seuils et couleurs.
- `barW` : largeur de la barre de contexte.
