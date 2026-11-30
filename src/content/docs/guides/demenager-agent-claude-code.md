---
title: Déménager un agent Claude Code d'un serveur à l'autre
description: Sauvegarde chiffrée de la mémoire et de la configuration, script de restauration, répétition à blanc, bascule sans doublon et les embûches réelles d'une migration de VPS.
sidebar:
  label: Déménager un agent Claude Code
---

Un agent Claude Code qui tourne en continu sur un serveur — avec sa mémoire,
ses réglages, ses jetons, ses bots de messagerie et ses tâches planifiées —
finit un jour par devoir changer de machine : serveur trop petit, fin de
contrat, panne. Cette page décrit une méthode éprouvée pour le déménager
**sans rien perdre**, et surtout les pièges rencontrés en vrai.

**Conventions utilisées dans les exemples**

| Symbole | Signification |
| --- | --- |
| `agent` | compte Linux dédié dans lequel tourne l'agent |
| `alice` | ton compte d'administration (avec `sudo`) |
| `203.0.113.10` | ancien serveur (adresse de documentation) |
| `203.0.113.20` | nouveau serveur (adresse de documentation) |
| `exemple/agent-memoire` | dépôt Git **privé** de sauvegarde |
| `claude-agent.service` | service systemd qui fait tourner l'agent |

:::note
Les adresses `203.0.113.0/24` (RFC 5737) et `2001:db8::/32` (RFC 3849) sont
réservées à la documentation : remplace-les par les tiennes.
:::

**Version express** — le chemin heureux, détaillé plus bas.

```bash
# ancien serveur, compte agent : arrêter, puis dernière sauvegarde
systemctl --user stop claude-agent
~/agent-memoire/sync.sh --final

# nouveau serveur, en root : restaurer (demande la phrase de passe)
git clone https://github.com/exemple/agent-memoire && cd agent-memoire
./restore.sh

# nouveau serveur, compte agent : vérifier la connexion, démarrer
claude            # puis /exit
systemctl --user start claude-agent
```

---

## 1. Ce qui fait « l'agent »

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

## 2. Le principe de la sauvegarde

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

### Ce qui ne rentre pas dans Git

L'historique des conversations pèse vite plusieurs centaines de Mo, voire
plusieurs Go. GitHub refuse les fichiers de plus de 100 Mo et garderait chaque
version. Il part donc, compressé et chiffré, comme **unique pièce jointe d'une
release** (une seule copie, remplacée chaque jour), avec les *git bundles* des
commits introuvables ailleurs (dépôts sans origine, commits non poussés).

:::caution
Une pièce jointe de release est limitée à **2 Gio**. Surveille la taille et
prévois de découper l'archive avant d'atteindre la limite.
:::

### Quand sauvegarder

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

## 3. Le script de restauration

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

## 4. La répétition à blanc

**Ne fais jamais la vraie bascule sans répétition.** Ajoute au script une
option qui restaure tout mais n'active **rien** :

```bash
if [[ ${1:-} == --sans-demarrage ]]; then NOSTART=1; fi
# … à la fin :
if [[ -n $NOSTART ]]; then
  # supprimer aussi les liens d'activation copiés (voir embûche 6.2)
  find /home/agent/.config/systemd/user -path '*.wants/*' -type l -delete
else
  systemctl --user enable --now …
fi
```

Tu la lances sur le nouveau serveur pendant que l'ancien tourne encore. La
nôtre a révélé cinq problèmes, tous invisibles dans un test local (section 6).

## 5. La bascule

### 5.1 Pré-copie

Si tu as un accès direct entre les deux serveurs, copie tout le dossier du
compte, pendant que l'agent tourne encore. C'est long, mais sans interruption :

```bash
nice -n 10 ionice -c3 rsync -aH --numeric-ids \
  --exclude '/.config/systemd/user/*.wants/' \
  ~/ root@203.0.113.20:/home/agent/
```

`--numeric-ids` suppose le **même UID/GID** des deux côtés : crée le compte
avec `useradd -u <uid>` identique.

