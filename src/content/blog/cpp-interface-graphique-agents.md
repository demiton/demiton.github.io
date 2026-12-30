---
title: "C++ et interface graphique : un code lisible avec un agent IA"
description: "Appliquer le harnais à un projet C++ avec interface graphique (Qt, Dear ImGui) : un cœur en C++ standard testé sans fenêtre, une interface mince, CMake et ses presets, avertissements et sanitizers, clang-tidy et clazy, des tests d'interface sans écran et un AGENTS.md type."
date: 2026-12-30
category: Programmation
tags: [c++, qt, interface graphique, ia, vibe coding, architecture, qualité du code]
cover: /covers/cpp-interface-graphique-agents.svg
---

Une application C++ avec interface graphique commence souvent par une fenêtre et un fichier : la classe de la fenêtre principale. Avec un agent de code, ce fichier devient vite un bloc de deux mille lignes où se mêlent les widgets, les calculs, la lecture des fichiers, les règles métier et quelques `new` dont personne ne sait qui les libère. En C++, le prix d'un code bâclé est plus élevé qu'ailleurs : une erreur de mémoire ne lève pas d'exception, elle corrompt silencieusement l'état du programme. Les études sur le code C généré par des modèles vont dans ce sens : sur 112 000 programmes C écrits par GPT-3.5, 51,24 % contenaient au moins une vulnérabilité détectée par un vérificateur de modèles,[^1] et une seconde étude, sur 331 000 programmes et neuf modèles, trouve au moins 62,07 % de programmes vulnérables, avec des écarts faibles entre les modèles.[^2]

