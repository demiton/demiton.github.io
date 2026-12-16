---
title: "JavaScript et TypeScript : les guides de style à donner à son agent IA"
description: "Le guide TypeScript de Google, Airbnb, StandardJS, le manuel TypeScript, typescript-eslint et Prettier : ce que disent les références du JavaScript lisible, les outils qui les font respecter, et comment les transmettre à un agent de code."
date: 2026-12-16
category: Programmation
tags: [javascript, typescript, ia, vibe coding, eslint, prettier, qualité du code]
cover: /covers/guides-javascript.svg
---

JavaScript a une particularité qui pèse lourd quand on code avec un agent : le langage accepte presque tout. Un agent peut y empiler des `any`, des promesses imbriquées, des fonctions de deux cents lignes et trois façons différentes d'écrire la même boucle, et le programme tournera quand même. Les guides de style servent précisément à fermer ces portes. Cet article complète le guide [Vibe coding : poser le harnais avant d'écrire la première ligne](/blog/vibe-coding-harnais/) pour JavaScript et TypeScript : quelles références suivre, ce qui compte vraiment pour la lisibilité, et comment en faire des vérifications que l'agent ne peut pas ignorer.

Pour un projet Cloudflare Workers, voir aussi [Cloudflare Workers en TypeScript : un code lisible avec un agent IA](/blog/cloudflare-workers-typescript-agents/).

## L'essentiel

- Pour un projet neuf, écrivez en **TypeScript** : Google a lui-même arrêté de mettre à jour son guide JavaScript et recommande de migrer vers TypeScript.[^1]
- Le **guide TypeScript de Google** est la référence la plus complète : `const` par défaut, jamais `var`, `===` partout, pas d'export par défaut, des noms sans abréviations.[^2]
- Le **manuel TypeScript** est clair sur `any` : pour le compilateur, il revient à dire « désactive la vérification de types pour ceci ». Il faut lui préférer `unknown`.[^3]
- La forme ne se discute plus : **Prettier** formate, avec très peu d'options et volontairement figées.[^4] Le fond se vérifie avec **ESLint** et les configurations de **typescript-eslint**.[^5]
- **Airbnb** (environ 148 000 étoiles sur GitHub) et **StandardJS** sont deux autres guides très suivis, chacun livré avec sa configuration ESLint.[^6][^7]

## Les références, et ce qu'elles apportent

### Le guide TypeScript de Google

C'est le guide le plus détaillé et le plus à jour. Ses règles les plus utiles pour du code généré :[^2]

- `const` par défaut, `let` si la variable change, **jamais `var`** ;
- `===` et `!==` partout, à la seule exception de `== null` ;
- **pas d'export par défaut** : les exports nommés gardent le même nom partout, ce qui facilite la recherche et le renommage ;
- pas de `namespace` : des modules ES ;
- `UpperCamelCase` pour les classes et les types, `lowerCamelCase` pour les variables et fonctions, `CONSTANT_CASE` pour les constantes ;
- **pas d'abréviations par suppression de lettres** : `customerId`, pas `cstmrId` ;
- ne lancer que des objets `Error`.

Son prédécesseur, le guide JavaScript de Google, n'est plus mis à jour : Google recommande de passer à TypeScript et de suivre ce guide-ci.[^1]

### Le manuel TypeScript : les types qui protègent

La page « Do's and Don'ts » du manuel officiel tient en peu de règles, toutes vérifiables :[^3]

- ne pas utiliser `Number`, `String`, `Boolean`, `Object` (les objets « emballés »), mais `number`, `string`, `boolean`, `object` ;
- **ne pas utiliser `any`** sauf en dernier recours pendant une migration : le compilateur le traite comme « désactive la vérification de types pour ceci ». Utiliser `unknown` quand on ne connaît pas le type ;
- `void` pour une fonction de rappel dont on ignore la valeur de retour ;
- préférer des paramètres optionnels ou des unions à des surcharges multiples.

`any` est la sortie de secours favorite d'un agent bloqué par le compilateur. L'interdire par une règle de lint est l'une des mesures les plus efficaces qui soient.

### Airbnb et StandardJS : deux styles clés en main

Le guide JavaScript d'Airbnb, « une approche globalement raisonnable de JavaScript », est l'un des dépôts les plus suivis de GitHub (environ 148 000 étoiles) ; il est appliqué par les configurations `eslint-config-airbnb` et `eslint-config-airbnb-base`.[^6] StandardJS fait le choix inverse de la discussion : « aucune configuration », un style imposé (2 espaces, guillemets simples, pas de point-virgule, `===`, pas de variable inutilisée), vérifié par ESLint en interne.[^7]

Les deux se valent pour la lisibilité. Ce qui compte est d'en **choisir un** et de le faire vérifier ; un agent qui mélange les styles d'un fichier à l'autre est un signe que rien ne les vérifie.

### Le guide de code de MDN : écrire pour être lu

