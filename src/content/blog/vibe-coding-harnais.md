---
title: "Vibe coding : poser le harnais avant d'écrire la première ligne"
description: "Le code produit par une IA sans contrôle grossit vite, se duplique et devient illisible. Ce que disent les études, puis un guide pour démarrer un projet JavaScript ou Python avec un harnais : architecture, règles vérifiées par la machine, tests et revue."
date: 2026-12-16
category: Programmation
tags: [ia, vibe coding, agents, architecture, qualité du code, javascript, python]
cover: /covers/vibe-coding-harnais.svg
---

Quiconque a lancé un projet en « vibe coding » connaît la courbe : les premiers jours sont grisants, puis le dépôt enfle. Les fonctions s'allongent, la même logique apparaît en trois endroits, chaque correction ajoute une couche, et un jour on ouvre un fichier qu'aucun humain n'a lu ni ne saurait expliquer. Ce n'est pas une impression : plusieurs études mesurent ce gonflement. La bonne nouvelle, c'est qu'il se prévient. Pas en relisant plus fort après coup, mais en posant **dès le départ** un harnais : une architecture simple, des règles que la machine vérifie à chaque modification, et des tests qui disent à l'agent quand il a fini.

## L'essentiel

- Le terme vient d'Andrej Karpathy (février 2025) : coder en « s'abandonnant aux vibes » et en oubliant que le code existe.[^1] Simon Willison le résume ainsi : construire un logiciel avec un LLM **sans relire le code qu'il écrit**.[^2]
- Les mesures convergent : après l'adoption de Cursor, les dépôts étudiés voient leurs avertissements d'analyse statique monter de **30 %** et leur complexité de **42 %**, durablement, alors que le gain de vitesse disparaît après deux mois.[^3]
- Le code généré contient en moyenne **63 % de « code smells »** de plus que des solutions de référence.[^4] Sur les mêmes problèmes, un modèle peut écrire **trois fois plus de lignes** qu'un autre.[^5]
- La refactorisation s'effondre : la part de code déplacé (le signe qu'on réorganise) passe de 21 % en 2022 à moins de 4 % en 2026, pendant que le copier-coller grimpe.[^6]
- Le remède documenté s'appelle **harness engineering** : guider l'agent avant qu'il agisse (instructions, architecture) et le contrôler après (types, linters, tests, règles de dépendances), de préférence par des contrôles **déterministes** plutôt que par une autre IA.[^7][^8]

## Vibe coding, codage assisté : ce n'est pas la même chose

Karpathy décrivait un usage de loisir : accepter toutes les modifications, coller les erreurs dans le chat, ne plus lire les différences.[^1] Willison insiste sur la frontière : utiliser un LLM pour écrire du code n'est pas du vibe coding tant qu'on relit, teste et comprend ce qui est produit. Sa règle personnelle : ne rien committer qu'il ne saurait expliquer à quelqu'un d'autre.[^2] Il a depuis proposé « vibe engineering » pour l'usage professionnel, où l'on reste « responsable du logiciel produit », et liste les pratiques qui rendent les agents efficaces : tests automatisés, plan préalable, documentation, gestion de versions, intégration continue, revue de code.[^9]

Kent Beck trace la même ligne avec « augmented coding » : en vibe coding, on ne regarde que le comportement du système ; en codage augmenté, on se soucie du code, de sa complexité, des tests et de leur couverture.[^10]

> **En clair**
> Le vibe coding n'est pas un défaut en soi : pour un prototype jetable, c'est parfait. Le problème commence quand un prototype devient un produit sans que personne n'ait jamais décidé de reprendre la main sur le code.

## Ce que disent les mesures

### Plus de code, plus complexe

L'étude la plus solide à ce jour compare **806 dépôts GitHub** ayant adopté Cursor à 1 380 dépôts témoins comparables (méthode des différences de différences). Le premier mois, les lignes ajoutées bondissent de **281 %**, de 48 % le deuxième, puis plus rien de significatif. En revanche, les avertissements d'analyse statique augmentent de **30,3 %** et la complexité du code de **41,6 %**, et ces hausses persistent.[^3] Une étude de suivi sur les agents autonomes trouve le même profil : environ +18 % d'avertissements et +39 % de complexité cognitive.[^11]

