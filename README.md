# Claude Multi-Model Squad

Un skill pour Claude Code qui fait travailler Claude, Codex (ChatGPT) et Gemini (Google Antigravity) ensemble sur une tâche complexe, chacun sur ses propres fichiers, au lieu que Claude fasse tout seul et demande juste un deuxième avis aux autres.

## Comment ça marche

Sur une tâche complexe (plusieurs fichiers, refactor, bug qui demande un vrai diagnostic), Claude suit ce circuit :

1. **Plan** : Gemini, sur le modèle `gemini-4-carbon-high`, découpe la tâche en sous-tâches sur des fichiers disjoints, chacune avec un propriétaire (Codex ou Gemini) et un critère d'acceptation.
2. **Implémentation en parallèle** : Codex et Gemini implémentent chacun leur sous-tâche en même temps, sur des fichiers différents.
3. **Revue** : Gemini relit le résultat combiné et donne un verdict.
4. **Vérification** : Claude fait tourner les tests lui-même, pas de confiance aveugle dans "ça a l'air bon".
5. **Repli** : si Codex ou Gemini est indisponible (auth, quota, timeout), Claude le dit et prend la sous-tâche à sa charge plutôt que de la laisser tomber.

C'est documenté en détail dans [`skills/multi-model-squad/SKILL.md`](skills/multi-model-squad/SKILL.md).

Pourquoi Gemini et pas Claude pour le plan et la revue : le but, c'est que deux modèles différents se corrigent l'un l'autre, pas que Claude valide son propre travail. Claude reste quand même le process hôte : c'est lui qui appelle les sous-agents et qui parle à l'utilisateur.

## Contenu du dépôt

```
agents/
  agy-lead.md     agent Claude Code qui pilote le plan et la revue (modèle gemini-4-carbon-high)
  agy-rescue.md   agent Claude Code qui implémente / donne un deuxième avis via agy
skills/
  multi-model-squad/
    SKILL.md        le workflow complet
    plan-schema.json  le schéma JSON du plan de découpage
INSTALL.md        installation de Codex et agy, et branchement comme sous-agents de Claude Code
```

## Prérequis

- [Claude Code](https://claude.com/claude-code).
- Node.js 18 ou plus récent.
- Un compte OpenAI (pour Codex) et un compte Google (pour Antigravity/Gemini).

Voir [`INSTALL.md`](INSTALL.md) pour l'installation complète.

## Utilisation rapide

Une fois l'installation faite (voir `INSTALL.md`), le skill se déclenche tout seul quand la tâche est assez complexe. Pour le forcer explicitement :

```
/multi-model-squad ajoute la pagination à l'API de recherche et les tests qui vont avec
```

Pour une tâche simple, les agents `agy-rescue` et `codex-rescue` restent utilisables seuls, sans passer par le squad complet.

## État du projet

Testé sur Windows avec Claude Code, Codex CLI `0.177.4` et Antigravity CLI `1.5.31`. Pas testé sur macOS ni Linux.