Le guide de style des exemples de MDN (Mozilla) part d'un constat qui s'applique mot pour mot au code généré : les lecteurs copieront les exemples dans leur code et les mettront peut-être en production. D'où sa règle : écrire le code **le plus compréhensible possible, même si ce n'est pas le plus efficace**.[^8] MDN formate ses exemples avec Prettier et les teste tous avant publication.

### Node.js Best Practices

Pour le code serveur, la liste « Node.js Best Practices » de Yoni Goldberg (plus de 100 000 étoiles) consacre une section entière au style : ESLint et Prettier, conventions de nommage, `const` plutôt que `let`, `===`.[^9] Ses autres sections (structure du projet, gestion des erreurs, tests) sont autant de règles à reprendre dans les instructions de l'agent.

## Ce qui change vraiment la lisibilité du code généré

Le formatage se règle en une commande. Ce qui rend le JavaScript d'un agent indigeste, ce sont l'imbrication, les types trop lâches et les couches inutiles. Un exemple typique :

```ts
// Ce qu'un agent produit souvent
export default async function processOrders(orders: any[]): Promise<any> {
  const results: any[] = [];
  for (let i = 0; i < orders.length; i++) {
    if (orders[i]) {
      if (orders[i].status === "paid") {
        if (orders[i].items && orders[i].items.length > 0) {
          let total = 0;
          for (let j = 0; j < orders[i].items.length; j++) {
            total += orders[i].items[j].price * orders[i].items[j].quantity;
          }
          results.push({ id: orders[i].id, total: total });
        }
      }
    }
  }
  return results;
}
```

```ts
// La même chose, typée et à plat
type Item = { price: number; quantity: number };
type Order = { id: string; status: "paid" | "pending"; items: Item[] };

const orderTotal = (order: Order): number =>
  order.items.reduce((sum, item) => sum + item.price * item.quantity, 0);

export function paidTotals(orders: Order[]): { id: string; total: number }[] {
  return orders
    .filter((order) => order.status === "paid" && order.items.length > 0)
    .map((order) => ({ id: order.id, total: orderTotal(order) }));
}
```

Quatre principes suffisent pour passer de l'un à l'autre, et tous se vérifient :

1. **Des types précis** plutôt que `any` : les cas impossibles (`orders[i]` vide, `items` absent) disparaissent, et avec eux les `if` défensifs.
2. **Filtrer et transformer** (`filter`, `map`, `reduce`) plutôt qu'indexer à la main : l'intention se lit en une ligne.
3. **Des petites fonctions nommées** (`orderTotal`) plutôt qu'un calcul enfoui au troisième niveau.
4. **Des exports nommés** : `paidTotals` se retrouve par une recherche, un `export default` non.

## Les outils qui font respecter les règles

**Prettier** s'occupe de la forme. Le projet a fait de son faible nombre d'options un principe — les débats de style devenaient des débats sur les options de Prettier — et n'accepte plus de nouvelles options.[^4][^10] Il met fin aux discussions de style en revue, et un agent n'a plus à « bien formater » : un outil le fait.

**ESLint et typescript-eslint** s'occupent du fond. typescript-eslint propose des configurations partagées :[^5]

- `recommended` : des règles de justesse, à activer sans réglage ;
- `strict` : tout `recommended` plus des règles plus strictes, conseillées pour les équipes à l'aise avec TypeScript ;
- `stylistic` : des bonnes pratiques de style qui n'affectent pas la logique ;
- et des variantes `-type-checked` qui utilisent l'information de types (plus lentes, plus puissantes).

```js
// eslint.config.js
import js from "@eslint/js";
import tseslint from "typescript-eslint";

export default tseslint.config(
  js.configs.recommended,
  tseslint.configs.strictTypeChecked,
  tseslint.configs.stylisticTypeChecked,
  {
    languageOptions: { parserOptions: { projectService: true } },
    rules: {
      "@typescript-eslint/no-explicit-any": "error",
      "no-restricted-syntax": ["error", "ExportDefaultDeclaration"],
      eqeqeq: ["error", "always", { null: "ignore" }],
      complexity: ["error", 10],
      "max-depth": ["error", 3],
      "max-params": ["error", 3],
      "max-lines-per-function": ["error", { max: 40, skipBlankLines: true, skipComments: true }],
    },
  },
);
```

Les configurations `strict` de typescript-eslint peuvent changer entre deux versions majeures :[^5] figez la version dans `package.json`. Les règles de taille et de complexité ne font partie d'aucune configuration recommandée d'ESLint, il faut les activer soi-même (voir le [guide sur le harnais](/blog/vibe-coding-harnais/)).

**Le compilateur**, enfin : `"strict": true` dans `tsconfig.json`, et `noUncheckedIndexedAccess` pour que l'accès à un tableau ou à un dictionnaire tienne compte du cas `undefined`.[^11]

Le tout se lance par une seule commande, appelée à chaque commit et par l'agent avant de rendre la main :

```json
{
  "scripts": {
    "check": "prettier --check . && tsc --noEmit && eslint . && vitest run"
  }
}
```