Cet article applique à C++ les idées de deux guides précédents :
- [Vibe coding : poser le harnais avant d'écrire la première ligne](/blog/vibe-coding-harnais/) ;
- [Cloudflare Workers en TypeScript : un code lisible avec un agent IA](/blog/cloudflare-workers-typescript-agents/).

On y retrouve le découpage, les types, les tests et les règles vérifiées par la machine, plus ce que C++ et les bibliothèques graphiques imposent en propre. Les exemples utilisent Qt 6, la bibliothèque la plus répandue pour les applications de bureau en C++ ; une section traite de Dear ImGui. Tout le code de l'article a été compilé en C++23 avec Clang contre Qt 6.12.1, avec les avertissements stricts décrits plus bas, et ses tests ont été exécutés, y compris le test de l'interface, sans écran.

## L'essentiel

- **Découper** : un cœur en C++ standard, sans Qt, qui calcule et décide ; une interface mince qui affiche et transmet les clics. Le cœur se teste en quelques millisecondes, sans fenêtre.
- **Faire respecter le découpage par CMake** : le cœur est une bibliothèque qui ne dépend pas de Qt. Un `#include` de Qt y échoue à la compilation.
- **La mémoire a un propriétaire** : pas de `new` ni de `delete` à la main dans le cœur (C++ Core Guidelines, R.11).[^3] Dans l'interface Qt, la règle est différente : chaque widget a un parent, qui le détruit.[^4]
- **Le compilateur et les outils sont les capteurs** : avertissements traités comme des erreurs, clang-tidy, clazy pour Qt, sanitizers pour les erreurs de mémoire, clang-format pour la forme.
- **Une seule commande** lance tout : `cmake --workflow --preset check`, puis l'analyse statique.
- **Donner à l'agent la documentation à jour** : depuis 2026, Qt publie des skills et un serveur MCP de documentation pour les agents.[^5]

## Le découpage : un cœur standard, une interface mince

Le motif « cœur fonctionnel, coquille impérative » s'applique à une application graphique presque comme à un serveur.
- Le **cœur** contient l'état et les règles : des structures, des fonctions, aucune dépendance à Qt, à l'horloge, au disque ni au réseau.
- La **coquille** est l'interface : elle lit les saisies, appelle le cœur, affiche le résultat. Elle possède l'horloge, les minuteurs et les fichiers.

```text
src/
  core/                 # C++ standard uniquement : pas de Qt, pas d'horloge, pas d'E/S
    pomodoro.hpp
    pomodoro.cpp
  app/                  # interface Qt : contrôleur (signaux) et fenêtres
    pomodoro_controller.hpp/.cpp
    pomodoro_window.hpp/.cpp
  main.cpp              # assemblage, rien d'autre
tests/
  pomodoro_test.cpp         # cœur, sans Qt
  pomodoro_window_test.cpp  # interface, sans écran
CMakeLists.txt
CMakePresets.json
.clang-tidy
```

Voici un minuteur « pomodoro » complet découpé ainsi : vingt-cinq minutes de travail, cinq de pause. D'abord le cœur. Même le temps écoulé lui est passé en paramètre : il ne lit jamais l'horloge.

```cpp
// src/core/pomodoro.hpp
#pragma once
// Pure core: no Qt, no clock, no I/O. Everything it needs comes in as arguments.
#include <chrono>
#include <expected>
#include <string>

namespace pomodoro {

using Duration = std::chrono::milliseconds;

enum class Phase { Idle, Work, Break };

struct Settings {
  Duration work = std::chrono::minutes{25};
  Duration pause = std::chrono::minutes{5};
};

struct State {
  Phase phase = Phase::Idle;
  Duration remaining{0};
  int completed = 0;  // finished work sessions
};

enum class SettingsError { WorkTooShort, InvalidBreak };

/// Validate the minutes typed by the user.
[[nodiscard]] std::expected<Settings, SettingsError> makeSettings(int workMinutes,
                                                                  int breakMinutes);

[[nodiscard]] State start(const Settings& settings);

/// Advance the timer by `elapsed`. The clock lives in the shell, not here.
[[nodiscard]] State tick(const State& state, Duration elapsed, const Settings& settings);

/// "24:59", rounded up to the second.
[[nodiscard]] std::string formatRemaining(Duration remaining);

}  // namespace pomodoro
```

```cpp
// src/core/pomodoro.cpp
#include "core/pomodoro.hpp"

#include <format>

namespace pomodoro {

std::expected<Settings, SettingsError> makeSettings(int workMinutes, int breakMinutes) {
  if (workMinutes < 1) return std::unexpected(SettingsError::WorkTooShort);
  if (breakMinutes < 1 || breakMinutes > workMinutes)
    return std::unexpected(SettingsError::InvalidBreak);
  return Settings{std::chrono::minutes{workMinutes}, std::chrono::minutes{breakMinutes}};
}

State start(const Settings& settings) { return {Phase::Work, settings.work, 0}; }

State tick(const State& state, Duration elapsed, const Settings& settings) {
  if (state.phase == Phase::Idle) return state;
  if (elapsed < state.remaining) return {state.phase, state.remaining - elapsed, state.completed};
  if (state.phase == Phase::Work) return {Phase::Break, settings.pause, state.completed + 1};
  return {Phase::Work, settings.work, state.completed};
}

std::string formatRemaining(Duration remaining) {
  const auto seconds = std::chrono::ceil<std::chrono::seconds>(remaining).count();
  return std::format("{:02}:{:02}", seconds / 60, seconds % 60);
}

}  // namespace pomodoro
```

- **Les erreurs sont des valeurs.** `std::expected` (C++23) renvoie soit un résultat, soit une erreur typée ; l'interface traduit chaque cas en message. Il est disponible depuis GCC 12, Clang 16 (libc++) et Visual Studio 2022 17.3.[^6]
- **Tout est initialisé** à la déclaration (Core Guidelines, ES.20 : « toujours initialiser un objet »).[^3]
- **Aucune opération spéciale** n'est écrite : ni destructeur, ni copie, ni déplacement. C'est la « règle du zéro » (C.20).[^3]

Ensuite la coquille : un contrôleur Qt qui possède le minuteur et l'horloge, appelle le cœur et émet un signal à chaque changement.

```cpp
// src/app/pomodoro_controller.hpp
#pragma once
// Shell: owns the clock and the timer, turns core states into signals.
#include <QElapsedTimer>
#include <QObject>
#include <QString>
#include <QTimer>

#include "core/pomodoro.hpp"

class PomodoroController : public QObject {
  Q_OBJECT
  Q_PROPERTY(QString remaining READ remaining NOTIFY changed)
  Q_PROPERTY(int completed READ completed NOTIFY changed)

 public:
  explicit PomodoroController(QObject* parent = nullptr);

  [[nodiscard]] QString remaining() const;
  [[nodiscard]] int completed() const;

 public slots:
  void start();
  void applySettings(int workMinutes, int breakMinutes);

 signals:
  void changed();
  void settingsRejected(const QString& reason);

 private:
  void onTick();

  pomodoro::Settings settings_;
  pomodoro::State state_;
  QTimer timer_;  // members, not pointers: they die with the controller
  QElapsedTimer clock_;
};
```

```cpp
// src/app/pomodoro_controller.cpp
#include "app/pomodoro_controller.hpp"

PomodoroController::PomodoroController(QObject* parent) : QObject(parent) {
  timer_.setInterval(250);
  connect(&timer_, &QTimer::timeout, this, &PomodoroController::onTick);
}

QString PomodoroController::remaining() const {
  return QString::fromStdString(pomodoro::formatRemaining(state_.remaining));
}

int PomodoroController::completed() const { return state_.completed; }

void PomodoroController::start() {
  state_ = pomodoro::start(settings_);
  clock_.start();
  timer_.start();
  emit changed();
}

void PomodoroController::applySettings(int workMinutes, int breakMinutes) {
  const auto settings = pomodoro::makeSettings(workMinutes, breakMinutes);
  if (!settings) {
    emit settingsRejected(settings.error() == pomodoro::SettingsError::WorkTooShort
                              ? tr("Work must last at least one minute.")
                              : tr("The break must be shorter than the work session."));
    return;
  }
  settings_ = *settings;
}

void PomodoroController::onTick() {
  const pomodoro::Duration elapsed{clock_.restart()};
  state_ = pomodoro::tick(state_, elapsed, settings_);
  emit changed();
}
```

Enfin la fenêtre, qui ne fait que placer des widgets et les relier au contrôleur :

```cpp
// src/app/pomodoro_window.cpp
#include "app/pomodoro_window.hpp"

#include <QLabel>
#include <QPushButton>
#include <QVBoxLayout>

#include "app/pomodoro_controller.hpp"

PomodoroWindow::PomodoroWindow(PomodoroController& controller, QWidget* parent) : QWidget(parent) {
  // Qt ownership: each widget gets a parent, which deletes it. No delete, no smart pointer.
  auto* time = new QLabel(controller.remaining(), this);
  auto* startButton = new QPushButton(tr("Start"), this);
  time->setObjectName("time");
  startButton->setObjectName("startButton");

  auto* layout = new QVBoxLayout(this);
  layout->addWidget(time);
  layout->addWidget(startButton);

  connect(startButton, &QPushButton::clicked, &controller, &PomodoroController::start);
  connect(&controller, &PomodoroController::changed, time,
          [time, &controller] { time->setText(controller.remaining()); });
}
```

Aucun fichier ne dépasse quarante lignes, et aucune fonction une quinzaine. Le contrôleur expose des propriétés (`Q_PROPERTY`) : la même classe sert telle quelle à une interface QML. C'est ce que recommande Qt : « les langages fortement typés comme C++ conviennent le mieux à la logique métier d'une application », et l'interface QML reste à part.[^7]

Quand l'application grandit, le découpage reste le même, en tranches : un dossier par fonctionnalité dans `core/` et dans `app/`, chacun avec ses tests. Pour les listes et les tableaux, Qt fournit l'architecture modèle/vue : un modèle (`QAbstractItemModel`) adapte les données du cœur, et plusieurs vues peuvent l'afficher « sans changer les structures de données sous-jacentes ».[^8]

## Les règles propres à Qt

Ce sont aussi les erreurs les plus fréquentes d'un agent qui écrit du Qt comme du C++ ordinaire, ou du C++ ordinaire comme du Qt.

**La propriété de la mémoire suit deux règles, une par couche.**
- Dans le cœur, les Core Guidelines s'appliquent sans exception : pas de `new` ni de `delete` explicites (R.11) ; `std::unique_ptr` pour posséder (R.20, R.21) ; jamais de transfert de propriété par un pointeur brut (I.11).[^3]
- Dans l'interface Qt, un objet créé avec un parent est « ajouté à la liste des enfants du parent, et détruit avec lui ».[^4] Le `new QLabel(…, this)` de la fenêtre est donc correct, et l'envelopper dans un `std::unique_ptr` provoquerait une double destruction. Écrivez-le dans l'`AGENTS.md`, car les deux règles se contredisent en apparence.

**Les widgets ne vivent que dans le fil principal.** La documentation de Qt le dit sans ambiguïté : « les classes graphiques, notamment QWidget et toutes ses sous-classes, ne sont pas réentrantes. Elles ne peuvent être utilisées que depuis le fil principal ».[^9] Un calcul long part dans un autre fil (`QThread`, `QtConcurrent`) et renvoie son résultat par un signal. C'est un point qu'un agent manque souvent, parce que le code fautif fonctionne la plupart du temps.

**Le cœur ne connaît pas Qt.** Un `QString` dans `core/` est le premier pas vers un cœur qu'on ne peut plus tester sans Qt. Les conversions (`QString::fromStdString`) se font à la frontière, dans le contrôleur.

**En QML, pas de propriétés de contexte.** `setContextProperty` est encore partout dans les exemples anciens, donc dans la mémoire des modèles. La documentation de Qt avertit qu'elles sont « invisibles pour tous les outils qui analysent le code QML à l'avance » : le compilateur Qt Quick, qmllint et le serveur de langage QML ne les voient pas. Elle recommande des propriétés ordinaires ou des singletons (`QML_SINGLETON`) à la place.[^10] On enregistre un type C++ avec `QML_ELEMENT`, dans une cible créée par `qt_add_qml_module`.[^11] Qt conseille aussi de préférer les liaisons déclaratives aux affectations impératives.[^7]

**Les modèles se vérifient.** `QAbstractItemModelTester`, dans le module Qt Test, attrape « les erreurs les plus courantes des classes de modèles personnalisées » et refait ses vérifications à chaque modification du modèle.[^12] Un modèle écrit par un agent devrait toujours passer par lui.

## Et Dear ImGui ?

Dear ImGui suit une autre logique : l'interface est redessinée à chaque image, sans objets persistants ni signaux. Le découpage proposé ici s'y applique encore mieux : la fonction qui dessine une image lit l'état du cœur et renvoie des actions, sans rien posséder. Il faut en revanche connaître la limite que pose son auteur : Dear ImGui est conçu pour « permettre des itérations rapides » et créer « des outils de création de contenu et des outils de visualisation ou de débogage (par opposition à une interface pour l'utilisateur moyen) ». Il ne gère ni l'internationalisation complète (texte de droite à gauche, mise en forme du texte) ni l'accessibilité.[^13] Pour une application destinée au grand public, c'est un critère de choix, pas un détail.

