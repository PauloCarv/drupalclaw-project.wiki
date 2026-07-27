# DrupalClaw Wiki

DrupalClaw is an AI-powered, self-hosted Drupal development workspace. The agent understands your project structure, runs Drupal commands, manages your Docker stack, and can scaffold modules or import databases — all from a chat interface.

## Skills Reference

Skills are commands you type in the chat, prefixed with `/`. The agent executes them step-by-step using bash and its own reasoning.

| Skill | Description |
|---|---|
| [drupal-init](drupal-init) | Initialize a project — new via Composer or clone from Git, with optional DB/files import |
| [drupal-serve](drupal-serve) | Start the Drupal dev stack (nginx + PHP-FPM + database) |
| [drupal-stack](drupal-stack) | Manage the Docker stack lifecycle (start, stop, restart, destroy) |
| [drupal-cr](drupal-cr) | Rebuild Drupal caches |
| [drupal-status](drupal-status) | Full Drupal project status report |
| [drupal-module](drupal-module) | Scaffold a new custom module with boilerplate structure |
| [drupal-install](drupal-install) | Install a contrib module via Composer and enable it |
| [drupal-analyze](drupal-analyze) | Static analysis with PHPStan + PHPCS |
| [drupal-fix](drupal-fix) | Auto-fix coding standard issues with PHPCBF |
| [drupal-db-export](drupal-db-export) | Export the database to a SQL dump |
| [drupal-db-import](drupal-db-import) | Import a SQL dump into the database |
| [drupal-db-query](drupal-db-query) | Run a SQL query via Drush |
| [drupal-logs](drupal-logs) | Show recent Drupal watchdog logs |
| [drupal-debug](drupal-debug) | Diagnose errors — watchdog, PHP errors, config issues |
| [drupal-perf](drupal-perf) | Analyse performance — caches, slow queries, bottlenecks |
| [drupal-plan-run](drupal-plan-run) | Execute a plan step by step, updating checkboxes as each step completes |
| [drupal-plan-validate](drupal-plan-validate) | Run the verification checks of a plan and update its status |

## Marketplace

The Marketplace tab lets you browse and install skills from any external catalog without leaving the workspace.

- [Marketplace](Marketplace) — browsing catalogs, installing skills, catalog format reference

## Writing Skills

- [Creating a Custom Skill](Creating-a-Custom-Skill) — step-by-step guide to writing a new SKILL.md
- [Skill Conventions](Skill-Conventions) — naming, output patterns, Docker awareness rules

## Project Links

- [GitHub Repository](https://github.com/PauloCarv/drupalclaw-project)
- [Releases](https://github.com/PauloCarv/drupalclaw-project/releases)