### 5.2 Le jour J, dans cet ordre

1. Ancien serveur : arrêter les minuteurs (sauvegarde, tâches planifiées).
2. Ancien serveur : dernière sauvegarde (`sync.sh --final`), filet de sécurité.
3. Ancien serveur : arrêter et désactiver l'agent.
4. Copie finale : le même `rsync` avec `--delete`, qui ne transfère que les
   différences.
5. Nouveau serveur : vérifier la connexion Claude (sans plugins, voir 6.6),
   activer minuteurs et agent.
6. Vérifier que les **bots sont connectés**, pas seulement que le service
   tourne : un processus par plugin de messagerie. S'il en manque, redémarrer
   la session une fois, puis revenir en arrière.
7. Annoncer le résultat par un canal indépendant des plugins (un `curl` vers
   l'API d'un bot d'alerte), puis l'agent confirme sur sa messagerie.

:::caution
« Le service tourne » ne veut pas dire « l'agent est joignable ». Lors de notre
bascule, le contrôle final ne regardait que le service : il a annoncé un succès
alors que les bots n'étaient pas connectés, et il a fallu une intervention
manuelle. Un contrôle de fin de bascule doit tester ce que l'humain utilise.
:::

:::danger
**Jamais deux agents en même temps.** Les deux bots se disputeraient les
messages (Telegram n'accepte qu'un seul lecteur par jeton) et les deux
serveurs pousseraient des sauvegardes concurrentes.
:::

L'agent peut piloter la bascule lui-même s'il la confie à une unité
indépendante, qui survit à son propre arrêt :

```bash
systemd-run --user --unit=bascule --on-active=60 ~/bascule.sh
```

Ce script prévoit un **retour arrière automatique** : si la copie finale, la
vérification de la connexion ou le démarrage à distance échoue, il arrête le
nouvel agent et relance l'ancien.

Le contrôle des bots, dans ce script, ressemble à ceci (une commande lancée
sur le nouveau serveur via `ssh`) :

```bash
# Un processus « bun server.ts » par plugin de messagerie (ici Discord + Telegram).
bots_up() { as_new "pgrep -u agent -f \"[b]un server[.]ts\" | wc -l" | grep -qx 2; }
if ! bots_up; then
  as_new "systemctl --user restart claude-agent"; sleep 90
  bots_up || rollback "bots non connectés"
fi
```

Deux détails comptent. Le motif `[b]un` empêche `pgrep` de se compter
lui-même, puisque sa propre ligne de commande contient `[b]un` et pas `bun`.
Et pas de guillemet simple dans la commande : `as_new` l'entoure déjà de
guillemets simples pour `runuser -c '…'`.

### 5.3 L'essai à blanc du script de bascule

Une bascule ne se rejoue pas à volonté, puisque chaque essai coupe l'agent.
Donne donc au script un mode où les actions sont **affichées** au lieu d'être
faites, et où les vérifications en lecture seule tournent **pour de vrai** :

```bash
act() { if [[ ${ESSAI:-} == 1 ]]; then echo "[essai] $*"; else "$@"; fi; }
if [[ ${ESSAI:-} == 1 ]]; then
  systemctl() { echo "[essai] systemctl $*"; }
  sleep() { :; }
  as_new() {   # sur CE serveur, avec les mêmes guillemets qu'à distance
    if [[ $1 =~ (enable|disable|restart|send-keys) ]]; then echo "[essai] là-bas : $1" >&2
    else bash -c "$1"; fi
  }
fi
```

```bash
ESSAI=1 ./bascule.sh                               # chemin heureux
ESSAI=1 BOTS_PATTERN='[b]un absent' ./bascule.sh   # bot manquant → retour arrière
```

Ces deux essais, plus un `claude -p --strict-mcp-config` lancé à côté de
l'agent en service, couvrent tout ce qui a raté chez nous, sans aucune
coupure. Seul un vrai aller-retour entre deux serveurs teste le reste.

Si un **deuxième agent** tourne sur le serveur, fais-en un témoin plutôt qu'un
chef d'orchestre. Il vérifie de l'extérieur que l'ancien agent s'est bien arrêté
(`ps -u agent`), puis que le nouveau répond dans les dix minutes, et te
prévient sinon. Il n'a besoin d'aucun accès au compte `agent`. Lui confier la
bascule elle-même voudrait dire lui donner tous les jetons et toutes les clés
du premier.

## 6. Les embûches réelles

### 6.1 Un clone SSH bloqué sur une question invisible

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

### 6.2 Les liens d'activation copiés

`~/.config/systemd/user/` contient des liens `*.wants/` : copier ce dossier,
c'est **copier les activations**. Sur la machine de répétition, rien ne
tournait… jusqu'au prochain redémarrage, qui aurait lancé un deuxième agent.
Supprime ces liens en répétition et exclus-les de la pré-copie.

### 6.3 Le jeton visible dans `ps`

`git -c http.extraHeader="Authorization: …" clone` met le jeton sur la ligne de
commande, lisible par **tout utilisateur du serveur** avec `ps`. Passe-le par
l'environnement :

```bash
GIT_CONFIG_COUNT=1 GIT_CONFIG_KEY_0=http.extraHeader \
GIT_CONFIG_VALUE_0="Authorization: Basic $b64" git clone …
```

### 6.4 Chromium (Playwright) sous Debian 13

`npx playwright install-deps` réclame des paquets Ubuntu (`ttf-unifont`…)
absents de Debian 13 et échoue. Installe la liste toi-même (noms en `t64`), puis
vérifie qu'il ne manque rien :

```bash
apt-get install -y libnss3 libnspr4 libatk1.0-0t64 libatk-bridge2.0-0t64 \
  libcups2t64 libasound2t64 libdrm2 libxkbcommon0 libxcomposite1 libxdamage1 \
  libxfixes3 libxrandr2 libgbm1 libpango-1.0-0 libcairo2 fonts-liberation
ldd ~/.cache/ms-playwright/chromium-*/chrome-linux/chrome | grep "not found"
```

### 6.5 La connexion qui se renouvelle

La connexion de Claude Code se renouvelle seule, et chaque renouvellement
invalide le précédent. Copiée trop tôt, elle peut être périmée à l'arrivée :
c'est pourquoi la copie finale se fait **après** l'arrêt de l'ancien agent.
Au pire, un `/login` sur le nouveau serveur suffit.

### 6.6 Le test de connexion qui coupe les bots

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

### 6.7 L'archive chargée en mémoire

`curl --data-binary @archive` charge **tout le fichier en mémoire** avant de
l'envoyer. Avec une archive de 1,6 Go sur un serveur de 4 Go, le garde-fou
mémoire (`earlyoom`) tuait l'envoi sans message clair, plusieurs jours de
suite. `curl -T archive` envoie en flux depuis le disque.

### 6.8 Les autres pièges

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

## 7. Sécurité

- **Compte dédié sans sudo** pour l'agent. Ne le fais jamais tourner dans un
  compte qui a `sudo` (souvent l'utilisateur par défaut de l'image) : ce
  serait lui donner root.
- **Clé SSH dédiée à la migration**, ajoutée par un humain, retirée après.
  Vérifie l'empreinte de l'hôte avant la première connexion :
  `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` côté serveur.
- **Plafond mémoire** sur le service de l'agent, proportionnel à la RAM :

  ```ini
  # ~/.config/systemd/user/claude-agent.service.d/memoire.conf
  [Service]
  MemoryHigh=50%
  MemoryMax=60%
  Restart=always
  ```

## 8. Retour arrière

Garde l'ancien serveur **éteint mais intact** une semaine. Si le nouveau pose
problème : arrête l'agent et ses minuteurs dessus, réactive-les sur l'ancien.
Ce qui a changé entre-temps se récupère avec le même `rsync`, dans l'autre sens.

## 9. Checklist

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