Pour les tests, `imgui_test_engine` automatise une interface Dear ImGui. Sa licence n'est pas celle de Dear ImGui (MIT) : elle est gratuite pour les particuliers, l'enseignement, les projets libres et les petites entreprises, payante pour les plus grandes.[^14]

## La compilation : CMake, des avertissements et des sanitizers

**CMake moderne, par cibles.** Chaque bibliothèque déclare ses dépendances avec `target_link_libraries`. Le mot-clé `PUBLIC` les transmet aux cibles qui l'utilisent, `PRIVATE` les garde pour elle.[^15] C'est ce qui rend le découpage vérifiable : le cœur ne lie pas Qt, donc les chemins d'en-têtes de Qt ne lui sont pas transmis.

```cmake
cmake_minimum_required(VERSION 3.25)
project(pomodoro LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)  # compile_commands.json for clang-tidy and clangd

find_package(Qt6 REQUIRED COMPONENTS Widgets Test)
qt_standard_project_setup()

# Warnings for our code only (Qt's imported headers are treated as system headers).
add_library(warnings INTERFACE)
target_compile_options(warnings INTERFACE
  $<$<CXX_COMPILER_ID:GNU,Clang>:-Wall -Wextra -Wpedantic -Wconversion -Wshadow -Werror>
  $<$<CXX_COMPILER_ID:MSVC>:/W4 /permissive- /WX>)

# The core: standard C++ only. It does not link Qt, so a Qt include does not compile here.
add_library(core STATIC src/core/pomodoro.cpp)
target_include_directories(core PUBLIC src)
target_link_libraries(core PRIVATE warnings)

# The shell: Qt widgets and the controller, on top of the core.
add_library(app STATIC
  src/app/pomodoro_controller.cpp
  src/app/pomodoro_window.cpp)
target_link_libraries(app PUBLIC core Qt6::Widgets PRIVATE warnings)

qt_add_executable(pomodoro src/main.cpp)
target_link_libraries(pomodoro PRIVATE app warnings)

enable_testing()
add_subdirectory(tests)
```

