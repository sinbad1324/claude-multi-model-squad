# Installation

Toutes les commandes ci-dessous ont été vérifiées sur Windows (PowerShell / Git Bash). Sur macOS ou Linux, l'installation de Codex et du skill est la même ; seule l'installation d'Antigravity CLI change (voir plus bas).

## 1. Codex (ChatGPT) comme sous-agent

Codex CLI est le paquet npm officiel d'OpenAI.

```bash
npm install -g @openai/codex
codex login
```

`codex login` ouvre le navigateur pour la connexion OpenAI. Une fois connecté, vérifiez :

```bash
codex login status
```

Ensuite, installez le plugin Claude Code officiel qui fournit l'agent `codex-rescue` (c'est ce plugin qui pilote Codex pour Claude, ne copiez pas un fichier d'agent à la main) :

```
/plugin marketplace add openai/codex-plugin-cc
/plugin install codex@openai-codex
```

Vérifiez que tout est prêt :

```
/codex:setup --json
```

## 2. Gemini (Google Antigravity) comme sous-agent

Antigravity CLI (`agy`) est l'agent de code en ligne de commande de Google, propulsé par Gemini.

**Windows (winget) :**

```powershell
winget install Google.AntigravityCLI
```

**macOS / Linux :** suivre les instructions d'installation sur la page officielle d'Antigravity (pas testé par ce dépôt).

Puis connexion :

```bash
agy login
```

Vérification :

```bash
agy login --status
```

Contrairement à Codex, il n'y a pas de plugin Claude Code officiel pour Antigravity : les agents `agy-rescue.md` et `agy-lead.md` de ce dépôt sont des agents faits maison. Copiez-les dans votre dossier d'agents Claude Code (créez le dossier `agents` s'il n'existe pas) :

```bash
mkdir -p ~/.claude/agents
cp agents/agy-rescue.md ~/.claude/agents/
cp agents/agy-lead.md ~/.claude/agents/
```

Sur Windows avec Git Bash, `~` pointe vers `%USERPROFILE%` (en général `C:\Users\<votre-nom>`).

## 3. Le skill multi-model-squad

```bash
mkdir -p ~/.claude/skills/multi-model-squad
cp skills/multi-model-squad/SKILL.md ~/.claude/skills/multi-model-squad/
cp skills/multi-model-squad/plan-schema.json ~/.claude/skills/multi-model-squad/
```

Relancez Claude Code (ou ouvrez une nouvelle session) pour que le skill et les agents soient pris en compte.

## 4. Vérifier que tout est branché

```bash
codex login status
agy login --status
```

Les deux doivent répondre que vous êtes connecté. Dans Claude Code, listez les agents disponibles (le harnais les affiche au démarrage de session, ou demandez à Claude "liste tes sous-agents") : vous devez voir `codex-rescue`, `agy-rescue` et `agy-lead`.

## Dépannage

**Codex : `Your access token could not be refreshed because your refresh token was already used.`**

Le jeton de rafraîchissement de Codex a expiré ou a déjà été utilisé. `codex login status` peut quand même répondre "Logged in" alors que la session réelle est morte : la seule vérification fiable, c'est un vrai appel (`codex exec "..."` ou `/codex:setup --json`, qui donne `"auth": {"loggedIn": false}` dans ce cas).

Solution :

```bash
codex logout
codex login
```

Si le navigateur ne s'ouvre pas automatiquement (poste distant, pas d'accès graphique) :

```bash
codex login --device-auth
```

**Codex : `The '<modèle>' model is not supported when using Codex with a ChatGPT account.`**

Tous les modèles sont refusés quand le CLI est trop ancien (observé avec 0.142.4 ; 0.179.0 fonctionne). Mettez-le à jour (`npm install -g @openai/codex@latest`). Si une autre installation de Codex (installeur autonome dans `AppData\Local\Programs\OpenAI\Codex\bin`) passe avant dans le `PATH`, le plugin Claude Code appellera l'ancienne : vérifiez avec `codex --version` et mettez le dossier npm (`%APPDATA%\npm`) en premier dans le `PATH` utilisateur.

**Gemini : `agy` ne répond rien en mode planification (`--mode plan`)**

Observé avec le modèle `gemini-4-carbon-high` : `--mode plan` peut bloquer jusqu'au timeout au lieu de renvoyer un plan. Le skill `multi-model-squad` n'utilise pas `--mode plan` pour cette raison : il demande le plan en mode normal, avec la consigne explicite de ne rien écrire ni exécuter.

**Gemini : l'appel revient vide avec `denied_actions`**

En mode headless (`-p` / `--print`), `agy` ne peut pas afficher de demande de permission. S'il essaie d'exécuter une commande shell, celle-ci est refusée automatiquement et la réponse peut revenir vide. Donnez-lui directement le contexte dont il a besoin dans le prompt (contenu des fichiers, liste du dossier) plutôt que de le laisser explorer lui-même. N'utilisez pas `--dangerously-skip-permissions` pour contourner ça : ce flag retire toute supervision humaine sur le sous-processus.
