---
title: Déménager un agent Claude Code d'un serveur à l'autre
description: Pas à pas pour installer un agent Claude Code sur un nouveau serveur — compte Linux, sauvegarde chiffrée, répétition à blanc, bascule sans doublon — puis les explications et les embûches réelles.
sidebar:
  label: Déménager un agent Claude Code
---

Un agent Claude Code qui tourne en continu sur un serveur — avec sa mémoire,
ses réglages, ses jetons, ses bots de messagerie et ses tâches planifiées —
finit un jour par devoir changer de machine : serveur trop petit, fin de
contrat, panne, ou simplement une machine plus rapide à la maison.

Cette page est organisée en trois parties :

1. **Le pas à pas** : les étapes dans l'ordre, chacune avec *où* la faire, *la
   commande* et *comment vérifier* que c'est bon. Suis-les sans sauter.
2. **Comprendre** : ce qu'est « l'agent » et comment marchent la sauvegarde et
   la restauration. À lire une fois, pas pendant la migration.
3. **Si ça coince** : les pièges rencontrés en vrai, et leur solution.

**Conventions utilisées dans les exemples**

| Symbole | Signification |
| --- | --- |
| `agent` | compte Linux dédié dans lequel tourne l'agent |
| `alice` | ton compte d'administration (avec `sudo`) |
| `ancien` | l'ancien serveur, par exemple `203.0.113.10` |
| `nouveau` | le nouveau serveur, par exemple `203.0.113.20` |
| `exemple/agent-memoire` | dépôt Git **privé** de sauvegarde |
| `claude-agent.service` | service systemd qui fait tourner l'agent |

:::note
Les adresses `203.0.113.0/24` (RFC 5737) sont réservées à la documentation :
remplace-les par les tiennes. Chaque étape commence par un encadré
**Où ?** qui dit sur quel serveur et dans quel compte taper les commandes.
:::

## Partie 1 — Le pas à pas

### Avant de commencer

Il te faut :

- un **accès administrateur** (`sudo`) aux deux serveurs ;
- le **dépôt de sauvegarde** de l'agent déjà en service sur l'ancien serveur
  (si ce n'est pas le cas, lis d'abord la partie 2 et mets-le en place) ;
- la **phrase de passe** de la sauvegarde, retrouvée dans ton gestionnaire de
  mots de passe. Sans elle, les secrets ne se rouvrent pas : vérifie **avant**
  de commencer, pas le jour J.

Sur le nouveau serveur, une Debian (ou Ubuntu) à jour :

```bash
sudo apt update && sudo apt upgrade -y
```

### Étape 1 — Créer le compte Linux de l'agent

> **Où ?** nouveau serveur, ton compte `alice` (avec `sudo`).

L'agent tourne dans **son propre compte**, sans `sudo`. Un agent dans un compte
qui a `sudo` peut tout faire sur la machine : c'est le premier réflexe de
sécurité.

1. Regarde l'identifiant (UID) du compte sur l'ancien serveur, pour le
   reprendre à l'identique (utile pour copier les fichiers sans changer leurs
   propriétaires) :

   ```bash
   # sur l'ANCIEN serveur
   id agent
   # uid=1001(agent) gid=1001(agent) groups=1001(agent)
   ```

2. Crée le compte avec **le même nom** et **le même UID** sur le nouveau
   serveur :

   ```bash
   sudo adduser --uid 1001 --disabled-password --gecos "Agent Claude" agent
   ```

   `--disabled-password` : personne ne peut se connecter à ce compte avec un
   mot de passe. Tu y entreras depuis ton compte avec `sudo -iu agent`.

3. Permets à ses services de tourner **sans session ouverte** et après un
   redémarrage :

   ```bash
   sudo loginctl enable-linger agent
   ```

4. Ferme son dossier aux autres comptes :

   ```bash
   sudo chmod 750 /home/agent
   ```

**✅ Vérifier**

```bash
id agent                          # même uid/gid que sur l'ancien serveur
groups agent                      # ne doit contenir NI sudo NI admin NI wheel
loginctl show-user agent -p Linger   # Linger=yes
sudo -iu agent whoami             # agent
```

:::caution
Garde **le même nom de compte** et **le même dossier de travail** (par exemple
`/home/agent/agent`). Claude Code range la mémoire selon ce chemin : s'il
change, l'agent démarre « amnésique ».
:::

### Étape 2 — Installer les paquets de base

> **Où ?** nouveau serveur, compte `alice`.

```bash
sudo apt install -y git tmux rsync curl ca-certificates age xz-utils unzip python3
```

**✅ Vérifier** : `age --version` et `git --version` répondent.