Nous l'avons vérifié : ajouter `#include <QString>` dans `src/core/pomodoro.cpp` fait échouer la compilation (« 'QString' file not found »). Inclure un en-tête de `app/` depuis le cœur échoue de la même manière, parce que cet en-tête inclut Qt. Cela suppose que les en-têtes de Qt ne soient pas dans un chemin de recherche par défaut du système. Une ligne dans la commande de vérification le garantit dans tous les cas (voir plus bas).

Quelques points derrière ces lignes :
- `qt_standard_project_setup()` active notamment `AUTOMOC`, qui lance le compilateur de méta-objets de Qt sur les classes marquées `Q_OBJECT`.[^16] Qt 6 est construit avec CMake, et qmake reste utilisable pour les applications.[^17]
- `CMAKE_EXPORT_COMPILE_COMMANDS` produit `compile_commands.json`, la liste exacte des commandes de compilation. clang-tidy, clazy et clangd en ont besoin. Seuls les générateurs Makefile et Ninja la produisent.[^18]
- Les en-têtes des cibles importées, comme `Qt6::Widgets`, sont traités par défaut comme des en-têtes système :[^19] les avertissements stricts ne s'appliquent qu'à votre code. Lors de nos essais, les mêmes options appliquées au code source de Catch2 produisaient une série d'erreurs dans une bibliothèque qui n'est pas la nôtre.

**Les avertissements.** Le guide de durcissement des options de compilation de l'OpenSSF recommande au minimum `-Wall -Wextra -Wformat=2 -Wconversion -Wimplicit-fallthrough -Werror=format-security`, et `-Werror` pendant le développement.[^20] Pour Visual Studio, Microsoft recommande `/W4` pour les nouveaux projets,[^21] et `/permissive-` active la conformité stricte au standard.[^22] Pour un agent, `-Werror` change tout : un avertissement n'est plus un message qu'on peut ignorer, c'est une compilation qui échoue et qu'il doit corriger.

Pour les binaires livrés, le même guide propose des options de durcissement : `-D_FORTIFY_SOURCE=3`, `-D_GLIBCXX_ASSERTIONS` (ou le mode de durcissement de libc++), `-fstack-protector-strong`, `-fstack-clash-protection`, et des options de l'éditeur de liens comme `-Wl,-z,relro -Wl,-z,now`.[^20] Elles vont dans un preset de publication, pas dans le code.

**Les presets.** `CMakePresets.json` (CMake 3.19 et plus) remplace les longues lignes de commande par des noms.[^23] Depuis CMake 3.25, un « workflow » enchaîne configuration, compilation et tests en une commande. Pour un agent, c'est précieux : il n'a pas à deviner les options.

```json
{
  "version": 6,
  "configurePresets": [
    {
      "name": "dev",
      "generator": "Ninja",
      "binaryDir": "build/dev",
      "cacheVariables": { "CMAKE_BUILD_TYPE": "Debug" }
    },
    {
      "name": "asan",
      "inherits": "dev",
      "binaryDir": "build/asan",
      "cacheVariables": {
        "CMAKE_CXX_FLAGS": "-fsanitize=address,undefined -fno-omit-frame-pointer"
      }
    }
  ],
  "buildPresets": [
    { "name": "dev", "configurePreset": "dev" },
    { "name": "asan", "configurePreset": "asan" }
  ],
  "testPresets": [
    { "name": "dev", "configurePreset": "dev", "output": { "outputOnFailure": true } },
    { "name": "asan", "configurePreset": "asan", "output": { "outputOnFailure": true } }
  ],
  "workflowPresets": [
    {
      "name": "check",
      "steps": [
        { "type": "configure", "name": "dev" },
        { "type": "build", "name": "dev" },
        { "type": "test", "name": "dev" }
      ]
    }
  ]
}
```

