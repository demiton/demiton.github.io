---
title: "Cloudflare Workers en TypeScript : un code lisible avec un agent IA"
description: "Appliquer le harnais et les guides de style à un projet Cloudflare Workers : un gestionnaire fetch mince et un cœur pur, des types générés, des tests sans Cloudflare, une configuration lisible, les règles de la plateforme et un AGENTS.md type."
date: 2026-12-16
category: Programmation
tags: [cloudflare, workers, typescript, ia, vibe coding, architecture, qualité du code]
cover: /covers/cloudflare-workers-agents.svg
---

Un Worker Cloudflare commence souvent par une seule fonction `fetch` dans un seul fichier. Avec un agent de code, ce fichier devient vite un bloc de huit cents lignes où se mêlent routage, validation, requêtes SQL, appels à KV, journalisation et règles métier, avec des variables globales qui survivent d'une requête à l'autre et des promesses que personne n'attend. Le code tourne, jusqu'au jour où il faut le modifier.

Cet article applique à Cloudflare Workers en TypeScript les idées de deux guides précédents :
- [Vibe coding : poser le harnais avant d'écrire la première ligne](/blog/vibe-coding-harnais/) ;
- [JavaScript et TypeScript : les guides de style à donner à son agent IA](/blog/javascript-typescript-guides-de-style-agents/).

On y retrouve le découpage, les types, les tests et les règles vérifiées par la machine, plus ce que la plateforme impose en propre.

## L'essentiel

- **Découper** : un gestionnaire `fetch` mince qui lit la requête et appelle des fonctions pures, puis des adaptateurs pour D1, KV ou R2. La logique métier se teste alors sans Cloudflare.
- **Ne jamais écrire le type `Env` à la main** : `wrangler types` le génère à partir de la configuration, et il faut le relancer à chaque binding ajouté.[^1][^2]
- **Pas d'état global propre à une requête** : un isolat sert plusieurs requêtes, et une variable posée pendant l'une est encore là pendant la suivante.[^1]
- **Toujours attendre une promesse** (`await`) ou la confier à `ctx.waitUntil()`. Cloudflare recommande une règle de lint `no-floating-promises` pour le vérifier.[^1]
- **Configuration en `wrangler.jsonc`**, format recommandé par Cloudflare pour les nouveaux projets.[^3]
- **Donner à l'agent la documentation à jour** : les modèles connaissent mal les limites actuelles. Cloudflare publie un prompt système, des fichiers `llms.txt`, un serveur MCP de documentation et des « skills » pour agents.[^4][^5][^6]

## Le découpage : une coquille mince autour d'un cœur pur

Le motif « cœur fonctionnel, coquille impérative » s'applique presque mot pour mot à un Worker.
- La **coquille** est le gestionnaire `fetch` (ou `scheduled`, ou `queue`) : il lit la requête, appelle le cœur, écrit en base et renvoie la réponse.
- Le **cœur** valide, calcule et décide, sans jamais toucher au réseau, à D1, à KV ni à `crypto.randomUUID()`.

Entre les deux, de petits **adaptateurs** isolent chaque service Cloudflare.

```text
src/
  index.ts           # coquille : routes, lecture de la requête, réponse
  core/              # fonctions pures, testées sans Cloudflare
    links.ts
    links.test.ts
  io/                # adaptateurs : D1, KV, R2, appels externes
    links-repo.ts
migrations/          # migrations D1 (wrangler d1 migrations)
wrangler.jsonc
worker-configuration.d.ts   # généré par wrangler types, jamais modifié à la main
```

Voici un raccourcisseur de liens complet découpé ainsi. D'abord le cœur : la validation et la construction du lien, sans aucune entrée-sortie. Même l'identifiant aléatoire lui est passé en paramètre.

```ts
// src/core/links.ts
export type Link = { code: string; url: string };

export type CreateResult =
  | { ok: true; link: Link }
  | { ok: false; error: "invalid_body" | "invalid_url" };

/** Validate a request body and build the link. Pure: no I/O, no randomness. */
export function createLink(body: unknown, code: string): CreateResult {
  if (typeof body !== "object" || body === null || !("url" in body) || typeof body.url !== "string") {
    return { ok: false, error: "invalid_body" };
  }
  if (!URL.canParse(body.url)) return { ok: false, error: "invalid_url" };
  const url = new URL(body.url);
  if (url.protocol !== "https:") return { ok: false, error: "invalid_url" };
  return { ok: true, link: { code, url: url.toString() } };
}
```

Ensuite l'adaptateur D1 : deux fonctions, une requête chacune.

```ts
// src/io/links-repo.ts
import type { Link } from "../core/links";

export async function saveLink(db: D1Database, link: Link): Promise<void> {
  await db.prepare("INSERT INTO links (code, url) VALUES (?, ?)").bind(link.code, link.url).run();
}

export function findLink(db: D1Database, code: string): Promise<Link | null> {
  return db.prepare("SELECT code, url FROM links WHERE code = ?").bind(code).first<Link>();
}
```

Enfin la coquille, qui ne fait qu'assembler :

```ts
// src/index.ts
import { createLink } from "./core/links";
import { findLink, saveLink } from "./io/links-repo";

export default {
  async fetch(request, env): Promise<Response> {
    const { pathname } = new URL(request.url);

    if (request.method === "POST" && pathname === "/links") {
      const result = createLink(await request.json(), crypto.randomUUID().slice(0, 8));
      if (!result.ok) return Response.json({ error: result.error }, { status: 400 });
      await saveLink(env.DB, result.link);
      return Response.json(result.link, { status: 201 });
    }

    const link = request.method === "GET" ? await findLink(env.DB, pathname.slice(1)) : null;
    return link ? Response.redirect(link.url, 302) : new Response("Not found", { status: 404 });
  },
} satisfies ExportedHandler<Env>;
```

Trois fichiers, aucun au-dessus de vingt lignes. Ils compilent avec TypeScript en mode strict (`noUncheckedIndexedAccess` compris).

- **Les erreurs sont des valeurs** : un type union `ok | erreur`, pas d'exception utilisée pour la validation. La coquille traduit chaque cas en code HTTP.
- **`env` est passé en argument** jusqu'aux adaptateurs. C'est précisément ce que Cloudflare recommande à la place d'un état global.[^1]

Quand les routes se multiplient, un routeur comme Hono, documenté par Cloudflare,[^7] remplace les `if`. Le principe ne change pas : chaque route reste une ligne qui appelle le cœur. Quand l'application grandit encore, les **service bindings** permettent à un Worker d'en appeler un autre sans passer par une URL publique, avec des méthodes typées (RPC via `WorkerEntrypoint`).[^8] C'est l'équivalent Cloudflare des tranches verticales : un Worker par domaine, des appels typés entre eux.

## Les règles propres à la plateforme

La page « Workers Best Practices » de Cloudflare liste des règles que l'on peut presque toutes vérifier.[^1] Ce sont aussi les erreurs les plus fréquentes d'un agent qui écrit un Worker comme un serveur Node.js classique.

**Pas d'état global propre à une requête.** « Les Workers réutilisent les isolats d'une requête à l'autre. Une variable définie pendant une requête est encore présente pendant la suivante. » Les conséquences sont des fuites de données entre requêtes, un état périmé et des erreurs « Cannot perform I/O on behalf of a different request ». Les données d'une requête passent par les arguments des fonctions ou par `env`.

**Aucune promesse flottante.** Une promesse non attendue provoque des bugs silencieux : résultats perdus, erreurs avalées, travail inachevé. On attend (`await`), ou l'on confie à `ctx.waitUntil()` le travail qui n'affecte pas la réponse, comme un journal ou une statistique. Ne déstructurez pas `ctx` : la méthode perd son `this` (« Illegal invocation »).

**Des bindings, pas l'API REST.** Depuis un Worker, D1, KV, R2 ou un autre Worker s'utilisent par leur binding : une référence directe, sans saut réseau ni authentification. Passer par l'API REST de Cloudflare depuis un Worker « fait perdre du temps et ajoute une complexité inutile ». De même, un Worker en appelle un autre par service binding plutôt que par son URL publique.

**Lire les corps en flux, ou borner leur taille.** Diffuser (streamer) les grosses requêtes et réponses est la règle ; un corps lu entièrement doit avoir une taille maximale vérifiée avant lecture.

**Erreurs explicites.** Pas de `passThroughOnException` : des blocs `try…catch` qui renvoient une réponse d'erreur structurée.

**Sécurité.**
- Jamais de secret dans la configuration ni dans le code.
- Jamais `Math.random()` pour quoi que ce soit de sensible.
- Comparer des secrets avec `timingSafeEqual`.

**Choisir le bon stockage**, ce que les agents font mal parce que les quatre services se ressemblent en surface :
- **KV** est fait pour les lectures fréquentes et les écritures rares. Une modification peut mettre 60 secondes ou plus à être visible ailleurs dans le monde, et une même clé n'accepte qu'une écriture par seconde.[^9][^10]
- **D1** est une base SQLite. Chaque base traite les requêtes une par une : une requête de 1 ms en moyenne permet environ 1 000 requêtes par seconde.[^11]
- **Les Durable Objects** servent à la coordination avec état. Cloudflare recommande un objet par unité logique (une salle de discussion, un document), jamais un objet « global » qui reçoit toutes les requêtes, et le stockage SQLite pour les nouveaux objets.[^12]
- **Les Queues et Workflows** servent au travail en arrière-plan : une file pour une tâche en une étape, un workflow pour un processus en plusieurs étapes durables.[^1]

**Connaître les limites.** 128 Mo de mémoire par isolat. 10 ms de temps CPU par requête en offre gratuite, 30 secondes par défaut en offre payante. 50 sous-requêtes par invocation en gratuit. 64 Mio de script non compressé.[^13] Côté D1, 50 requêtes SQL par invocation en gratuit et 1 000 en payant.[^11] Ces chiffres changent : l'agent doit les lire dans la documentation, pas dans sa mémoire (voir plus bas).

## Les types : générés, jamais écrits à la main

« N'écrivez pas votre interface `Env` à la main. » `wrangler types` lit `wrangler.jsonc` et génère `worker-configuration.d.ts`. Ce fichier contient le type `Env` avec tous vos bindings, et les types du runtime correspondant à votre date de compatibilité et à vos options.[^1][^2] Cloudflare recommande cette commande plutôt que le paquet `@cloudflare/workers-types`, qui reste conseillé seulement pour typer des bibliothèques partagées.[^2] Le fichier est réécrit à chaque exécution : il ne se modifie jamais à la main, et la commande se relance dès qu'un binding change.

Avec un agent, c'est un garde-fou précieux. S'il ajoute un binding KV dans la configuration sans relancer `wrangler types`, `env.CACHE` n'existe pas pour le compilateur, et `tsc` le signale tout de suite. Ajoutez `wrangler types` à la commande de vérification pour que le fichier soit toujours à jour.

Le reste suit le [guide TypeScript](/blog/javascript-typescript-guides-de-style-agents/) :
- `"strict": true` ;
- `noUncheckedIndexedAccess` ;
- pas de `any` : le corps d'une requête est `unknown` jusqu'à sa validation, comme dans `createLink`.

## La configuration : `wrangler.jsonc`, courte et commentée

Cloudflare recommande `wrangler.jsonc` pour les nouveaux projets ; certaines nouveautés de Wrangler ne sont disponibles qu'avec ce format.[^3] Le format accepte les commentaires : servez-vous-en pour dire **pourquoi** chaque binding existe.

```jsonc
{
  "$schema": "./node_modules/wrangler/config-schema.json",
  "name": "liens",
  "main": "src/index.ts",
  // Date du jour à la création : le comportement le plus récent du runtime.
  "compatibility_date": "2026-12-16",
  "compatibility_flags": ["nodejs_compat"],
  "upload_source_maps": true,
  "observability": { "enabled": true },
  "d1_databases": [
    // Les liens courts. Schéma : migrations/.
    { "binding": "DB", "database_name": "liens", "database_id": "…" }
  ]
}
```

Les recommandations de Cloudflare derrière chaque ligne :[^1]
- une date de compatibilité fixée à la date du jour sur un nouveau projet ;
- `nodejs_compat`, qui évite des erreurs d'import obscures à l'exécution ;
- des source maps pour chaque Worker TypeScript ;
- les journaux activés avant la mise en production, en JSON structuré pour pouvoir les filtrer.[^14]

Le schéma référencé par `$schema` donne en plus l'autocomplétion et la validation dans l'éditeur, pour vous comme pour l'agent.

Deux pièges reviennent souvent :
- **Les environnements** (`env.staging`, `env.production`) n'héritent pas des bindings ni des variables : chacun doit les redéclarer. Ne déployez jamais sans `--env`.[^1]
- **Les secrets** passent par `wrangler secret put`. En local, ils vont dans `.dev.vars` ou `.env`, qui ne doivent pas être commités.[^15]

## Les tests : le cœur sans Cloudflare, le reste avec Miniflare

Le découpage paie ici. Les fonctions du cœur sont pures : elles se testent avec Vitest ou le lanceur de tests de Node, en quelques millisecondes, sans émulateur.

```ts
// src/core/links.test.ts
import { describe, expect, it } from "vitest";
import { createLink } from "./links";

describe("createLink", () => {
  it("accepts an https URL", () => {
    expect(createLink({ url: "https://example.org/a" }, "abc")).toEqual({
      ok: true,
      link: { code: "abc", url: "https://example.org/a" },
    });
  });

  it("rejects http, garbage and missing bodies", () => {
    expect(createLink({ url: "http://example.org" }, "abc")).toEqual({ ok: false, error: "invalid_url" });
    expect(createLink({ url: "pas une url" }, "abc")).toEqual({ ok: false, error: "invalid_url" });
    expect(createLink(null, "abc")).toEqual({ ok: false, error: "invalid_body" });
  });
});
```

Pour les adaptateurs et la coquille, l'intégration Vitest de Cloudflare exécute les tests **dans le runtime Workers**, en local, grâce à Miniflare.[^16] KV, D1, R2 et les Durable Objects y sont simulés, avec un stockage isolé par fichier de test, et des utilitaires appliquent les migrations D1. Attention aux noms : le paquet `@cloudflare/vitest-plugin` remplace désormais `@cloudflare/vitest-pool-workers`, et un agent entraîné sur l'ancienne version proposera l'ancienne configuration.[^17]

Le schéma D1 évolue par migrations : `wrangler d1 migrations create`, puis `apply`. Les fichiers vont dans `migrations/`, et les migrations appliquées sont enregistrées dans une table `d1_migrations`.[^18] Interdisez à l'agent de modifier une migration déjà appliquée : il en crée une nouvelle.

## Les règles vérifiées par la machine

On reprend la configuration ESLint du [guide TypeScript](/blog/javascript-typescript-guides-de-style-agents/) : `strictTypeChecked`, pas de `any`, seuils de complexité et de taille. On y ajoute deux règles propres aux Workers.

- `@typescript-eslint/no-floating-promises` : la règle que Cloudflare recommande contre les promesses oubliées. Pour un nouveau projet, Cloudflare publie aussi un préréglage pour l'outil oxlint, `@cloudflare/oxlint-config`, qui l'active.[^1]
- Une interdiction des variables modifiables au niveau du module, la source des fuites entre requêtes. Pas de règle toute faite ; une recherche de `let` en tête de fichier dans le diff fait l'affaire à la relecture.

Les règles d'architecture se vérifient comme ailleurs, par exemple avec dependency-cruiser : `src/core/` n'importe ni `src/io/` ni `src/index.ts`, et le code du cœur ne mentionne jamais `env`, `D1Database` ni `KVNamespace`.

Le tout tient dans une commande, lancée à chaque commit et par l'agent avant de rendre la main :

```json
{
  "scripts": {
    "check": "wrangler types && tsc --noEmit && eslint . && depcruise src && vitest run"
  }
}
```

## Donner à l'agent la documentation à jour

C'est le point le plus propre à Cloudflare : la plateforme évolue vite, et ce qu'un modèle a appris peut être dépassé, qu'il s'agisse des limites, des noms de paquets ou des formats de configuration. Cloudflare l'assume. L'`AGENTS.md` que son outil de création de projet (`create-cloudflare`) ajoute aux nouveaux Workers commence par : « STOP. Votre connaissance des API et des limites de Cloudflare Workers est peut-être dépassée. Consultez toujours la documentation à jour avant toute tâche Workers, KV, R2, D1, Durable Objects… ».[^19]

Les sources que Cloudflare met à disposition des agents :
- un **prompt système** pour les Workers, publié dans la documentation. Il demande du TypeScript par défaut, le format ES modules exclusivement, `wrangler.jsonc` plutôt que `wrangler.toml`, et de ne jamais écrire de secret dans le code.[^4] Attention, sa date de compatibilité d'exemple est ancienne : mettez la date du jour ;
- des fichiers **`llms.txt`** par produit, la manière recommandée pour un modèle d'explorer la documentation d'un produit ;[^5]
- un **serveur MCP de documentation** (`https://docs.mcp.cloudflare.com/mcp`) que l'agent peut interroger directement ;[^4]
- des **skills** pour agents (`cloudflare/skills`), dont `workers-best-practices`, `wrangler` et `durable-objects`, installables comme extension de Claude Code.[^6]

## Un AGENTS.md type pour un projet Workers

À ajouter aux sections générales du [guide sur le harnais](/blog/vibe-coding-harnais/) et du [guide TypeScript](/blog/javascript-typescript-guides-de-style-agents/) :

```markdown
## Cloudflare Workers
- Documentation : consulter la doc à jour (MCP docs Cloudflare ou llms.txt du produit) avant toute
  API ou limite. Ne pas se fier à sa mémoire pour les chiffres.
- Vérifier : `npm run check` (wrangler types, tsc, eslint, depcruise, vitest) avant de rendre la main.
- Découpage : `src/index.ts` = routes et réponses uniquement ; `src/core/` = fonctions pures, sans
  `env`, ni binding, ni `crypto.randomUUID()` ; `src/io/` = un fichier par service (D1, KV, R2).
- `Env` est généré par `wrangler types` : ne jamais l'écrire ni modifier worker-configuration.d.ts.
- Aucune variable de module modifiable : les données d'une requête passent par les arguments.
- Toute promesse est attendue ou confiée à `ctx.waitUntil()` (travail qui n'affecte pas la réponse).
- Bindings plutôt qu'API REST ; service binding plutôt qu'URL publique entre nos Workers.
- D1 : schéma par `wrangler d1 migrations create` ; ne jamais modifier une migration appliquée.
- Secrets : `wrangler secret put` ; jamais dans wrangler.jsonc ni dans le code ; `.dev.vars` non commité.
- Déploiement : jamais sans `--env` ; c'est l'humain qui déploie en production.
```

## Relire un Worker généré

En plus des questions générales (le code existe-t-il déjà, cette abstraction a-t-elle plus d'un utilisateur, puis-je expliquer cette fonction en une phrase), quelques points propres aux Workers :

- Y a-t-il un `let` ou un objet modifié au niveau du module ?
- Une promesse sans `await` ni `waitUntil` ?
- Un appel `fetch` vers `api.cloudflare.com` ou vers l'URL publique d'un autre de nos Workers, là où un binding suffirait ?
- Le cœur importe-t-il quelque chose de `io/`, ou reçoit-il `env` ?
- Le bon stockage ? Un compteur en KV, un Durable Object global ou une file d'attente simulée en D1 sont des signaux d'alerte.
- Une migration D1 modifiée, ou `worker-configuration.d.ts` édité à la main ?

## Ce que l'on ne sait pas

- **Cloudflare ne publie pas de guide de structure de projet.** Le découpage proposé ici (coquille, cœur, adaptateurs) est une application des motifs généraux, pas une recommandation officielle.
- **Les limites et les noms d'outils changent souvent.** Pendant la rédaction de cet article, le paquet de tests venait d'être renommé, et la limite de taille compressée des scripts avait disparu au profit d'une limite non compressée. Les chiffres cités sont ceux de la documentation au 16 décembre 2026.
- **Le prompt système de Cloudflare contient des valeurs datées**, comme sa date de compatibilité d'exemple : à adapter, pas à copier tel quel.
- **Les seuils de complexité et de taille proposés** sont des choix de départ, pas des valeurs démontrées.

[^1]: Cloudflare, « Workers Best Practices » — https://developers.cloudflare.com/workers/best-practices/workers-best-practices/

[^2]: Cloudflare, « TypeScript », documentation Workers — https://developers.cloudflare.com/workers/languages/typescript/

[^3]: Cloudflare, « Configuration », Wrangler — https://developers.cloudflare.com/workers/wrangler/configuration/

[^4]: Cloudflare, « Prompting », documentation Workers — https://developers.cloudflare.com/workers/get-started/prompting/

[^5]: Cloudflare, « llms.txt » — https://developers.cloudflare.com/llms.txt

[^6]: Cloudflare, « cloudflare/skills » — https://github.com/cloudflare/skills

[^7]: Cloudflare, « Hono », guides de frameworks — https://developers.cloudflare.com/workers/framework-guides/web-apps/more-web-frameworks/hono/

[^8]: Cloudflare, « RPC (WorkerEntrypoint) », service bindings — https://developers.cloudflare.com/workers/runtime-apis/bindings/service-bindings/rpc/

[^9]: Cloudflare, « How KV works » — https://developers.cloudflare.com/kv/concepts/how-kv-works/

[^10]: Cloudflare, « Limits », Workers KV — https://developers.cloudflare.com/kv/platform/limits/

[^11]: Cloudflare, « Limits », D1 — https://developers.cloudflare.com/d1/platform/limits/

[^12]: Cloudflare, « Rules of Durable Objects » — https://developers.cloudflare.com/durable-objects/best-practices/rules-of-durable-objects/

[^13]: Cloudflare, « Limits », Workers — https://developers.cloudflare.com/workers/platform/limits/

[^14]: Cloudflare, « Workers Logs » — https://developers.cloudflare.com/workers/observability/logs/workers-logs/

[^15]: Cloudflare, « Secrets », documentation Workers — https://developers.cloudflare.com/workers/configuration/secrets/

[^16]: Cloudflare, « Vitest integration » — https://developers.cloudflare.com/workers/testing/vitest-integration/

[^17]: Cloudflare, « Migrate to Vitest plugin » — https://developers.cloudflare.com/workers/testing/vitest-integration/migration-guides/migrate-to-vitest-plugin/

[^18]: Cloudflare, « Migrations », D1 — https://developers.cloudflare.com/d1/reference/migrations/

[^19]: Cloudflare, `create-cloudflare`, « agents-md.ts », dépôt workers-sdk — https://github.com/cloudflare/workers-sdk/blob/main/packages/create-cloudflare/src/agents-md.ts
