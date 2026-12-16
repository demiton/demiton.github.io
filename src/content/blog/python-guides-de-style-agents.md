---
title: "Python : les guides de style à donner à son agent IA"
description: "PEP 8, PEP 257, le Zen de Python, le guide de Google, le cours de l'Université Paris Cité : ce que disent les références du Python lisible, les outils qui les font respecter, et comment les transmettre à un agent de code."
date: 2026-12-16
category: Programmation
tags: [python, ia, vibe coding, pep 8, ruff, qualité du code]
cover: /covers/guides-python.svg
---

Un agent de code connaît PEP 8 : il l'a lue des milliers de fois. Pourtant, laissé à lui-même, il produit souvent un Python verbeux, imbriqué, truffé de classes et de commentaires qui paraphrasent le code. Le problème n'est pas l'ignorance des règles, mais l'absence de **contrainte** : rien ne l'oblige à choisir la version simple. Cet article complète le guide [Vibe coding : poser le harnais avant d'écrire la première ligne](/blog/vibe-coding-harnais/) en se concentrant sur Python : quelles références suivre, lesquelles comptent vraiment pour la lisibilité, et comment les transformer en vérifications que l'agent ne peut pas ignorer.

## L'essentiel

- La référence est **PEP 8** (2001) : 4 espaces, 79 caractères par ligne, `snake_case` pour les fonctions et variables, `CapWords` pour les classes. Son principe : le code est lu bien plus souvent qu'il n'est écrit.[^1]
- **PEP 257** fixe les docstrings, **PEP 484** les annotations de type, et **PEP 20**, le Zen de Python, donne l'esprit : « Simple vaut mieux que complexe », « Plat vaut mieux qu'imbriqué ».[^2][^3][^4]
- En français, le chapitre « Bonnes pratiques » du cours de l'**Université Paris Cité** (Patrick Fuchs et Pierre Poulain) est une excellente porte d'entrée, outils compris.[^5]
- Le **guide de Google** ajoute des règles de conception : pas d'objet mutable en valeur par défaut, fonctions de plus de 40 lignes à découper, annotations de type « vivement encouragées ».[^6]
- **Ruff** fait aujourd'hui le travail de Flake8, isort, pydocstyle, pyupgrade et Black en un seul outil, avec plus de 900 règles.[^7] C'est lui qu'il faut brancher sur l'agent.

## Les références, et ce qu'elles apportent

### PEP 8 : la forme

PEP 8, rédigée par Guido van Rossum, Barry Warsaw et Alyssa Coghlan, est le guide de style de la bibliothèque standard, devenu celui de tout l'écosystème.[^1] Ses règles les plus connues :

- 4 espaces par niveau d'indentation ;
- 79 caractères par ligne de code, 72 pour les docstrings et commentaires ;
- `snake_case` pour les fonctions, variables et modules, `CapWords` pour les classes, `MAJUSCULES` pour les constantes ;
- un import par ligne, en tête de fichier ;
- deux lignes vides avant une fonction ou une classe de premier niveau.

Sa section la plus importante est pourtant la deuxième, « Une cohérence idiote est le croquemitaine des petits esprits » : la cohérence au sein d'un projet compte plus que la règle elle-même, et la cohérence au sein d'un module ou d'une fonction compte le plus.[^1] Pour un agent, c'est une consigne précieuse : **imiter le code voisin** plutôt qu'importer son propre style.

### PEP 257 et PEP 484 : la documentation et les types

PEP 257 définit la docstring — la chaîne placée en première instruction d'un module, d'une fonction, d'une classe ou d'une méthode — et ses usages : triples guillemets doubles, une phrase de résumé à l'impératif (« Return the pathname… »), puis une ligne vide avant les détails.[^2]

PEP 484 introduit les annotations de type. Ses auteurs précisent qu'ils n'ont « aucune intention de les rendre obligatoires, même par convention ».[^3] Avec un agent, il faut pourtant les exiger : un vérificateur de types (mypy, Pyright) repère instantanément une signature changée d'un côté et pas de l'autre — l'erreur typique d'un agent qui modifie dix fichiers d'un coup.