Les outils propres à l'agent (Node, Claude Code, outils installés à la main)
seront installés par le script de restauration, dans le compte `agent`.

### Étape 3 — Vérifier que la sauvegarde est à jour

> **Où ?** ancien serveur, compte `agent` (`sudo -iu agent`).

```bash
cd ~/agent-memoire
./sync.sh                 # sauvegarde maintenant
git log -1 --format='%cr — %s'   # doit dire « il y a quelques secondes »
```

**✅ Vérifier** : sur GitHub, le dépôt `exemple/agent-memoire` montre ce
dernier commit, et la release « historique » a une archive datée d'aujourd'hui
ou d'hier.

### Étape 4 — La répétition à blanc

> **Où ?** nouveau serveur, en `root` (`sudo -i`).

**Ne fais jamais la vraie bascule sans répétition.** Elle restaure tout sur le
nouveau serveur **sans rien démarrer**, pendant que l'ancien agent continue de
tourner.

```bash
git clone https://github.com/exemple/agent-memoire /root/agent-memoire
cd /root/agent-memoire
tmux new -s restore './restore.sh --sans-demarrage 2>&1 | tee /root/restore.log'
```

- La phrase de passe est demandée **une fois**. Rien ne s'affiche quand tu la
  tapes : c'est normal.
- `tmux` protège la restauration d'une coupure SSH. Pour revenir dans la
  session : `sudo tmux attach -t restore`.

**✅ Vérifier**

```bash
grep -iE "erreur|error|échec" /root/restore.log      # rien d'inquiétant
ls /home/agent/.claude/projects/*/memory | head        # la mémoire est là
sudo -iu agent systemctl --user list-timers            # AUCUN minuteur de l'agent actif
```

Si quelque chose a échoué, corrige le script et recommence : la répétition est
faite pour ça. La nôtre a révélé cinq problèmes, tous décrits dans la partie 3.

### Étape 5 — La bascule, le jour J

Fais ces sous-étapes **dans cet ordre**, sans en sauter. L'idée : à aucun
moment deux agents ne tournent en même temps.

:::danger
**Jamais deux agents en même temps.** Les deux bots se disputeraient les
messages (Telegram n'accepte qu'un seul lecteur par jeton) et les deux
serveurs pousseraient des sauvegardes concurrentes.
:::

**5.1 Arrêter l'ancien agent.** *Où ? ancien serveur, compte `agent`.*

```bash
systemctl --user stop agent-memoire-sync.timer agent-memoire-sync.path   # minuteurs
~/agent-memoire/sync.sh --final                                          # dernière sauvegarde
systemctl --user disable --now claude-agent                              # l'agent
```

✅ `pgrep -u agent -f claude` ne renvoie plus rien.

**5.2 Restaurer pour de vrai.** *Où ? nouveau serveur, en `root`.*

```bash
cd /root/agent-memoire && git pull
tmux new -s restore './restore.sh 2>&1 | tee /root/restore.log'
```

(Si tu as fait une pré-copie avec `rsync`, voir « Pré-copie » dans la partie 2 :
la copie finale remplace alors cette étape.)

**5.3 Vérifier la connexion Claude, sans les bots.** *Où ? nouveau serveur,
compte `agent`.*

```bash
cd ~/agent && claude -p "Réponds seulement OK" --strict-mcp-config
```

✅ Réponse « OK ». S'il demande de se connecter : `claude`, puis `/login`.

:::caution
Garde bien `--strict-mcp-config` : sans lui, le test charge les plugins de
messagerie, qui échouent en mode non interactif, et Claude Code garde cet échec
en mémoire un quart d'heure — l'agent démarré juste après resterait muet.
:::

**5.4 Démarrer.** *Où ? nouveau serveur, compte `agent`.*

```bash
systemctl --user enable --now agent-memoire-sync.timer agent-memoire-sync.path claude-agent
```

**5.5 Vérifier que les bots sont connectés**, pas seulement que le service
tourne :

```bash
systemctl --user is-active claude-agent             # active
pgrep -u agent -f "[b]un server[.]ts" | wc -l       # un processus par plugin de messagerie
```

✅ Le nombre attendu de bots (par exemple 2 pour Discord + Telegram). S'il en
manque : `systemctl --user restart claude-agent`, attends une minute et
revérifie. Si ça ne vient toujours pas, reviens en arrière (étape 7).

**5.6 Tester pour de vrai** : écris à l'agent sur ta messagerie. Il doit
répondre depuis le nouveau serveur.

### Étape 6 — Les jours suivants

- Remets les **rappels et tâches planifiées de session** (ils vivent dans la
  session, pas sur le disque).