**Les sanitizers** sont le capteur le plus utile en C++, parce qu'ils transforment une corruption silencieuse en arrêt immédiat avec la ligne fautive.
- **AddressSanitizer** détecte les accès hors limites et les utilisations après libération, pour un ralentissement typique d'un facteur 2.[^24]
- **UndefinedBehaviorSanitizer** détecte les comportements indéfinis (débordements d'entiers signés, décalages invalides…) pour un coût faible.[^25]
- **ThreadSanitizer** détecte les accès concurrents, au prix d'un ralentissement de 5 à 15 fois et d'une mémoire multipliée par 5 à 10.[^26] Il ne se combine pas avec AddressSanitizer :[^27] il lui faut son propre preset.

Faites passer les tests dans le preset `asan` à chaque intégration continue, et `tsan` dès que l'application utilise des fils.

## Les règles vérifiées par la machine

**clang-tidy** applique des centaines de vérifications, rangées par familles : `cppcoreguidelines-` pour les Core Guidelines, `bugprone-`, `modernize-`, `performance-`, `readability-`, `misc-`.[^28] Tout activer d'un coup est une erreur : sur le petit projet de cet article, ces familles réunies produisaient 47 alertes, dont aucune ne signalait un vrai défaut. C'étaient des préférences de style (type de retour en fin de déclaration, accolades, initialiseurs nommés), des nombres « magiques » comme les 60 secondes d'une minute, la taille des énumérations, des inclusions à la manière d'include-what-you-use, et deux faux positifs dus aux macros et à la gestion mémoire de Qt. La bonne méthode : partir de quelques familles, désactiver une à une les vérifications bruyantes, chacune avec sa raison.

```yaml
# .clang-tidy
Checks: >
  -*,
  bugprone-*,
  cppcoreguidelines-*,
  modernize-*,
  performance-*,
  misc-const-correctness,
  misc-unused-parameters,
  readability-else-after-return,
  readability-function-cognitive-complexity,
  readability-function-size,
  readability-implicit-bool-conversion,
  readability-make-member-function-const,
  -bugprone-easily-swappable-parameters,
  -cppcoreguidelines-avoid-magic-numbers,
  -cppcoreguidelines-owning-memory,
  -modernize-use-designated-initializers,
  -modernize-use-trailing-return-type,
  -performance-enum-size
WarningsAsErrors: "*"
HeaderFilterRegex: "src/.*"
CheckOptions:
  readability-function-cognitive-complexity.Threshold: 15
  readability-function-size.LineThreshold: 40
  readability-function-size.ParameterThreshold: 4
  readability-function-size.NestingThreshold: 3
```

- `WarningsAsErrors` transforme chaque alerte en erreur.[^28]
- Les seuils de taille et de complexité ne sont pas actifs par défaut. La complexité cognitive est fixée à 25 par défaut,[^29] et `readability-function-size` n'a de seuil par défaut que pour le nombre d'instructions (800).[^30] Il faut donc les régler : ce sont les garde-fous directs contre les fonctions qui enflent.
- `cppcoreguidelines-owning-memory` signale tout `new` dont le résultat n'est pas un propriétaire déclaré. C'est exactement R.11, mais elle rejette aussi le `new QLabel(…, this)` de Qt. La solution : la désactiver à la racine et la réactiver dans le cœur, avec un second fichier `src/core/.clang-tidy`. L'option `InheritParentConfig` applique ce fichier par-dessus celui du dossier parent.[^28]

```yaml
# src/core/.clang-tidy
InheritParentConfig: true
# The core has no Qt parent/child ownership: a raw new is always a bug here.
Checks: "cppcoreguidelines-owning-memory"
```

Nous avons vérifié le résultat : une fonction qui renvoie `new int(3)` est refusée dans `src/core/`, une variable non initialisée et une boucle à indices aussi, alors que la fenêtre Qt passe.

**clazy** est l'analyseur propre à Qt : un greffon de Clang, maintenu par KDE, avec plus de cinquante vérifications spécifiques à Qt et des corrections automatiques.[^31] clang-tidy n'a pas de module Qt. clazy range ses vérifications par niveaux : le niveau 0 n'a presque aucun faux positif, le niveau 1 est le niveau par défaut, le niveau 2 est plus bavard. Il s'utilise comme compilateur ou, plus simplement, sur la base de compilation : `clazy-standalone -checks=level1 -p build/dev/compile_commands.json`.

**clang-format** fixe la forme une fois pour toutes, à partir d'un style de base (LLVM, Google, Chromium, Mozilla, WebKit, Microsoft ou GNU).[^32] Qt utilise le sien, basé sur WebKit avec des lignes de 100 caractères.[^33] Peu importe lequel : l'essentiel est que l'agent ne discute plus de mise en forme et que les diffs ne contiennent que du fond.

**qmllint**, pour le QML, signale les erreurs et certains anti-motifs ; `qt_add_qml_module` crée une cible `all_qmllint` qui le lance sur tout le projet.[^34][^11]

## Les tests : le cœur sans fenêtre, l'interface sans écran

Le découpage paie ici. Le cœur se teste avec n'importe quel cadre de test C++ (GoogleTest, Catch2, doctest), sans Qt, en quelques millisecondes.[^35]

```cpp
// tests/pomodoro_test.cpp
#include "core/pomodoro.hpp"

#include <catch2/catch_test_macros.hpp>

using namespace pomodoro;
using namespace std::chrono_literals;

TEST_CASE("work turns into a break when time is up") {
  const Settings settings{25min, 5min};
  const State next = tick(start(settings), 25min, settings);
  CHECK(next.phase == Phase::Break);
  CHECK(next.remaining == 5min);
  CHECK(next.completed == 1);
}

TEST_CASE("settings typed by the user are validated") {
  CHECK(makeSettings(25, 5).has_value());
  CHECK(makeSettings(0, 5).error() == SettingsError::WorkTooShort);
  CHECK(makeSettings(25, 30).error() == SettingsError::InvalidBreak);
}

TEST_CASE("remaining time is rounded up to the second") {
  CHECK(formatRemaining(25min) == "25:00");
  CHECK(formatRemaining(1001ms) == "00:02");
}
```

Le test qui vérifie que vingt-cinq minutes de travail se terminent par une pause ne prend pas vingt-cinq minutes : le temps est un paramètre. C'est le bénéfice direct d'un cœur qui ne lit pas l'horloge.

L'interface se teste avec **Qt Test** : `QTest::mouseClick` simule un clic et `QSignalSpy` enregistre les signaux émis.[^36][^37] Avec la plateforme `offscreen`, les tests de widgets tournent « sans rien afficher à l'écran », donc dans l'intégration continue. Qt précise que cette plateforme n'est pleinement prise en charge que sous X11 pour l'instant.[^36]

```cpp
// tests/pomodoro_window_test.cpp
#include "app/pomodoro_window.hpp"

#include <QLabel>
#include <QPushButton>
#include <QSignalSpy>
#include <QTest>

#include "app/pomodoro_controller.hpp"

class PomodoroWindowTest : public QObject {
  Q_OBJECT

 private slots:
  void startButtonStartsTheTimer() {
    PomodoroController controller;
    PomodoroWindow window(controller);
    auto* button = window.findChild<QPushButton*>("startButton");
    QVERIFY(button != nullptr);

    QTest::mouseClick(button, Qt::LeftButton);

    QCOMPARE(window.findChild<QLabel*>("time")->text(), QString("25:00"));
  }

  void invalidSettingsAreRejected() {
    PomodoroController controller;
    QSignalSpy rejected(&controller, &PomodoroController::settingsRejected);
    controller.applySettings(0, 5);
    QCOMPARE(rejected.count(), 1);
  }
};

QTEST_MAIN(PomodoroWindowTest)
#include "pomodoro_window_test.moc"
```

```cmake
# tests/CMakeLists.txt
include(FetchContent)
FetchContent_Declare(Catch2
  GIT_REPOSITORY https://github.com/catchorg/Catch2.git
  GIT_TAG v3.16.1)
FetchContent_MakeAvailable(Catch2)
include(Catch)

# Core tests: no Qt, no window, milliseconds to run.
add_executable(core_tests pomodoro_test.cpp)
target_link_libraries(core_tests PRIVATE core warnings Catch2::Catch2WithMain)
catch_discover_tests(core_tests)

# GUI test: real widgets, no screen (offscreen platform).
qt_add_executable(window_tests pomodoro_window_test.cpp)
target_link_libraries(window_tests PRIVATE app warnings Qt6::Test)
add_test(NAME window_tests COMMAND window_tests)
set_tests_properties(window_tests PROPERTIES ENVIRONMENT "QT_QPA_PLATFORM=offscreen")
```

Les noms d'objets (`setObjectName("startButton")`) servent de points d'accroche aux tests : un test qui cherche les widgets par leur position casse au premier changement de mise en page.

Pour le QML, **Qt Quick Test** écrit les tests en JavaScript, dans un type `TestCase`.[^38] Deux outils complètent la panoplie quand le cœur grandit : les tests d'approbation (ApprovalTests.cpp), qui comparent une sortie à une référence validée par un humain, et le fuzzing (libFuzzer) pour tout ce qui lit des fichiers.[^39][^40] libFuzzer est encore maintenu, mais ses auteurs travaillent désormais sur un autre moteur, Centipede.[^40]

## Une seule commande

Tout tient dans un script court, lancé par l'agent avant de rendre la main, par un hook de commit et par l'intégration continue :

```sh
#!/bin/sh
# tools/check.sh: everything that must pass before handing back.
set -eu
cmake --workflow --preset check                  # configure, build (-Werror), tests
run-clang-tidy -quiet -p build/dev "$PWD/src/"   # .clang-tidy rules, our code only
git ls-files '*.cpp' '*.hpp' | xargs clang-format --dry-run --Werror
if grep -rn '#include <Q' src/core; then echo "src/core/ must not use Qt"; exit 1; fi
```

Un détail appris en l'essayant : le filtre de `run-clang-tidy` est une expression régulière appliquée au chemin complet. Avec un simple `src/`, il analysait aussi les sources de Catch2 téléchargées dans `build/dev/_deps/catch2-src/src/`. Le chemin absolu du projet évite cela.

## Donner à l'agent la documentation à jour

Comme pour Cloudflare, ce qu'un modèle a appris peut être dépassé, surtout pour Qt : les exemples Qt 5 et les propriétés de contexte abondent dans ses données d'entraînement. Qt a réagi en 2026 :
- **Qt Agentic Tools** regroupe treize skills officielles au format `SKILL.md`, utilisables dans Claude Code, Codex CLI, Gemini CLI et GitHub Copilot. Elles portent par exemple sur CMake (`qt-cmake-project`), la relecture de code C++ et QML (`qt-cpp-review`, `qt-qml-review`) et les tests QML. Elles sont publiées sous licence BSD-3-Clause.[^5]
- Un **serveur MCP de documentation**, hébergé par Qt, sert la documentation de Qt 6.8.4 (LTS) et de Qt 6.11.0 directement à l'agent.[^5]
- Selon Qt, la skill de code QML fait passer Claude Sonnet 4.6 de 64 % à 75 % de réussite sur son banc d'essai QML100. La skill de relecture lance d'abord un analyseur déterministe, puis un ou plusieurs agents selon la taille du code.[^41] Ce sont des chiffres de l'éditeur.
- **Qt Creator** contient un serveur MCP qui permet à un assistant de compiler, lancer, déboguer et naviguer dans le projet,[^42] et une extension ACP qui accueille Claude Code, Codex et d'autres agents dans l'éditeur. L'ancien Qt AI Assistant n'est plus distribué depuis le 30 septembre 2026, et son support s'arrête le 31 décembre 2026.[^43]

Qt prévient lui-même que ces outils « dépendent de modèles de langage, qui peuvent se tromper ».[^5] Ils complètent les capteurs déterministes décrits plus haut, ils ne les remplacent pas.

## Un AGENTS.md type pour un projet C++ avec interface graphique

À ajouter aux sections générales du [guide sur le harnais](/blog/vibe-coding-harnais/) :

```markdown
## C++ et Qt
- Vérifier : `tools/check.sh` (workflow CMake : compilation -Werror + tests ; clang-tidy ;
  clang-format ; cœur sans Qt) avant de rendre la main. Tests mémoire : preset `asan`.
- Découpage : `src/core/` = C++ standard seulement, sans Qt, sans horloge, sans fichier ni réseau ;
  `src/app/` = interface Qt mince, qui appelle le cœur ; `main.cpp` = assemblage.
- Le temps, les fichiers et l'aléatoire entrent dans le cœur par paramètres.
- Mémoire, cœur : jamais de new/delete ; valeurs, conteneurs standard, std::unique_ptr.
- Mémoire, Qt : chaque widget reçoit un parent, qui le détruit ; jamais de unique_ptr sur un
  QObject qui a un parent.
- Widgets : fil principal uniquement. Calcul long = QtConcurrent ou QThread + signal.
- Erreurs attendues = std::expected ; exceptions seulement pour l'exceptionnel.
- QML : pas de setContextProperty ; QML_ELEMENT / QML_SINGLETON dans qt_add_qml_module.
- Tout widget testé a un objectName. Tout modèle passe par QAbstractItemModelTester.
- Ne jamais désactiver un avertissement, une règle clang-tidy ou un test pour faire passer
  la vérification : le signaler.
- Pas de dépendance nouvelle (FetchContent, vcpkg, Conan) sans le demander.
```

## Relire du C++ généré

En plus des questions générales (le code existe-t-il déjà, cette abstraction a-t-elle plus d'un utilisateur, puis-je expliquer cette fonction en une phrase), quelques points propres à C++ et aux interfaces graphiques :

- Un `new` sans parent Qt, un `delete`, ou un pointeur brut qui possède quelque chose ?
- Un `QString`, un `QObject` ou un `#include <Q…>` dans le cœur ?
- Un widget créé ou modifié depuis un autre fil que le fil principal ?
- Une classe de fenêtre qui calcule au lieu d'appeler le cœur ?
- Une règle clang-tidy désactivée, un `// NOLINT` ou un avertissement supprimé dans le diff ?
- Une classe de base abstraite avec une seule implémentation, ou une fabrique qui ne fabrique qu'un type ? C'est la pente naturelle d'un agent en C++, et presque toujours de trop.
- Des destructeurs, constructeurs de copie ou opérateurs d'affectation écrits à la main là où la règle du zéro suffisait ?

## Ce que l'on ne sait pas

- **Les études sur le code généré portent sur le C**, entre 2021 et 2024. Nous n'avons pas trouvé d'étude équivalente pour le C++ moderne, où les conteneurs et les pointeurs intelligents évitent une partie de ces erreurs.
- **Qt ne publie pas de guide de structure de projet.** Le découpage proposé ici (cœur standard, contrôleur, fenêtres) applique les motifs généraux et la recommandation de Qt de séparer la logique métier de l'interface ; ce n'est pas une architecture officielle.
- **L'isolement du cœur par CMake** repose sur l'absence des en-têtes de Qt dans les chemins système par défaut. La ligne de `grep` de la commande de vérification couvre les autres cas.
- **Les chiffres des skills de Qt** viennent de l'éditeur, sur son propre banc d'essai.
- **La liste de vérifications clang-tidy et les seuils proposés** sont des choix de départ, réglés sur un petit projet, pas des valeurs démontrées. Les versions et chiffres cités sont ceux des documentations au 30 décembre 2026.

[^1]: N. Tihanyi et al., « The FormAI Dataset: Generative AI in Software Security Through the Lens of Vulnerability Classification », PROMISE 2023 — https://arxiv.org/abs/2307.02192

[^2]: N. Tihanyi et al., « How secure is AI-generated Code: A Large-Scale Comparison of Large Language Models », avril 2024 — https://arxiv.org/abs/2404.18353

[^3]: B. Stroustrup, H. Sutter (dir.), « C++ Core Guidelines » : R.11, R.20, R.21, I.11, ES.20, C.20 — https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines

[^4]: Qt, « Object Trees & Ownership » — https://doc.qt.io/qt-6/objecttrees.html

[^5]: Qt, « Qt Agentic Tools » — https://doc.qt.io/agentictools/

[^6]: État de prise en charge de C++23 : libstdc++ — https://gcc.gnu.org/onlinedocs/libstdc++/manual/status.html ; libc++ — https://libcxx.llvm.org/Status/Cxx23.html ; MSVC STL — https://github.com/microsoft/STL/wiki/VS-2022-Changelog

[^7]: Qt, « Best Practices for QML and Qt Quick » — https://doc.qt.io/qt-6/qtquick-bestpractices.html

[^8]: Qt, « Model/View Programming » — https://doc.qt.io/qt-6/model-view-programming.html

[^9]: Qt, « Threads and QObjects » — https://doc.qt.io/qt-6/threads-qobject.html

[^10]: Qt, « Embedding C++ Objects into QML with Context Properties » — https://doc.qt.io/qt-6/qtqml-cppintegration-contextproperties.html

[^11]: Qt, « Defining QML Types from C++ » — https://doc.qt.io/qt-6/qtqml-cppintegration-definetypes.html ; « qt_add_qml_module » — https://doc.qt.io/qt-6/qt-add-qml-module.html

[^12]: Qt, « QAbstractItemModelTester » — https://doc.qt.io/qt-6/qabstractitemmodeltester.html

[^13]: Dear ImGui, README — https://github.com/ocornut/imgui/blob/master/docs/README.md

[^14]: Dear ImGui Test Engine — https://github.com/ocornut/imgui_test_engine

[^15]: CMake, « target_link_libraries » — https://cmake.org/cmake/help/latest/command/target_link_libraries.html

[^16]: Qt, « qt_standard_project_setup » — https://doc.qt.io/qt-6/qt-standard-project-setup.html

[^17]: Qt, « Build System Changes in Qt 6 » — https://doc.qt.io/qt-6/qt6-buildsystem.html

[^18]: CMake, « CMAKE_EXPORT_COMPILE_COMMANDS » — https://cmake.org/cmake/help/latest/variable/CMAKE_EXPORT_COMPILE_COMMANDS.html

[^19]: CMake, « NO_SYSTEM_FROM_IMPORTED » — https://cmake.org/cmake/help/latest/prop_tgt/NO_SYSTEM_FROM_IMPORTED.html

[^20]: OpenSSF, « Compiler Options Hardening Guide for C and C++ », mis à jour le 20 août 2026 — https://best.openssf.org/Compiler-Hardening-Guides/Compiler-Options-Hardening-Guide-for-C-and-C++.html

[^21]: Microsoft, « /w, /W0, /W1, /W2, /W3, /W4, /w1, /w2, /w3, /w4, /Wall, /wd, /we, /wo, /Wv, /WX (Warning level) » — https://learn.microsoft.com/en-us/cpp/build/reference/compiler-option-warning-level

[^22]: Microsoft, « /permissive- (Standards conformance) » — https://learn.microsoft.com/en-us/cpp/build/reference/permissive-standards-conformance

[^23]: CMake, « cmake-presets(7) » — https://cmake.org/cmake/help/latest/manual/cmake-presets.7.html

[^24]: Clang, « AddressSanitizer » — https://clang.llvm.org/docs/AddressSanitizer.html

[^25]: Clang, « UndefinedBehaviorSanitizer » — https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html

[^26]: Clang, « ThreadSanitizer » — https://clang.llvm.org/docs/ThreadSanitizer.html

[^27]: GCC, « Program Instrumentation Options » (`-fsanitize=address`, `-fsanitize=thread`) — https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html

[^28]: LLVM, « Clang-Tidy » — https://clang.llvm.org/extra/clang-tidy/index.html

[^29]: LLVM, « readability-function-cognitive-complexity » — https://clang.llvm.org/extra/clang-tidy/checks/readability/function-cognitive-complexity.html

[^30]: LLVM, « readability-function-size » — https://clang.llvm.org/extra/clang-tidy/checks/readability/function-size.html

[^31]: KDE, « clazy » — https://github.com/KDE/clazy

[^32]: LLVM, « Clang-Format Style Options » — https://clang.llvm.org/docs/ClangFormatStyleOptions.html

[^33]: Qt, fichier `_clang-format` du dépôt qt5 — https://github.com/qt/qt5/blob/dev/_clang-format

[^34]: Qt, « qmllint » — https://doc.qt.io/qt-6/qtqml-tooling-qmllint.html

[^35]: GoogleTest — https://github.com/google/googletest ; Catch2 — https://github.com/catchorg/Catch2 ; doctest — https://github.com/doctest/doctest

[^36]: Qt, « Qt Test Overview » — https://doc.qt.io/qt-6/qtest-overview.html

[^37]: Qt, « QSignalSpy » — https://doc.qt.io/qt-6/qsignalspy.html

[^38]: Qt, « Qt Quick Test » — https://doc.qt.io/qt-6/qtquicktest-index.html

[^39]: ApprovalTests.cpp — https://github.com/approvals/ApprovalTests.cpp

[^40]: LLVM, « libFuzzer » — https://llvm.org/docs/LibFuzzer.html

[^41]: Peter Schneider (Qt), « Introducing Qt Agentic Development Skills », 28 avril 2026, mis à jour le 22 octobre 2026 — https://www.qt.io/blog/introducing-qt-agentic-development-skills

[^42]: Qt, « Set up Qt Creator MCP server » — https://doc.qt.io/qtcreator/creator-how-to-mcp-server.html

[^43]: Peter Schneider (Qt), « Qt AI Assistant Retires as We Invest in Agentic Development Tools », 1er septembre 2026 — https://www.qt.io/blog/qt-ai-assistant-retires-as-we-invest-in-agentic-development-tools