Sur le contenu lui-même, une analyse de code produit par plusieurs LLM relève en moyenne **63,3 %** de « code smells » de plus que les solutions de référence, avec un écart plus marqué sur les tâches complexes et orientées objet.[^4] Sonar, qui a soumis plus de 4 400 exercices Java à plusieurs modèles, observe qu'un modèle comme Claude Sonnet 4 produit **plus de trois fois plus de lignes** qu'OpenCoder-8B pour les mêmes problèmes, et que les « code smells » représentent plus de 90 % des défauts trouvés, quel que soit le modèle.[^5] L'article de recherche associé ne trouve **aucune corrélation** entre le taux de réussite aux tests et la qualité ou la sécurité du code.[^12]

### Moins de refactorisation, plus de copier-coller

GitClear, qui analyse l'historique de modifications de grands volumes de dépôts, mesure la part de code **déplacé** (réorganisé, factorisé) et la part de code **copié-collé**. Sur 623 millions de modifications entre 2023 et 2026, le code déplacé passe de 21 % (2022) à 3,8 % (2026), le copier-coller de 9,4 % à 15,7 %, et les blocs dupliqués de 40 à 73 par million de lignes.[^6] Autrement dit : on ajoute, on ne range plus.

### Une impression de vitesse qui trompe

Dans un essai contrôlé de METR (2025), 16 développeurs open source expérimentés, travaillant sur leurs propres dépôts, ont mis **19 % de temps en plus** avec l'IA, alors qu'ils pensaient avoir gagné 20 %.[^13] METR a depuis revu son protocole et juge ses nouvelles estimations peu fiables, parce que beaucoup de développeurs refusaient les tâches à faire sans IA : le chiffre exact est donc discuté, mais l'écart entre ressenti et mesure reste la leçon.[^14]

Le rapport DORA 2025 de Google (près de 5 000 répondants) va dans le même sens à l'échelle des équipes : l'IA est désormais associée à plus de débit, mais toujours à **moins de stabilité** des livraisons. Sa formule : « l'IA ne répare pas une équipe ; elle amplifie ce qui est déjà là ».[^15]

### La sécurité suit la même pente

Dans une étude de Stanford, les participants aidés par un assistant ont écrit un code **moins sûr** que les autres, tout en étant **plus convaincus** de sa sûreté.[^16] Veracode, sur plus de 100 modèles, trouve des failles du Top 10 OWASP dans **45 %** des échantillons (43 % en JavaScript, 38 % en Python), sans amélioration avec les modèles plus récents.[^17]

> **En clair**
> L'IA n'écrit pas du mauvais code par malveillance : elle optimise pour « ça marche maintenant ». Sans contrainte, chaque demande se résout en **ajoutant** — une branche, une fonction, un fichier — rarement en simplifiant ce qui existe. La dette s'accumule au rythme de la production, c'est-à-dire très vite.

## Le harnais : guider avant, contrôler après

Birgitta Böckeler (Thoughtworks), sur le site de Martin Fowler, résume le cadre : **agent = modèle + harnais**. Le harnais combine des **guides**, qui orientent l'agent avant qu'il agisse (instructions, conventions, architecture), et des **capteurs**, qui l'informent après (tests, types, linters, revue).[^7] Elle distingue deux familles de capteurs : les contrôles **calculés** — déterministes, rapides, exécutés par le processeur — et les contrôles **inférés**, comme une revue par un autre modèle. Les premiers sont ceux sur lesquels on peut compter.

L'exemple le plus abouti publié vient d'OpenAI : une équipe a construit en cinq mois un produit d'environ un million de lignes sans écrire une ligne à la main. Ce qui a rendu cela tenable, ce n'est pas le modèle mais le harnais : un fichier d'instructions court (une centaine de lignes, « une carte, pas un manuel de 1 000 pages »), une **architecture en couches imposée par des linters et des tests structurels**, dont les messages d'erreur expliquent à l'agent comment corriger, des technologies volontairement « ennuyeuses », et un nettoyage régulier du code bâclé — d'abord à la main tous les vendredis, puis par des agents dédiés.[^8] Böckeler note que toutes ces mesures visent la **maintenabilité à long terme**.[^18]