- Mets à jour les **jetons filtrés par adresse IP** (IPv4 et IPv6), s'il y en a.
- Retire la **clé SSH de migration** des deux serveurs.
- Garde l'ancien serveur **éteint mais intact** une semaine, puis résilie-le.

### Étape 7 — Revenir en arrière (si besoin)

Si le nouveau serveur pose problème : arrête l'agent et ses minuteurs dessus
(étape 5.1, mais sur le nouveau), puis réactive-les sur l'ancien
(`systemctl --user enable --now …`). Ce qui a changé entre-temps se récupère
avec un `rsync` du nouveau vers l'ancien.

## Partie 2 — Comprendre

### Ce qui fait « l'agent »

Copier le dossier de travail ne suffit pas. Un agent, c'est :

| Élément | Où il vit (Claude Code) | Sensible ? |
| --- | --- | --- |
| Mémoire (notes persistantes) | `~/.claude/projects/<projet>/memory/` | non |
| Historique des conversations | `~/.claude/projects/<projet>/*.jsonl` | **oui** |
| Réglages, skills, plugins | `~/.claude/settings.json`, `skills/`, `plugins/` | non |
| Connexion Claude | `~/.claude/.credentials.json`, `~/.claude.json` | **oui** |
| Accès des bots (listes d'autorisation) | `~/.claude/channels/<canal>/access.json` | non |
| Jetons des bots | `~/.claude/channels/<canal>/.env` | **oui** |
| Jetons d'API, clés SSH | `~/.ssh/`, ton coffre de jetons | **oui** |
| Services et minuteurs | `~/.config/systemd/user/` | non |
| Dépôts de travail | `~/work/…` (dont commits non poussés) | selon |
| Outils installés à la main | `~/.local/opt/…` | non |

:::caution
Le dossier de mémoire est rangé selon le **chemin du projet** (par exemple
`/home/agent/agent` devient `-home-agent-agent`). Garde le même nom de compte
et le même dossier de travail sur le nouveau serveur, sinon l'agent démarre
« amnésique ».
:::

### Le principe de la sauvegarde

Tout part dans un dépôt Git **privé**, en deux catégories :

- **en clair** : mémoire, réglages, skills, plugins, listes d'accès, unités
  systemd, outils, liste des dépôts à re-cloner ;
- **chiffré** : jetons, clés SSH, connexion Claude, jetons des bots, fichiers
  hors Git du dossier de travail, modifications non commitées.

Le chiffrement utilise [age](https://age-encryption.org) avec une paire de clés
dédiée :

```bash
age-keygen -o identity.txt                 # paire de clés
grep public identity.txt                   # → recipient.txt (versionné)
age -p -o identity.age identity.txt        # clé privée protégée par phrase de passe
shred -u identity.txt
```

- `recipient.txt` (public) reste sur le serveur : la sauvegarde chiffre **sans**
  phrase de passe, donc sans intervention humaine ;
- `identity.age` (privée, chiffrée) est versionnée aussi ;
- la **phrase de passe** n'existe que dans ton gestionnaire de mots de passe.
  L'agent ne la connaît pas : même compromis, il ne peut pas déchiffrer ses
  propres sauvegardes.

#### Ce qui ne rentre pas dans Git

L'historique des conversations pèse vite plusieurs centaines de Mo, voire
plusieurs Go. GitHub refuse les fichiers de plus de 100 Mo et garderait chaque
version. Il part donc, compressé et chiffré, comme **unique pièce jointe d'une
release** (une seule copie, remplacée chaque jour), avec les *git bundles* des
commits introuvables ailleurs (dépôts sans origine, commits non poussés).

:::caution
Une pièce jointe de release est limitée à **2 Gio**. Surveille la taille et
prévois de découper l'archive avant d'atteindre la limite.
:::

#### Quand sauvegarder

Deux déclencheurs systemd (compte `agent`, `systemctl --user`) :

```ini
# agent-memoire-sync.timer : toutes les 6 heures
[Timer]
OnCalendar=*-*-* 00/6:30
Persistent=true

# agent-memoire-sync.path : dès que la mémoire change
[Path]
PathChanged=%h/.claude/projects/-home-agent-agent/memory
```

### Ce que fait le script de restauration

`restore.sh` se lance en **root** sur un Debian neuf. Il :

1. installe les paquets (`git`, `age`, `rsync`, `tmux`…) ;
2. crée le compte `agent` et active le *linger* (`loginctl enable-linger agent`)
   pour que les services tournent sans session ouverte et après un redémarrage ;
3. installe Node, Claude Code et les outils du compte ;
4. demande **une fois** la phrase de passe et déchiffre les secrets ;
5. télécharge l'archive des conversations ;
6. remet mémoire, réglages, plugins, unités systemd ;
7. re-clone chaque dépôt, réapplique commits non poussés et modifications non
   commitées ;
8. réinstalle les outils installés à la main ;
9. active les minuteurs et le service de l'agent.

:::tip
Lance-le dans `tmux` : la restauration dure longtemps, et une coupure SSH ne
doit pas l'interrompre.

```bash
tmux new -s restore './restore.sh 2>&1 | tee /root/restore.log'
```
:::

### Pré-copie (facultatif, pour les gros agents)

Si les deux serveurs peuvent se joindre, copie tout le dossier du compte
**pendant que l'agent tourne encore** : c'est long, mais sans interruption.
Le jour J, le même `rsync` avec `--delete` ne transfère plus que les
différences.

```bash
nice -n 10 ionice -c3 rsync -aH --numeric-ids \
  --exclude '/.config/systemd/user/*.wants/' \
  ~/ root@203.0.113.20:/home/agent/
```

`--numeric-ids` suppose le **même UID/GID** des deux côtés : c'est pour ça que
l'étape 1 reprend l'UID de l'ancien compte.

### Une bascule pilotée par un script

L'agent peut piloter la bascule lui-même s'il la confie à une unité
indépendante, qui survit à son propre arrêt :

```bash
systemd-run --user --unit=bascule --on-active=60 ~/bascule.sh
```

Ce script prévoit un **retour arrière automatique** : si la copie finale, la
vérification de la connexion ou le démarrage à distance échoue, il arrête le
nouvel agent et relance l'ancien. Donne-lui un **mode essai**, où les actions
sont affichées au lieu d'être faites et où les vérifications en lecture seule
tournent pour de vrai :

```bash
act() { if [[ ${ESSAI:-} == 1 ]]; then echo "[essai] $*"; else "$@"; fi; }
```

```bash
ESSAI=1 ./bascule.sh                               # chemin heureux
ESSAI=1 BOTS_PATTERN='[b]un absent' ./bascule.sh   # bot manquant → retour arrière
```

Dans le contrôle des bots, le motif `[b]un` empêche `pgrep` de se compter
lui-même. Si un **deuxième agent** tourne sur le serveur, fais-en un témoin
(il vérifie de l'extérieur que l'ancien s'est arrêté et que le nouveau répond)
plutôt qu'un chef d'orchestre : il n'a alors besoin d'aucun accès au compte
`agent`.

## Si ça coince : les embûches réelles

### 1 Un clone SSH bloqué sur une question invisible

Les dépôts hébergés en SSH (`git@gitlab.com:…`) étaient clonés par `root`, qui
ne connaissait ni la clé de déploiement restaurée, ni l'empreinte de l'hôte.
`ssh` attendait une réponse à « Are you sure you want to continue
connecting? »… dans une session où personne ne regardait : vingt minutes de
blocage.

```bash
GIT_SSH_COMMAND="ssh -o BatchMode=yes -o StrictHostKeyChecking=accept-new \
  -o IdentitiesOnly=yes -i /home/agent/.ssh/deploy-key" \
GIT_TERMINAL_PROMPT=0 git clone …
```

`BatchMode=yes` et `GIT_TERMINAL_PROMPT=0` garantissent qu'aucune commande du
script ne peut attendre une saisie.

### 2 Les liens d'activation copiés

`~/.config/systemd/user/` contient des liens `*.wants/` : copier ce dossier,
c'est **copier les activations**. Sur la machine de répétition, rien ne
tournait… jusqu'au prochain redémarrage, qui aurait lancé un deuxième agent.
Supprime ces liens en répétition et exclus-les de la pré-copie.

### 3 Le jeton visible dans `ps`

`git -c http.extraHeader="Authorization: …" clone` met le jeton sur la ligne de
commande, lisible par **tout utilisateur du serveur** avec `ps`. Passe-le par
l'environnement :

```bash
GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=http.extraHeader \
GIT_CONFIG_VALUE_0="Authorization: Basic $b64" git clone …
```

### 4 Chromium (Playwright) sous Debian 13

`npx playwright install-deps` réclame des paquets Ubuntu (`ttf-unifont`…)
absents de Debian 13 et échoue. Installe la liste toi-même (noms en `t64`), puis
vérifie qu'il ne manque rien :

```bash
apt-get install -y libnss3 libnspr4 libatk1.0-0t64 libatk-bridge2.0-0t64 \
  libcups2t64 libasound2t64 libdrm2 libxkbcommon0 libxcomposite1 libxdamage1 \
  libxfixes3 libxrandr2 libgbm1 libpango-1.0-0 libcairo2 fonts-liberation
ldd ~/.cache/ms-playwright/chromium-*/chrome-linux/chrome | grep "not found"
```

### 5 La connexion qui se renouvelle

La connexion de Claude Code se renouvelle seule, et chaque renouvellement
invalide le précédent. Copiée trop tôt, elle peut être périmée à l'arrivée :
c'est pourquoi la copie finale se fait **après** l'arrêt de l'ancien agent.
Au pire, un `/login` sur le nouveau serveur suffit.

### 6 Le test de connexion qui coupe les bots

Pour vérifier la connexion avant de démarrer l'agent, on lance un
`claude -p "Réponds seulement OK"` sur le nouveau serveur. Mais ce Claude de test
charge aussi les **plugins** de l'agent (bots Discord, Telegram…), qui échouent
en mode non interactif. Claude Code **garde cet échec en cache** une quinzaine
de minutes (« recent failure cached ») : l'agent, démarré juste après, a sauté
la connexion de ses bots et est resté muet jusqu'à un `/mcp` manuel.

Fais le test sans aucun serveur MCP :

```bash
claude -p "Réponds seulement OK" --strict-mcp-config
```

Et prévois un canal d'alerte indépendant des plugins (un simple `curl` vers
l'API d'un bot) pour annoncer la fin de la bascule même si la messagerie
principale ne répond pas.

### 7 L'archive chargée en mémoire

`curl --data-binary @archive` charge **tout le fichier en mémoire** avant de
l'envoyer. Avec une archive de 1,6 Go sur un serveur de 4 Go, le garde-fou
mémoire (`earlyoom`) tuait l'envoi sans message clair, plusieurs jours de
suite. `curl -T archive` envoie en flux depuis le disque.

### 8 Les autres pièges

- **`/tmp` en mémoire** : sur beaucoup de VPS, `/tmp` est un *tmpfs* de
  quelques Go ; un clone de 1,8 Go y a échoué. Mets les gros temporaires sur
  le disque (`TMPDIR=~/.cache/tmp`).
- **Jetons filtrés par IP** : un jeton d'API limité aux adresses de l'ancien
  serveur cesse de fonctionner. Liste ces jetons avant et ajoute les nouvelles
  adresses (IPv4 **et** IPv6) avant la bascule.
- **`tmux` de root depuis un compte sudo** : la session appartient à root,
  donc `sudo tmux attach -t restore`.
- **Saisie de la phrase de passe** : rien ne s'affiche, c'est normal.
- **Dépendances npm** : `npm ci` peut refuser un conflit de versions que
  l'ancien serveur avait accepté ; prévois `--legacy-peer-deps` en repli.
- **Dépôt de sauvegarde qui gonfle** : un fichier chiffré change entièrement
  à chaque chiffrement, donc Git ne déduplique rien. Ne réenregistre les
  secrets que s'ils ont changé.

## Sécurité

- **Compte dédié sans sudo** pour l'agent. Ne le fais jamais tourner dans un
  compte qui a `sudo` (souvent l'utilisateur par défaut de l'image) : ce
  serait lui donner root.
- **Clé SSH dédiée à la migration**, ajoutée par un humain, retirée après.
  Vérifie l'empreinte de l'hôte avant la première connexion :
  `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` côté serveur.

Un plafond mémoire sur le service de l'agent évite qu'il fasse tomber la
machine :

```ini
# ~/.config/systemd/user/claude-agent.service.d/memoire.conf
[Service]
MemoryHigh=50%
MemoryMax=60%
Restart=always
```

## Checklist

- [ ] Sauvegarde automatique en service, archive des conversations à jour
- [ ] Phrase de passe retrouvée dans le gestionnaire de mots de passe
- [ ] Nouveau serveur : même nom de compte, même UID/GID, *linger* activé
- [ ] Répétition `--sans-demarrage` réussie, journal relu
- [ ] Aucune activation sur le nouveau serveur avant la bascule
- [ ] Jetons filtrés par IP mis à jour
- [ ] Pré-copie faite
- [ ] Essai à blanc du script de bascule (chemin heureux + bot manquant)
- [ ] Jour J : minuteurs arrêtés → dernière sauvegarde → agent arrêté → copie finale → démarrage
- [ ] Les bots sont connectés (un processus par plugin), pas seulement le service
- [ ] L'agent répond depuis le nouveau serveur
- [ ] Rappels et tâches planifiées de session réarmés
- [ ] Clé de migration retirée ; ancien serveur résilié après une semaine