## Transmettre les guides à l'agent

Inutile de recopier le guide de Google dans un `AGENTS.md` : le modèle le connaît, et le guide de Claude Code rappelle que l'agent sait déjà l'essentiel de ce qu'on serait tenté d'écrire.[^12] Ce qu'il faut lui donner, ce sont les **choix propres au projet** et **la commande qui vérifie**, en restant court et vérifiable.[^13] La section TypeScript d'un `AGENTS.md` peut tenir en quinze lignes :

```markdown
## TypeScript
- Style : guide TypeScript de Google, formatage par Prettier. Ne pas formater à la main.
- Vérifier : `npm run check` (Prettier, tsc, ESLint, tests) avant de rendre la main.
- Jamais `any` : `unknown` puis un rétrécissement de type. Jamais `as` pour faire taire le compilateur.
- Exports nommés uniquement. `const` par défaut, jamais `var`, `===` partout.
- Des types de données explicites (`type Order = …`) plutôt que des objets anonymes répétés.
- `filter`/`map`/`reduce` plutôt que des boucles indexées ; sortir tôt plutôt qu'imbriquer.
- Pas de nouvelle dépendance npm sans le demander.
- Imiter le code voisin : même style que le fichier modifié.
- Ne jamais ajouter `eslint-disable`, `@ts-ignore` ou `@ts-expect-error` sans le dire dans la réponse.
```

La dernière ligne compte : un agent bloqué par le compilateur a vite fait d'ajouter `@ts-ignore` ou un `as any`. Une recherche de ces marqueurs dans le diff, à chaque relecture, est le contrôle le plus rentable qui soit.

Le formatage doit être automatique : le guide de Claude Code donne justement l'exemple d'un hook qui lance `prettier --write` après chaque modification de fichier, plutôt qu'une consigne que l'agent suivra ou non.[^12]

## Relire du JavaScript généré

Les règles de revue de Google valent pour du code humain comme pour du code d'agent :[^14]

- **la conception d'abord** : la modification a-t-elle sa place ici ?
- « trop complexe » signifie : ne peut pas être compris rapidement par un lecteur ; méfiance envers la sur-ingénierie ;
- un bon nom est assez long pour dire ce que fait l'élément ;
- les commentaires expliquent **pourquoi**, pas **quoi**.

Questions propres à JavaScript : y a-t-il un `any`, un `as`, un `!` (affirmation de non-nullité) ? Une promesse non attendue (`no-floating-promises` la repère avec les règles typées) ? Une dépendance ajoutée pour trois lignes de code ? Et une taille : une centaine de lignes de diff est raisonnable, mille c'est généralement trop.[^15]

## Ce que les guides ne disent pas

- **Les guides divergent sur la forme** : point-virgule obligatoire chez Google, interdit chez StandardJS. Peu importe, pourvu que Prettier ou ESLint tranche une fois pour toutes.
- **Aucun guide ne mesure la verbosité.** Les règles de complexité et de taille sont des approximations ; elles empêchent le pire, pas le moyen.
- **Les seuils proposés ici sont des choix de départ**, pas des valeurs démontrées.
- **Les règles typées de typescript-eslint ralentissent le lint** sur les gros projets ; on peut les réserver à l'intégration continue.

[^1]: Google, « Google JavaScript Style Guide » — https://google.github.io/styleguide/jsguide.html

[^2]: Google, « Google TypeScript Style Guide » — https://google.github.io/styleguide/tsguide.html

[^3]: TypeScript, « Do's and Don'ts », manuel TypeScript — https://www.typescriptlang.org/docs/handbook/declaration-files/do-s-and-don-ts.html

[^4]: Prettier, « Option Philosophy » — https://prettier.io/docs/option-philosophy

[^5]: typescript-eslint, « Shared Configs » — https://typescript-eslint.io/users/configs/

[^6]: Airbnb, « Airbnb JavaScript Style Guide » — https://github.com/airbnb/javascript

[^7]: StandardJS, « JavaScript Standard Style » — https://standardjs.com/rules

[^8]: Mozilla, « Guidelines for writing code examples », MDN — https://developer.mozilla.org/en-US/docs/MDN/Writing_guidelines/Code_style_guide

[^9]: Y. Goldberg et al., « Node.js Best Practices » — https://github.com/goldbergyoni/nodebestpractices

[^10]: Prettier — https://prettier.io/

[^11]: TypeScript, « TSConfig Reference : strict » — https://www.typescriptlang.org/tsconfig/#strict

[^12]: Anthropic, « Best practices for Claude Code » — https://code.claude.com/docs/en/best-practices

[^13]: Anthropic, « Manage Claude's memory » — https://code.claude.com/docs/en/memory

[^14]: Google, « What to look for in a code review », Engineering Practices — https://google.github.io/eng-practices/review/reviewer/looking-for.html

[^15]: Google, « Small CLs », Engineering Practices — https://google.github.io/eng-practices/review/developer/small-cls.html