<figure>
	<img src="/figures/harnais-agent.svg" alt="Schéma : l'agent reçoit des guides en entrée (instructions, architecture, spécification) et passe par des capteurs en sortie (types, linters, règles d'architecture, tests) avant qu'une modification soit acceptée" />
	<figcaption>Le harnais : des guides avant l'action, des capteurs après. Plus les capteurs sont déterministes, plus l'agent peut se corriger seul.</figcaption>
</figure>

Le principe directeur, Anthropic l'énonce pour les agents en général : chercher **la solution la plus simple possible** et n'ajouter de la complexité que quand elle est nécessaire.[^19] C'est aussi la vieille sagesse du métier : Rich Hickey distingue le **simple** (non entrelacé) du **facile** (à portée de main) — et une IA choisit toujours le facile.[^20] Kernighan rappelait que déboguer est deux fois plus dur qu'écrire : si l'on écrit le code le plus astucieux possible, on n'est par définition pas assez malin pour le déboguer.[^21]

## Étape 1 — Choisir une architecture que l'agent ne peut pas contourner

Une architecture n'aide l'agent que si elle est **simple à énoncer** et **vérifiable par un outil**. Trois motifs s'y prêtent particulièrement bien.

**Cœur fonctionnel, coquille impérative.** Toute la logique métier vit dans des fonctions pures (des données en entrée, des données en sortie, aucun accès disque, réseau ou base) ; une fine coquille autour s'occupe des entrées-sorties.[^22] C'est le motif le plus rentable avec une IA : le cœur se teste sans simulacres, et la coquille, presque sans conditions, laisse peu de place aux détours.

**Ports et adaptateurs (architecture hexagonale).** L'application parle au monde extérieur à travers des interfaces (« ports ») ; chaque technologie (HTTP, base, fichier, test) est un adaptateur interchangeable.[^23] Pour l'agent, la règle tient en une phrase : « le domaine n'importe jamais l'infrastructure ».

**Tranches verticales.** Plutôt qu'une couche « services » géante, une fonctionnalité = un dossier qui contient tout ce qu'il lui faut, avec le moins de dépendances possible entre dossiers.[^24] L'agent travaille dans une tranche à la fois ; ses dégâts restent locaux.

Une arborescence de départ qui combine les trois, valable en TypeScript comme en Python :

```text
src/
  core/            # logique pure : aucun import de io/ ni de bibliothèque d'accès
    pricing.ts
    pricing.test.ts
  features/
    checkout/      # une tranche : orchestration + adaptateurs propres à la fonctionnalité
      handler.ts
  io/              # adaptateurs : base de données, HTTP, fichiers
    db.ts
  main.ts          # assemblage, rien d'autre
```

Ajouter à cela le conseil de John Ousterhout : préférer des **modules profonds**, avec une interface petite qui cache beaucoup de travail, plutôt qu'une myriade de petites classes qui se contentent de se passer la main.[^25] Une IA a tendance à faire l'inverse : multiplier les couches minces, les fabriques et les interfaces à une seule implémentation.

## Étape 2 — Transformer l'architecture en règles exécutables

Une règle écrite dans un fichier d'instructions est une suggestion ; une règle vérifiée par un outil est une contrainte. Le guide de Claude Code le dit sans détour : ce qui doit se produire à chaque fois doit être un **hook** ou une règle bloquante, le fichier d'instructions est réservé aux recommandations.[^26]

