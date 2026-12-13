# Aide

**[English](Help)** | **Français**

**Dernière mise à jour** : 2026-12-13 (dynamic-cli 0.11.0)

---

## Table des matières

- [Vue d'ensemble](#vue-densemble)
- [Formes selon le mode](#formes-selon-le-mode)
- [Aide de l'application et des commandes](#aide-de-lapplication-et-des-commandes)
- [Aide d'un élément](#aide-dun-élément)
- [Indications d'erreur](#indications-derreur)
- [Formatters personnalisés](#formatters-personnalisés)

Voir aussi : [Syntaxe de configuration](Référence-de-Syntaxe) · [Directives du REPL](Directives-REPL)

---

## Vue d'ensemble

*Depuis la v0.11.0 ([DD-033](https://github.com/biface/dcli/issues/104)).*

L'aide se présente à trois niveaux, tous construits à partir de la
configuration :

- **aide de l'application** : toutes les commandes et les options
  globales ;
- **aide d'une commande** : tout ce que la commande déclare, sous une
  forme compacte ;
- **aide d'un élément** : un argument, une option, une option globale, un
  discriminant ou une clé d'une commande, en détail.

L'aide passe par le `HelpFormatter` de l'application, ou par
`DefaultHelpFormatter` quand aucun n'a été fourni. `DefaultHelpFormatter`
n'écrit qu'en anglais ; une application qui a besoin d'une autre langue
fournit son propre formatter (voir
[Formatters personnalisés](#formatters-personnalisés)). Les sorties
ci-dessous sont donc en anglais.

Les exemples utilisent l'exemple `task_runner` du dépôt
(`cargo run --example task_runner -- --help`).

---

## Formes selon le mode

La CLI et le REPL ne reconnaissent pas les mêmes formes d'aide.

| Forme                              | CLI | REPL                       |
|------------------------------------|-----|----------------------------|
| `--help`                           | oui | oui                        |
| `--help <commande>`                | oui | oui                        |
| `--help <commande> <élément>...`   | oui | oui                        |
| `--help <option globale>`          | oui | oui                        |
| `-h`, suivi des mêmes mots         | non | oui                        |
| `<commande> --help`, `<commande> -h` | non | oui, aide de la commande |
| `:help [commande]`                 | non | oui                        |

En CLI, `--help` n'est lu qu'en premier argument : `-h` est signalé comme
une commande inconnue, et `<commande> --help` comme une option inconnue
de la commande.

Dans le REPL, `:help` prend au plus une commande et liste les
[directives](Directives-REPL) après l'aide de l'application.

---

## Aide de l'application et des commandes

L'aide de l'application liste les commandes et, quand la configuration en
déclare, les options globales :

```text
$ task_runner --help
tasks 1.0.0

USAGE:
    <command> [arguments] [options] [global options]

COMMANDS:
    add           Add a new task
    list          List tasks
    ...

GLOBAL OPTIONS:
    --quiet, -q      (bool)  Print nothing when add, complete, delete or clear succeeds
    --style          (string) {emoji|ascii}  Priority markers in list: emoji or ascii [default: emoji]

Run with '--help <command>' for more information on a command.
```

L'aide d'une commande montre ce que la commande déclare :

```text
$ task_runner --help add
add — Add a new task

USAGE:
    add <description> [options] [global options]

ARGUMENTS:
    description      (string, required)  Task description

OPTIONS:
    --priority, -p      (string) {low|medium|high}  Task priority [default: medium]
    --notify            (repeatable) {email|webhook}  Notify someone when the task is completed

GLOBAL OPTIONS:
    --quiet, -q      (bool)  Print nothing when add, complete, delete or clear succeeds
    --style          (string) {emoji|ascii}  Priority markers in list: emoji or ascii [default: emoji]

ALIASES:
    new, create
```

- `required` signale un argument ou une option obligatoire ; les `choices`
  sont affichés en ligne (`{low|medium|high}`), de même que le `default`.
- Un argument se termine par un résumé de ses
  [règles de validation](Référence-de-Syntaxe#règles-de-validation) :
  `[>= 0]`, `[0..=100]`, `[ext: yaml|yml]`, `[must exist]`.
- Une [option répétable](Référence-de-Syntaxe#options-répétables) affiche
  `(repeatable)` et ses discriminants, pas leurs clés : c'est l'aide d'un
  élément qui les montre.
- Les drapeaux sont listés forme longue d'abord (`--priority, -p`).
- `USAGE` se termine par `[global options]` quand la configuration en
  déclare.

---

## Aide d'un élément

`--help <commande> <élément>...` affiche un élément seul. Les mots
désignent l'élément tel que l'utilisateur le tape :

| Élément                                  | Chemin                                   |
|------------------------------------------|------------------------------------------|
| Argument                                 | `--help add description`                 |
| Option, par son drapeau long ou court    | `--help add --priority`, `--help add -p` |
| Discriminant d'une option répétable      | `--help add --notify webhook`            |
| Clé d'un discriminant                    | `--help add --notify webhook token`      |
| Option globale                           | `--help --style`, `--help list --quiet`  |

Un alias de la commande mène à la même aide (`--help new -p`).

**Une option** : type, choix, valeur par défaut.

```text
$ task_runner --help add -p
add --priority — Task priority

USAGE:
    add --priority <string>

DETAILS:
    flags       --priority, -p
    type        string
    required    no
    choices     low, medium, high
    default     medium
```

**Une option répétable** : ses discriminants et leurs clés.

```text
$ task_runner --help add --notify
add --notify — Notify someone when the task is completed

USAGE:
    add --notify <email|webhook> [<key>=<value>]...

DISCRIMINANTS:
    email      to (required)
    webhook    url (required), token
```

**Un discriminant** : le tableau de ses clés.

```text
$ task_runner --help add --notify webhook
add --notify webhook — Notify someone when the task is completed

USAGE:
    add --notify webhook url=<string> [<key>=<value>]...

KEYS:
    url      (string, required)          Endpoint URL
    token    (string, optional, secure)  Bearer token (keeps the line out of the REPL history)
```

**Une clé** : son type, si elle est obligatoire, et si elle est `secure`.

```text
$ task_runner --help add --notify webhook token
add --notify webhook token — Bearer token (keeps the line out of the REPL history)

USAGE:
    add --notify webhook token=<string>

DETAILS:
    type        string
    required    no
    secure      yes: the line is kept out of the REPL history
```

**Une option globale** : seule, ou après une commande.

```text
$ task_runner --help --style
--style — Priority markers in list: emoji or ascii

USAGE:
    --style <string>

DETAILS:
    scope       global, applies to every command
    flags       --style
    type        string
    required    no
    choices     emoji, ascii
    default     emoji
```

**Un chemin qui ne désigne rien** affiche le mot en échec et ce qui était
attendu à sa place :

```text
$ task_runner --help add --notify sms
Unknown item: 'sms' after 'add --notify'

Available: email, webhook
```

---

## Indications d'erreur

L'indication d'une erreur d'analyse désigne l'élément en cause, pour
pouvoir être lancée telle quelle :

| Erreur                        | Indication                                                |
|-------------------------------|-----------------------------------------------------------|
| Argument manquant             | `Run --help add description for this argument.`           |
| Option manquante              | `Run --help export --to for this option.`                 |
| Discriminant inconnu          | `Run --help add --notify to see the valid kinds.`         |
| Clé inconnue                  | `Run --help add --notify email to see the valid keys.`    |
| Clé manquante                 | `Run --help add --notify email to see the required keys.` |
| Trop d'arguments              | `Run --help add for the expected usage.`                  |

`task_runner` ne déclare pas d'option obligatoire : la ligne « option
manquante » vient d'une commande `export` dont l'option `--to` est
obligatoire.

Les indications et les messages d'erreur désignent une option par son
drapeau tel que déclaré : le drapeau long, sinon le court (`-x` pour une
option sans drapeau long). Dans le REPL, la même indication fonctionne
telle quelle, et `-h` peut remplacer `--help`.

```text
tasks > add x --notify email
Error: Missing required parameter 'to' for option --notify (discriminant 'email')
  ℹ Run --help add --notify email to see the required keys.
```

---

## Formatters personnalisés

Un formatter implémente `HelpFormatter`. L'aide d'un élément passe par
`format_item()`, qui reçoit un `HelpTarget` :

| Variante                   | Élément                       | Champs                                                |
|----------------------------|-------------------------------|-------------------------------------------------------|
| `HelpTarget::Argument`     | argument positionnel          | `command`, `argument`                                 |
| `HelpTarget::Option`       | option d'une commande         | `command`, `option`                                   |
| `HelpTarget::GlobalOption` | option globale                | `command` (celle où elle a été nommée, s'il y en a une), `option` |
| `HelpTarget::Discriminant` | discriminant                  | `command`, `option`, `discriminant`                   |
| `HelpTarget::Parameter`    | clé d'un discriminant         | `command`, `option`, `discriminant`, `parameter`      |

Une cible désigne un emplacement de la configuration, pas ce qui a été
tapé : un alias, un drapeau court et un drapeau long mènent à la même
cible.

`format_item()` a un corps par défaut : il affiche l'aide de la commande
qui déclare l'élément, ou l'aide de l'application pour une option
globale. Un formatter écrit avant la v0.11.0 compile toujours et en
montre plus que demandé, jamais moins. `HelpTarget` est
`#[non_exhaustive]` : un `match` dessus a besoin d'une branche joker, qui
peut se rabattre sur un autre formatter.

```rust
use dynamic_cli::config::schema::CommandsConfig;
use dynamic_cli::config::DirectiveDefinition;
use dynamic_cli::help::{DefaultHelpFormatter, HelpFormatter, HelpTarget};

/// Une ligne pour une option, le rendu par défaut pour tout le reste
struct OneLineOptions(DefaultHelpFormatter);

impl HelpFormatter for OneLineOptions {
    fn format_app(&self, config: &CommandsConfig) -> String {
        self.0.format_app(config)
    }

    fn format_command(&self, config: &CommandsConfig, command: &str) -> String {
        self.0.format_command(config, command)
    }

    fn format_directives(&self, directives: &[DirectiveDefinition]) -> String {
        self.0.format_directives(directives)
    }

    fn format_item(&self, config: &CommandsConfig, target: &HelpTarget<'_>) -> String {
        match target {
            HelpTarget::Option { command, option } => {
                let flag = match (&option.long, &option.short) {
                    (Some(long), _) => format!("--{long}"),
                    (None, Some(short)) => format!("-{short}"),
                    (None, None) => option.name.clone(),
                };
                format!("{} {}: {}\n", command.name, flag, option.description)
            }
            // `HelpTarget` est non exhaustif : garder une branche joker.
            _ => self.0.format_item(config, target),
        }
    }
}
```

Le formatter est fourni par le builder :

```rust
let app = CliBuilder::new()
    .config_file("commands.yaml")
    .help_formatter(Box::new(OneLineOptions(DefaultHelpFormatter::new())))
    // ...
    .build()?;
```

Voir le [module `help`](https://docs.rs/dynamic-cli/latest/dynamic_cli/help/)
sur docs.rs pour le trait complet.
