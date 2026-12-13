# Help

**English** | **[Français](Aide)**

**Last Updated**: 2026-12-13 (dynamic-cli 0.11.0)

---

## Table of Contents

- [Overview](#overview)
- [Forms by mode](#forms-by-mode)
- [Application and command help](#application-and-command-help)
- [Item help](#item-help)
- [Error hints](#error-hints)
- [Custom formatters](#custom-formatters)

See also: [Configuration syntax](Syntax-Reference) · [REPL Directives](REPL-Directives)

---

## Overview

*Since v0.11.0 ([DD-033](https://github.com/biface/dcli/issues/104)).*

Help comes at three levels, all built from the configuration:

- **application help**: every command and the global options;
- **command help**: everything a command declares, in a compact form;
- **item help**: one argument, option, global option, discriminant or
  key of a command, in detail.

Help goes through the application's `HelpFormatter`, or
`DefaultHelpFormatter` when none was supplied. `DefaultHelpFormatter`
writes English only; an application that needs another language supplies
its own formatter (see [Custom formatters](#custom-formatters)).

The examples below use the `task_runner` example of the repository
(`cargo run --example task_runner -- --help`).

---

## Forms by mode

The CLI and the REPL do not recognise the same help forms.

| Form                               | CLI | REPL                     |
|------------------------------------|-----|--------------------------|
| `--help`                           | yes | yes                      |
| `--help <command>`                 | yes | yes                      |
| `--help <command> <item>...`       | yes | yes                      |
| `--help <global option>`           | yes | yes                      |
| `-h`, followed by the same words   | no  | yes                      |
| `<command> --help`, `<command> -h` | no  | yes, help of the command |
| `:help [command]`                  | no  | yes                      |

In the CLI, `--help` is read only as the first argument: `-h` is reported
as an unknown command, and `<command> --help` as an unknown option of the
command.

In the REPL, `:help` takes a command at most and lists the
[directives](REPL-Directives) after the application help.

---

## Application and command help

The application help lists the commands and, when the configuration
declares any, the global options:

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

The command help shows what the command declares:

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

- `required` marks a mandatory argument or option; `choices` are shown
  inline (`{low|medium|high}`), and so is the `default`.
- An argument ends with a summary of its [validation
  rules](Syntax-Reference#validation-rules): `[>= 0]`, `[0..=100]`,
  `[ext: yaml|yml]`, `[must exist]`.
- A [repeatable option](Syntax-Reference#repeatable-options) shows
  `(repeatable)` and its discriminants, not their keys: item help shows
  those.
- Flags are listed long form first (`--priority, -p`).
- `USAGE` ends with `[global options]` when the configuration declares
  any.

---

## Item help

`--help <command> <item>...` prints one item alone. The words name the
item as the user types it:

| Item                              | Path                                  |
|-----------------------------------|---------------------------------------|
| Argument                          | `--help add description`              |
| Option, by long or short flag     | `--help add --priority`, `--help add -p` |
| Discriminant of a repeatable option | `--help add --notify webhook`       |
| Key of a discriminant             | `--help add --notify webhook token`   |
| Global option                     | `--help --style`, `--help list --quiet` |

An alias of the command leads to the same help (`--help new -p`).

**An option**: type, choices, default.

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

**A repeatable option**: its discriminants and their keys.

```text
$ task_runner --help add --notify
add --notify — Notify someone when the task is completed

USAGE:
    add --notify <email|webhook> [<key>=<value>]...

DISCRIMINANTS:
    email      to (required)
    webhook    url (required), token
```

**A discriminant**: the table of its keys.

```text
$ task_runner --help add --notify webhook
add --notify webhook — Notify someone when the task is completed

USAGE:
    add --notify webhook url=<string> [<key>=<value>]...

KEYS:
    url      (string, required)          Endpoint URL
    token    (string, optional, secure)  Bearer token (keeps the line out of the REPL history)
```

**A key**: its type, whether it is required, and whether it is
`secure`.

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

**A global option**: alone, or after a command.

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

**A path that names nothing** prints the word that failed and what was
expected in its place:

```text
$ task_runner --help add --notify sms
Unknown item: 'sms' after 'add --notify'

Available: email, webhook
```

---

## Error hints

The hint of a parse error names the item at fault, so it can be run as
is:

| Error                                   | Hint                                                   |
|-----------------------------------------|--------------------------------------------------------|
| Missing argument                        | `Run --help add description for this argument.`        |
| Missing option                          | `Run --help export --to for this option.`              |
| Unknown discriminant                    | `Run --help add --notify to see the valid kinds.`      |
| Unknown key                             | `Run --help add --notify email to see the valid keys.` |
| Missing key                             | `Run --help add --notify email to see the required keys.` |
| Too many arguments                      | `Run --help add for the expected usage.`               |

`task_runner` declares no required option: the missing-option row comes
from an `export` command whose `--to` option is required.

Hints and error messages name an option by its flag as declared: the
long flag, else the short one (`-x` for an option without a long flag).
In the REPL, the same hint works as is, and `-h` can replace `--help`.

```text
tasks > add x --notify email
Error: Missing required parameter 'to' for option --notify (discriminant 'email')
  ℹ Run --help add --notify email to see the required keys.
```

---

## Custom formatters

A formatter implements `HelpFormatter`. Item help goes through
`format_item()`, which receives a `HelpTarget`:

| Variant                    | Item                          | Fields                                              |
|----------------------------|-------------------------------|-----------------------------------------------------|
| `HelpTarget::Argument`     | positional argument           | `command`, `argument`                               |
| `HelpTarget::Option`       | option of a command           | `command`, `option`                                 |
| `HelpTarget::GlobalOption` | global option                 | `command` (the one it was named in, if any), `option` |
| `HelpTarget::Discriminant` | discriminant                  | `command`, `option`, `discriminant`                 |
| `HelpTarget::Parameter`    | key of a discriminant         | `command`, `option`, `discriminant`, `parameter`    |

A target describes a place in the configuration, not what was typed: an
alias, a short flag and a long flag lead to the same target.

`format_item()` has a default body: it prints the help of the command
that declares the item, or the application help for a global option. A
formatter written before v0.11.0 keeps compiling and shows more than
asked, never less. `HelpTarget` is `#[non_exhaustive]`: a `match` on it
needs a wildcard arm, which can fall back on another formatter.

```rust
use dynamic_cli::config::schema::CommandsConfig;
use dynamic_cli::config::DirectiveDefinition;
use dynamic_cli::help::{DefaultHelpFormatter, HelpFormatter, HelpTarget};

/// One line for an option, the default rendering for everything else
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
            // `HelpTarget` is non-exhaustive: keep a wildcard arm.
            _ => self.0.format_item(config, target),
        }
    }
}
```

The formatter is supplied through the builder:

```rust
let app = CliBuilder::new()
    .config_file("commands.yaml")
    .help_formatter(Box::new(OneLineOptions(DefaultHelpFormatter::new())))
    // ...
    .build()?;
```

See the [`help` module](https://docs.rs/dynamic-cli/latest/dynamic_cli/help/)
on docs.rs for the full trait.