**Les dépendances.** En JavaScript/TypeScript, [dependency-cruiser](https://github.com/sverweij/dependency-cruiser) valide le graphe d'imports selon vos règles.[^27] En Python, [import-linter](https://import-linter.readthedocs.io/) fait de même avec des « contrats » (couches, indépendance, interdictions).[^28]

```js
// .dependency-cruiser.cjs — extrait
module.exports = {
  forbidden: [
    { name: "core-stays-pure", severity: "error",
      comment: "core/ ne dépend que de lui-même : déplacer l'accès aux données dans io/",
      from: { path: "^src/core" }, to: { path: "^src/(io|features)" } },
    { name: "no-circular", severity: "error", from: {}, to: { circular: true } },
  ],
};
```

```toml
# pyproject.toml — import-linter
[tool.importlinter]
root_package = "app"

[[tool.importlinter.contracts]]
name = "Couches : features -> core, io -> core, jamais l'inverse"
type = "layers"
layers = ["app.main", "app.features", "app.io", "app.core"]
```

Le message (`comment`) compte : OpenAI écrit ses messages d'erreur de lint **pour l'agent**, avec la correction attendue, de sorte qu'il se répare sans intervention humaine.[^8]

**La taille et la complexité.** Ce sont les garde-fous directs contre la verbosité. ESLint propose `complexity` (20 par défaut), `max-depth` (4), `max-params` (3), `max-lines-per-function` (50) et `max-lines` par fichier (300) — aucune n'est active dans la configuration recommandée, il faut les activer.[^29] Ruff, en Python, offre `C901` (complexité de McCabe, 10 par défaut), `PLR0913` (5 arguments), `PLR0912` (12 branches), `PLR0915` (50 instructions).[^30]

```js
// eslint.config.js — extrait
export default [{
  rules: {
    complexity: ["error", 10],
    "max-depth": ["error", 3],
    "max-params": ["error", 3],
    "max-lines-per-function": ["error", { max: 40, skipBlankLines: true, skipComments: true }],
    "max-lines": ["error", { max: 250, skipBlankLines: true, skipComments: true }],
  },
}];
```

```toml
# pyproject.toml — Ruff
[tool.ruff.lint]
select = ["E", "F", "B", "SIM", "C90", "PL", "UP", "RET"]

[tool.ruff.lint.mccabe]
max-complexity = 10

[tool.ruff.lint.pylint]
max-args = 4
max-branches = 10
max-statements = 40
```

Les seuils plus serrés que les valeurs par défaut sont un choix : sur un projet neuf, il est facile de les tenir, et ils obligent l'agent à découper plutôt qu'à empiler. Sur un projet existant, partir des valeurs par défaut et resserrer.

**Les types.** `"strict": true` dans `tsconfig.json`, éventuellement `noUncheckedIndexedAccess` en plus ;[^31] `mypy --strict` ou Pyright en mode `strict` côté Python.[^32][^33] Les types sont le capteur le moins cher : ils rejettent instantanément une grande partie des erreurs qu'un agent commet en changeant une signature.

**Le point de passage obligé.** Une seule commande qui lance tout (`npm run check` ou `make check`), appelée par un hook [pre-commit](https://pre-commit.com/)[^34], par l'intégration continue, **et par l'agent lui-même**. Avec Claude Code, un hook d'arrêt peut empêcher l'agent de déclarer la tâche finie tant que cette commande échoue.[^26]

```json
{
  "scripts": {
    "check": "tsc --noEmit && eslint . && depcruise src && vitest run"
  }
}
```

## Étape 3 — Écrire un fichier d'instructions court

`AGENTS.md` est devenu la convention commune : un « README pour les agents », reconnu par la plupart des outils et utilisé par plus de 60 000 projets open source.[^35] (Claude Code lit `CLAUDE.md`, qui peut simplement renvoyer vers `AGENTS.md`.) Deux pièges : le trop long, et le vague. Anthropic rappelle que chaque ligne de ce fichier consomme un peu de l'attention du modèle à chaque tâche,[^26] et Böckeler conseille de construire ces règles **progressivement**, au fil des erreurs observées, plutôt que d'écrire d'emblée un règlement.[^36]

Un point de départ d'une trentaine de lignes :

```markdown
# AGENTS.md

## Commandes
- Tout vérifier : `npm run check` (types, lint, architecture, tests). Doit passer avant de rendre la main.
- Un test : `npx vitest run src/core/pricing.test.ts`

## Architecture
- `src/core/` : fonctions pures. Jamais d'import de `io/`, de `features/`, ni d'accès réseau/disque.
- `src/features/<nom>/` : une fonctionnalité par dossier. Pas d'import entre fonctionnalités.
- `src/io/` : adaptateurs (base, HTTP). Pas de logique métier.

## Style
- Le plus simple qui marche. Pas d'abstraction pour un seul cas d'usage.
- Avant d'écrire une fonction, chercher si elle existe déjà (`grep`). Réutiliser plutôt que dupliquer.
- Pas de dépendance nouvelle sans le demander.
- Une modification = un sujet. Ne pas reformater ni « améliorer » le code voisin.
- Supprimer le code mort plutôt que le commenter.

## Tests
- Toute règle métier dans `core/` a un test. Écrire le test d'abord.
- Ne jamais supprimer ni désactiver un test pour faire passer la suite.
```

Chaque fois que l'agent commet une erreur qui revient, ajoutez **une** ligne — et si elle peut devenir une règle de lint ou un test, faites-en une règle de lint ou un test.

Pour les règles de style propres à chaque langage — PEP 8 et le Zen de Python, le guide TypeScript de Google, Prettier, typescript-eslint — et un `AGENTS.md` type par langage, voir les deux articles compagnons : [Python : les guides de style à donner à son agent IA](/blog/python-guides-de-style-agents/) et [JavaScript et TypeScript : les guides de style à donner à son agent IA](/blog/javascript-typescript-guides-de-style-agents/).

## Étape 4 — Planifier, tester d'abord, avancer par petits pas

**Un plan avant le code.** Demandez d'abord un plan (fichiers touchés, fonctions créées, ce qui sera réutilisé), relisez-le, puis faites exécuter. C'est le moment le moins cher pour refuser une abstraction inutile. Le développement piloté par spécification (« spec-driven development ») pousse l'idée plus loin ; Thoughtworks le classe encore « à évaluer » et Böckeler note que les outils actuels produisent souvent des spécifications longues et répétitives, difficiles à relire.[^37][^38] Une page de plan suffit le plus souvent.

**Le test comme contrat.** Kent Beck fait travailler son agent en TDD strict — rouge, vert, refactorisation — et interdit de mélanger changements de structure et changements de comportement dans un même commit.[^10] Il liste les signaux d'alerte : l'agent qui tourne en rond, qui ajoute des fonctionnalités non demandées, ou qui **désactive ou supprime des tests**. Pour vérifier que les tests vérifient vraiment quelque chose, le test de mutation ([Stryker](https://stryker-mutator.io/docs/) en JS/TS, [mutmut](https://github.com/boxed/mutmut) en Python) modifie le code et regarde si un test échoue ;[^39] les tests par propriétés ([fast-check](https://fast-check.dev/), [Hypothesis](https://hypothesis.readthedocs.io/)) explorent des entrées que ni vous ni l'agent n'auriez imaginées.[^40]

**Des diffs lisibles.** Une tâche = une petite modification qu'un humain peut relire en quelques minutes. Si le diff dépasse quelques centaines de lignes, c'est en général que la tâche était trop large ou que l'agent a dupliqué au lieu de réutiliser.

## Étape 5 — Relire pour simplifier, pas pour ajouter

La revue reste indispensable, mais elle a un piège propre aux IA. Le guide de Claude Code l'écrit en toutes lettres : un relecteur à qui l'on demande de trouver des problèmes en trouvera **toujours** ; si l'on corrige tout, on finit avec des couches d'abstraction en plus et des tests pour des cas impossibles.[^26] Une revue par IA doit donc être cadrée : comparer le code à la spécification, ignorer le style (déjà couvert par les linters), et chercher en priorité **ce qui peut être supprimé**.

Questions à poser à chaque relecture, humaine ou non :

- Ce code existe-t-il déjà ailleurs dans le dépôt ?
- Cette abstraction a-t-elle plus d'un utilisateur aujourd'hui ? Sinon, YAGNI : on n'en aura sans doute pas besoin, et elle coûte à chaque modification future.[^41]
- Puis-je expliquer cette fonction en une phrase ? Willison ne committe rien qu'il ne saurait expliquer.[^2]
- Qu'est-ce qui casse si je supprime ce bloc ? Si aucun test n'échoue, soit le bloc est inutile, soit il manque un test.

Enfin, réservez du temps au rangement. OpenAI consacrait un jour par semaine à nettoyer le code bâclé avant de l'automatiser.[^8] Sans ce temps, la courbe de GitClear — on ajoute, on ne range plus — devient celle de votre dépôt.[^6]

## Démarrer un projet : la liste

1. Choisir l'architecture (cœur pur, adaptateurs, tranches) et créer l'arborescence **vide** à la main.
2. Activer les types stricts, le linter avec seuils de complexité et de taille, et les règles de dépendances — avant la première fonctionnalité.
3. Écrire une commande `check` unique ; la brancher sur pre-commit, l'intégration continue et le hook d'arrêt de l'agent.
4. Écrire un `AGENTS.md` de trente lignes : commandes, architecture, style, tests.
5. Pour chaque fonctionnalité : plan → test → code → `check` → relecture d'un petit diff.
6. Transformer chaque erreur récurrente en règle automatique ; à défaut, en une ligne d'`AGENTS.md`.
7. Planifier un rangement régulier : supprimer, fusionner, renommer.

## Ce que l'on ne sait pas

- **Aucune étude ne compare directement** le volume de code d'une IA à celui d'un bon développeur sur la même tâche. Les chiffres disponibles comparent des modèles entre eux,[^5] ou des dépôts avant et après adoption d'un outil.[^3]
- **Plusieurs sources sont des éditeurs** d'outils de qualité de code (GitClear, Sonar, Veracode) : leurs méthodes sont publiées mais ils ont intérêt au constat. Les études universitaires citées (CMU, Stanford) vont dans le même sens.
- **L'effet sur la productivité est disputé** : METR lui-même juge ses dernières mesures peu fiables,[^14] et les corrélations de DORA ne sont pas des causalités.[^15]
- **Les seuils proposés** (complexité 10, 40 lignes par fonction…) sont des choix de départ, pas des valeurs démontrées : à ajuster au projet.
- **Le harnais vérifie la structure mieux que le comportement** : Böckeler souligne que la vérification fonctionnelle reste le point faible des approches publiées.[^18][^7]

[^1]: Wikipedia, « Vibe coding » (citant le message d'Andrej Karpathy du 2 février 2025) — https://en.wikipedia.org/wiki/Vibe_coding

[^2]: Simon Willison, « Not all AI-assisted programming is vibe coding (but vibe coding rocks) », 19 mars 2025 — https://simonwillison.net/2025/Mar/19/vibe-coding/

[^3]: H. He, C. Miller, S. Agarwal, C. Kästner, B. Vasilescu (Carnegie Mellon), « Speed at the Cost of Quality? », MSR 2026 — https://arxiv.org/abs/2511.04427

[^4]: D. Ghosh Paul, H. Zhu, I. Bayley, « Investigating The Smells of LLM Generated Code », octobre 2025 — https://arxiv.org/abs/2510.03029

[^5]: Sonar (éditeur), « The coding personalities of leading LLMs », 13 août 2025 — https://www.sonarsource.com/blog/the-coding-personalities-of-leading-llms

[^6]: GitClear (éditeur), « Write-Only Mode: AI Code Quality in 2026 » — https://www.gitclear.com/write_only_mode_ai_research

[^7]: Birgitta Böckeler, « Harness engineering for coding agent users », martinfowler.com, 2 avril 2026 — https://www.martinfowler.com/articles/exploring-gen-ai/harness-engineering.html

[^8]: Ryan Lopopolo (OpenAI), « Harness engineering: leveraging Codex in an agent-first world », 11 février 2026 — https://openai.com/index/harness-engineering/

[^9]: Simon Willison, « Vibe engineering », 7 octobre 2025 — https://simonwillison.net/2025/Oct/7/vibe-engineering/

[^10]: Kent Beck, « Augmented Coding: Beyond the Vibes », 25 juin 2025 — https://newsletter.kentbeck.com/p/augmented-coding-beyond-the-vibes

[^11]: S. Agarwal, H. He, B. Vasilescu, « AI IDEs or Autonomous Agents? », janvier 2026 — https://arxiv.org/abs/2601.13597

[^12]: Sabra, Schmitt, Tyler, « Assessing the Quality and Security of AI-Generated Code », août 2025 — https://arxiv.org/abs/2508.14727

[^13]: METR, « Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity », 10 juillet 2025 — https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/

[^14]: METR, « We are Changing our Developer Productivity Experiment Design », 24 février 2026 — https://metr.org/blog/2026-02-24-uplift-update/

[^15]: N. Harvey, D. DeBellis (Google Cloud), « Announcing the 2025 DORA report », 23 septembre 2025 — https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report

[^16]: N. Perry, M. Srivastava, D. Kumar, D. Boneh (Stanford), « Do Users Write More Insecure Code with AI Assistants? », ACM CCS 2023 — https://arxiv.org/abs/2211.03622

[^17]: Veracode (éditeur), « 2025 GenAI Code Security Report », 30 juillet 2025 — https://www.veracode.com/blog/genai-code-security-report/

[^18]: Birgitta Böckeler, « Harness Engineering – first thoughts », martinfowler.com, 17 février 2026 — https://www.martinfowler.com/articles/exploring-gen-ai/harness-engineering-memo.html

[^19]: Anthropic, « Building effective agents », 19 décembre 2024 — https://www.anthropic.com/engineering/building-effective-agents

[^20]: Rich Hickey, « Simple Made Easy », Strange Loop, 20 octobre 2011 — https://www.infoq.com/presentations/Simple-Made-Easy/

[^21]: B. Kernighan, P. J. Plauger, *The Elements of Programming Style*, 2ᵉ éd., chap. 2, cité par Wikiquote — https://en.wikiquote.org/wiki/Brian_Kernighan

[^22]: Destroy All Software (Gary Bernhardt), « Functional Core, Imperative Shell », 2012 — https://www.destroyallsoftware.com/screencasts/catalog/functional-core-imperative-shell

[^23]: Alistair Cockburn, « Hexagonal architecture », 2005 — https://alistair.cockburn.us/hexagonal-architecture/

[^24]: Jimmy Bogard, « Vertical Slice Architecture », 19 avril 2018 — https://www.jimmybogard.com/vertical-slice-architecture/

[^25]: John Ousterhout, « Modular Design », notes du cours CS190, Stanford, 2018 (base de *A Philosophy of Software Design*) — https://web.stanford.edu/~ouster/cgi-bin/cs190-winter18/lecture.php?topic=modularDesign

[^26]: Anthropic, « Best practices for Claude Code » — https://code.claude.com/docs/en/best-practices

[^27]: dependency-cruiser — https://github.com/sverweij/dependency-cruiser

[^28]: import-linter — https://import-linter.readthedocs.io/en/stable/

[^29]: ESLint, règles `complexity`, `max-depth`, `max-params`, `max-lines-per-function`, `max-lines` — https://eslint.org/docs/latest/rules/complexity

[^30]: Ruff, réglages `mccabe` et `pylint` — https://docs.astral.sh/ruff/settings/

[^31]: TypeScript, option `strict` — https://www.typescriptlang.org/tsconfig/#strict

[^32]: mypy, option `--strict` — https://mypy.readthedocs.io/en/stable/command_line.html

[^33]: Pyright, `typeCheckingMode` — https://github.com/microsoft/pyright/blob/main/docs/configuration.md

[^34]: pre-commit — https://pre-commit.com/

[^35]: AGENTS.md — https://agents.md/

[^36]: Birgitta Böckeler, « Context Engineering for Coding Agents », martinfowler.com, 5 février 2026 — https://martinfowler.com/articles/exploring-gen-ai/context-engineering-coding-agents.html

[^37]: Thoughtworks Technology Radar, « Spec-driven development » (Assess, novembre 2025) — https://www.thoughtworks.com/radar/techniques/spec-driven-development

[^38]: Birgitta Böckeler, « Understanding Spec-Driven-Development: Kiro, spec-kit, and Tessl », 15 octobre 2025 — https://www.martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html

[^39]: Stryker Mutator — https://stryker-mutator.io/docs/ ; mutmut — https://github.com/boxed/mutmut

[^40]: fast-check — https://fast-check.dev/ ; Hypothesis — https://hypothesis.readthedocs.io/en/latest/

[^41]: Martin Fowler, « Yagni », 26 mai 2015 — https://martinfowler.com/bliki/Yagni.html
