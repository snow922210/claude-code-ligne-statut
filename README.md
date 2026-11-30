<h1 align="center">ligne-statut · mod Claude Code</h1>

<p align="center">
  A Claude Code mod: a compact status line for the desktop app<br>
  <sub>Un mod Claude Code : une ligne de statut compacte pour l'app de bureau</sub>
</p>

<p align="center">
  <img src="docs/apercu-2.png" alt="Preview: context bar at 40 %, 161k / 400k tokens, session 13,31 €, prompt 0,083 € (avg. 0,27 €), 5h and 7d limit rings" width="100%">
</p>

<p align="center"><b><a href="#english">English</a> · <a href="#français">Français</a></b></p>

---

## English

A mod for the Claude Code desktop app: one compact line above the prompt box.

- **Context**: a slim bar, the percentage used, and tokens against the auto-compact window (for example `101k / 400k`). The window is read from your own settings.
  The colour follows the app's thresholds: blue below 70 %, yellow from 70 to 90 %, red above that.
- **Session**: the cost of the session so far. It is remembered across app restarts.
- **Prompt**: the cost of the prompt in progress, updated live (in blue, with `…`), then the last prompt's cost and the session's average.
- **Limits**: two filling rings for your subscription's usage limits, one for the 5-hour limit (`5h`) and one for the 7-day limit (`7d`). They only appear when your account has these limits.

### Language

The line follows your language automatically:

1. Claude Code's `language` setting, if you set one.
2. Otherwise the system's `LANG` variables (macOS, Linux).
3. Otherwise the Windows display language.

If you use French, labels are in French and costs are in euros. Any other language gets English labels and costs in dollars.

### Install

```
/plugin install ligne-statut --marketplace snow922210/claude-code-mod-ligne-statut
```

Answer `y` to add the marketplace, then choose a scope.

In the desktop app, where `/plugin` does not run, use the menu instead:
1. Click **+** next to the prompt box, then **Plugins**.
2. Choose **Add marketplace** and enter `snow922210/claude-code-mod-ligne-statut`.
3. Choose **Add plugin**.

### Settings

You can change these in `hooks/register.tsx`:

- `USD_TO_EUR`: the dollar-to-euro rate used for the French display.
- `ctxColor`: the colour thresholds.
- `barW`: the width of the context bar.

---

## Français

Mod pour l'app de bureau Claude Code : une ligne compacte au-dessus de la zone de saisie.

- **Contexte** : une barre fine, le pourcentage utilisé, et les tokens sur la fenêtre de compactage (par exemple `101k / 400k`). La fenêtre est lue dans tes propres réglages.
  La couleur suit les seuils de l'app : bleu sous 70 %, jaune de 70 à 90 %, rouge au-delà.
- **Session** : le coût cumulé de la session. Il est mémorisé et survit aux redémarrages de l'app.
- **Prompt** : le coût du prompt en cours, mis à jour en direct (en bleu, avec `…`), puis celui du dernier prompt et la moyenne de la session.
- **Limites** : deux anneaux qui se remplissent pour les limites d'usage de ton abonnement, l'un pour la limite sur 5 heures (`5h`), l'autre pour la limite sur 7 jours (`7d`). Ils n'apparaissent que si ton compte a ces limites.

### Langue

La ligne suit ta langue automatiquement :

1. Le réglage `language` de Claude Code, si tu en as mis un.
2. Sinon, les variables `LANG` du système (macOS, Linux).
3. Sinon, la langue d'affichage de Windows.

En français, les libellés sont en français et les coûts en euros. Dans toute autre langue, les libellés sont en anglais et les coûts en dollars.

### Installation

```
/plugin install ligne-statut --marketplace snow922210/claude-code-mod-ligne-statut
```

Réponds `y` pour ajouter le marketplace, puis choisis une portée.

Dans l'app de bureau, où `/plugin` ne fonctionne pas, passe par le menu :
1. Clique sur **+** à côté de la zone de saisie, puis sur **Plugins**.
2. Choisis **Add marketplace** et saisis `snow922210/claude-code-mod-ligne-statut`.
3. Choisis **Add plugin**.

### Réglages

Tu peux modifier ces valeurs dans `hooks/register.tsx` :

- `USD_TO_EUR` : le taux de conversion du dollar en euro, utilisé pour l'affichage en français.
- `ctxColor` : les seuils et les couleurs.
- `barW` : la largeur de la barre de contexte.