### PEP 20 : l'esprit

Le Zen de Python, de Tim Peters, s'affiche avec `import this`.[^4] Plusieurs aphorismes sont des critères de revue directement applicables au code généré :

- *Simple is better than complex.* — Simple vaut mieux que complexe.
- *Flat is better than nested.* — Plat vaut mieux qu'imbriqué.
- *Readability counts.* — La lisibilité compte.
- *Errors should never pass silently.* — Les erreurs ne doivent jamais passer sous silence.
- *If the implementation is hard to explain, it's a bad idea.* — Si l'implémentation est difficile à expliquer, c'est une mauvaise idée.

Le dernier est le meilleur test de relecture : demandez à l'agent d'expliquer sa fonction en une phrase. S'il n'y arrive pas, faites-la réécrire.

### Le cours de l'Université Paris Cité : la pratique, en français

Le chapitre 16 du cours de Python de l'Université Paris Cité, par Patrick Fuchs et Pierre Poulain, sous licence CC BY-SA, reprend PEP 8 et PEP 257 avec des exemples commentés, puis passe aux outils.[^5] Il fait tourner sur un même script **pycodestyle** (5 erreurs de forme), **pydocstyle** (3 erreurs de docstring) et **pylint**, qui va plus loin : il signale un nom de fonction hors convention et un import inutilisé, et note le script 6,67/10. Il présente aussi **Black**, formateur automatique, en rappelant qu'il ne vérifie ni les docstrings ni la qualité du code.

Le cours propose surtout un **ordre de fichier** que l'on peut imposer tel quel à un agent : docstring du module, métadonnées, imports, constantes, fonctions, puis le bloc `if __name__ == "__main__":`. Et des conseils de conception simples : découper en fonctions, choisir des noms explicites, tester sur de petits jeux de données, faire relire son code.

### Le guide de Google : la conception

Le guide de style Python de Google va au-delà de la forme :[^6]

- 80 caractères par ligne, 4 espaces, jamais de tabulation ;
- **pas d'objet mutable comme valeur par défaut** d'un argument (`def f(items=[])` est un piège classique) ;
- au-delà d'environ **40 lignes**, envisager de découper la fonction ;
- annotations de type « vivement encouragées », au minimum sur les API publiques ;
- docstrings avec sections `Args:`, `Returns:`, `Raises:` ;
- et en conclusion : « SOYEZ COHÉRENTS ».

Le *Hitchhiker's Guide to Python* (Kenneth Reitz, Real Python) complète avec les idiomes « pythoniques » et une règle générale : la manière la plus explicite et la plus directe est préférée.[^8]

## Ce qui change vraiment la lisibilité du code généré

La forme (espaces, guillemets, longueur de ligne) se règle en une commande de formatage. Ce qui rend le code d'un agent indigeste est ailleurs : l'imbrication, les abstractions inutiles et la duplication. Un exemple typique :

```python
# Ce qu'un agent produit souvent
class DiscountCalculator:
    def __init__(self, customer_type: str) -> None:
        self.customer_type = customer_type

    def calculate_discount(self, amount: float) -> float:
        if amount > 0:
            if self.customer_type == "gold":
                discount = amount * 0.2
            else:
                if self.customer_type == "silver":
                    discount = amount * 0.1
                else:
                    discount = 0.0
            return discount
        else:
            return 0.0
```

```python
# La même chose, à plat
DISCOUNT_RATES = {"gold": 0.2, "silver": 0.1}


def discount(amount: float, customer_type: str) -> float:
    """Return the discount for an amount, zero for unknown customer types."""
    if amount <= 0:
        return 0.0
    return amount * DISCOUNT_RATES.get(customer_type, 0.0)
```

Trois principes suffisent à passer de l'un à l'autre, et tous se vérifient :

