# Claude Multi-Model Squad

Un skill pour Claude Code qui donne à chaque modèle le travail où il est le meilleur : Claude, Gemini (Google Antigravity) et Codex (ChatGPT) travaillent ensemble, au lieu que Claude fasse tout seul.

## Qui fait quoi

| Tâche | Qui |
|---|---|
| **Tâche complexe** (plusieurs fichiers, refactor, bug à diagnostiquer) | **Claude + Gemini Neon/Carbon** : Carbon fait le plan et la revue, Claude et Neon codent en parallèle |
| **Tâche simple et répétitive** (renommages, code répétitif, modifications en masse, conversions) | **Codex** (version gratuite de ChatGPT, donc réservé au travail simple) |
| **Génération d'images** | **Gemini** |
| **Modèles 3D** | **L'IA 3D locale** (par exemple Hunyuan3D 2.1 sur la carte graphique) ; si on part d'une description, Gemini crée d'abord l'image de référence |
| **Retouche / amélioration** d'une image, d'un modèle 3D ou d'un travail existant | **Claude + Gemini** |
| Question triviale, modification d'une ligne | **Claude seul** |

## Le circuit pour une tâche complexe

1. **Plan** : Gemini, sur le modèle `gemini-4-carbon-high`, découpe la tâche en sous-tâches sur des fichiers disjoints, chacune avec un propriétaire (Claude, Gemini ou Codex) et un critère d'acceptation. Codex ne reçoit que les sous-tâches simples et mécaniques.
2. **Implémentation en parallèle** : Claude, Gemini Neon et éventuellement Codex implémentent chacun leur sous-tâche en même temps, sur des fichiers différents.
3. **Revue** : Gemini Carbon relit le résultat combiné et donne un verdict.
4. **Vérification** : Claude fait tourner les tests lui-même, pas de confiance aveugle dans "ça a l'air bon".
5. **Repli** : si Codex ou Gemini est indisponible (auth, quota, timeout), Claude le dit et prend la sous-tâche à sa charge plutôt que de la laisser tomber.

C'est documenté en détail dans [`skills/multi-model-squad/SKILL.md`](skills/multi-model-squad/SKILL.md).

Pourquoi Gemini pour le plan et la revue : le but, c'est que deux modèles différents se corrigent l'un l'autre, pas que Claude valide son propre travail. Claude reste le process hôte : c'est lui qui appelle les sous-agents et qui parle à l'utilisateur.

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

Hors tâches complexes, le skill sert d'aiguillage : `codex-rescue` pour le travail simple et répétitif, `agy-rescue` pour les images, les deuxièmes avis et la retouche.

## État du projet

Testé sur Windows avec Claude Code, Codex CLI `0.177.4` et Antigravity CLI `1.5.31`. Pas testé sur macOS ni Linux.