1. **Une fonction plutôt qu'une classe** tant qu'il n'y a pas d'état à garder. Une classe qui n'a qu'un `__init__` et une méthode est une fonction déguisée.
2. **Sortir tôt** (*early return*) plutôt qu'imbriquer : c'est « plat vaut mieux qu'imbriqué » appliqué.
3. **Des données plutôt que des branches** : un dictionnaire de taux se lit, se teste et s'étend mieux qu'une cascade de `if`.

## Les outils qui font respecter les règles

Une règle écrite dans un fichier d'instructions reste une suggestion ; une règle vérifiée par un outil est une contrainte. En Python, une configuration moderne tient dans `pyproject.toml`.

**Ruff**, linter et formateur, remplace Flake8 et ses extensions, isort, pydocstyle, pyupgrade et Black ; il est 10 à 100 fois plus rapide et formate plus de 99,9 % des lignes exactement comme Black.[^7][^9] Ses familles de règles reprennent les outils historiques : `E`/`W` (pycodestyle, donc PEP 8), `D` (pydocstyle, PEP 257), `N` (nommage PEP 8), `F` (Pyflakes : imports et variables inutilisés), `B` (pièges courants), `SIM` (simplifications), `UP` (syntaxe moderne), `C90` (complexité) et `PL` (Pylint).[^10]

```toml
[tool.ruff]
line-length = 88          # valeur de Black ; 79 pour coller strictement à PEP 8

[tool.ruff.lint]
select = ["E", "W", "F", "I", "N", "D", "B", "SIM", "UP", "RET", "C90", "PL"]
ignore = ["D203", "D213"] # garder une seule convention de docstring

[tool.ruff.lint.pydocstyle]
convention = "google"     # ou "numpy", comme dans le cours de Paris Cité

[tool.ruff.lint.mccabe]
max-complexity = 10

[tool.ruff.lint.pylint]
max-args = 4
max-branches = 10
max-statements = 40       # proche des « 40 lignes » du guide de Google
```

Plusieurs de ces règles visent précisément les défauts de la première version de `DiscountCalculator` : `RET505` signale un `else` inutile après un `return`, `PLR5501` un `else:` suivi d'un `if` qui devrait être un `elif`.[^10] Les règles `PL` et `C90` empêchent ensuite les fonctions de grossir sans limite.

**Les types** : `mypy --strict` ou Pyright en mode `strict`, sur tout le code ou au moins sur les modules métier.[^11]

**Pylint** reste utile pour ses analyses plus profondes (code dupliqué, conception), mais il est plus lent ; on peut le réserver à l'intégration continue.[^12]

Le tout se lance par une seule commande, appelée à chaque commit et par l'agent avant de rendre la main :

```sh
ruff format --check . && ruff check . && mypy --strict src && pytest -q
```

## Transmettre les guides à l'agent

Inutile de recopier PEP 8 dans un `AGENTS.md` : le modèle la connaît, et le guide de Claude Code rappelle que l'agent sait déjà l'essentiel de ce qu'on serait tenté d'écrire.[^13] Ce qu'il faut lui donner, ce sont **les choix propres au projet** et **la commande qui vérifie**, en restant court et vérifiable (« 4 espaces » plutôt que « formater proprement »).[^14] La section Python d'un `AGENTS.md` peut tenir en quinze lignes :

```markdown
## Python
- Style : PEP 8 et PEP 257 (docstrings Google), appliqués par Ruff. Ne pas formater à la main.
- Vérifier : `ruff format . && ruff check --fix . && mypy --strict src && pytest -q` avant de rendre la main.
- Toute fonction publique est annotée et a une docstring d'une phrase à l'impératif.
- Une fonction plutôt qu'une classe s'il n'y a pas d'état. Pas de classe à une seule méthode.
- Sortir tôt plutôt qu'imbriquer ; au-delà de 3 niveaux d'indentation, découper.
- Pas d'argument par défaut mutable (`None` puis création dans la fonction).
- Ordre d'un fichier : docstring, imports, constantes, fonctions, `if __name__ == "__main__":`.
- Imiter le code voisin : la cohérence du module prime (PEP 8).
- Ne jamais désactiver une règle Ruff (`# noqa`) sans le dire dans la réponse.
```

La dernière ligne compte : un agent bloqué par le linter a vite fait d'ajouter `# noqa` ou `# type: ignore`. Une recherche de ces marqueurs dans le diff, à chaque relecture, est le contrôle le plus rentable qui soit.

Enfin, le formatage doit être automatique et non négociable : avec Claude Code, un hook qui lance `ruff format` après chaque modification de fichier évite que l'agent s'en souvienne ou non.[^13]

## Relire du Python généré

Les règles de revue de Google valent pour du code humain comme pour du code d'agent :[^15]

- **la conception d'abord** : la modification a-t-elle sa place ici, s'intègre-t-elle au reste ?
- « trop complexe » signifie : ne peut pas être compris rapidement par un lecteur ; méfiance envers la sur-ingénierie et les fonctionnalités « pour plus tard » ;
- un bon nom est assez long pour dire ce que fait l'élément, pas plus ;
- les commentaires expliquent **pourquoi**, pas **quoi** — or un agent commente presque toujours le quoi.

Et une limite de taille : une centaine de lignes de diff est une bonne taille, mille c'est généralement trop.[^16] Au-delà, demandez à l'agent de découper.

## Ce que les guides ne disent pas

- **Les guides ne sont pas d'accord sur tout** : 79 caractères pour PEP 8 et le cours de Paris Cité, 80 pour Google, 88 pour Black et Ruff. Peu importe le chiffre, pourvu qu'il soit fixé une fois et vérifié par l'outil.
- **Aucun guide ne mesure la verbosité.** Les règles de complexité et de taille (Ruff `C90`, `PL`) sont des approximations ; elles empêchent le pire, pas le moyen. La relecture reste nécessaire.
- **Les seuils proposés ici sont des choix de départ**, pas des valeurs démontrées.
- **Les règles par défaut de Ruff** évoluent d'une version à l'autre : mieux vaut lister explicitement les familles activées, comme ci-dessus.

[^1]: G. van Rossum, B. Warsaw, A. Coghlan, « PEP 8 – Style Guide for Python Code », 2001 — https://peps.python.org/pep-0008/

[^2]: D. Goodger, G. van Rossum, « PEP 257 – Docstring Conventions », 2001 — https://peps.python.org/pep-0257/

[^3]: G. van Rossum, J. Lehtosalo, Ł. Langa, « PEP 484 – Type Hints », 2014 — https://peps.python.org/pep-0484/

[^4]: T. Peters, « PEP 20 – The Zen of Python », 2004 — https://peps.python.org/pep-0020/

[^5]: P. Fuchs, P. Poulain, « Bonnes pratiques en programmation Python », cours de Python, Université Paris Cité, chap. 16, CC BY-SA — https://python.sdv.u-pariscite.fr/16_bonnes_pratiques/

[^6]: Google, « Google Python Style Guide » — https://google.github.io/styleguide/pyguide.html

[^7]: Astral, « Ruff » — https://docs.astral.sh/ruff/

[^8]: K. Reitz, Real Python, « Code Style », The Hitchhiker's Guide to Python — https://docs.python-guide.org/writing/style/

[^9]: Astral, « The Ruff Formatter » — https://docs.astral.sh/ruff/formatter/

[^10]: Astral, « Rules », Ruff — https://docs.astral.sh/ruff/rules/

[^11]: mypy, « The mypy command line » — https://mypy.readthedocs.io/en/stable/command_line.html ; Pyright, « Configuration » — https://github.com/microsoft/pyright/blob/main/docs/configuration.md

[^12]: Pylint — https://github.com/pylint-dev/pylint

[^13]: Anthropic, « Best practices for Claude Code » — https://code.claude.com/docs/en/best-practices

[^14]: Anthropic, « Manage Claude's memory » — https://code.claude.com/docs/en/memory

[^15]: Google, « What to look for in a code review », Engineering Practices — https://google.github.io/eng-practices/review/reviewer/looking-for.html

[^16]: Google, « Small CLs », Engineering Practices — https://google.github.io/eng-practices/review/developer/small-cls.html
