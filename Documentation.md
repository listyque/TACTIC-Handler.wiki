# TACTIC Handler documentation

GitHub Wiki: [English](https://github.com/listyque/TACTIC-Handler/wiki/Home) · [Русский](https://github.com/listyque/TACTIC-Handler/wiki/Home-ru).

Handler is the native desktop client. Its Python objects, GUI thread, local files,
check-in queue and DCC router are distinct from Stream's server runtime.

The product handbook covers setup, workflows, and operational notes.
[English](https://github.com/listyque/TACTIC-Handler/wiki/Handbook) · [Русский](https://github.com/listyque/TACTIC-Handler/wiki/Handbook-ru)

Windows Clean/Demo downloads and combined bundles:
[English](https://github.com/listyque/TACTIC-Handler/wiki/Windows) · [Русский](https://github.com/listyque/TACTIC-Handler/wiki/Windows-ru).

## Product presentations

- Visual presentation: [English](https://github.com/listyque/TACTIC-Handler/blob/modern-main/README.md) · [Русский](https://github.com/listyque/TACTIC-Handler/blob/modern-main/README.ru.md).
- Full product and workspace tour: [English](https://github.com/listyque/TACTIC-Handler/wiki/Tour-product-tour) · [Русский](https://github.com/listyque/TACTIC-Handler/wiki/Tour-product-tour-ru).
- Plugin examples — Batch Render and the restored VFX template: [English](https://github.com/listyque/TACTIC-Handler/wiki/Tour-plugins) · [Русский](https://github.com/listyque/TACTIC-Handler/wiki/Tour-plugins-ru).
- Maya plugin and studio shelves: [English](https://github.com/listyque/TACTIC-Handler/wiki/Tour-maya) · [Русский](https://github.com/listyque/TACTIC-Handler/wiki/Tour-maya-ru).
- Built-in project assistant: [English](https://github.com/listyque/TACTIC-Handler/wiki/Tour-assistant) · [Русский](https://github.com/listyque/TACTIC-Handler/wiki/Tour-assistant-ru).
- Custom dashboards: [English](https://github.com/listyque/TACTIC-Handler/wiki/Tour-dashboards) · [Русский](https://github.com/listyque/TACTIC-Handler/wiki/Tour-dashboards-ru).
- Built-in Help: [English](https://github.com/listyque/TACTIC-Handler/wiki/Tour-help) · [Русский](https://github.com/listyque/TACTIC-Handler/wiki/Tour-help-ru).
- Project Knowledge Base: [English](https://github.com/listyque/TACTIC-Handler/wiki/Tour-knowledge-base) · [Русский](https://github.com/listyque/TACTIC-Handler/wiki/Tour-knowledge-base-ru).

## Client APIs and execution

- [Unified Handler API](https://github.com/listyque/TACTIC-Handler/wiki/Handler-Python-API): client objects, background operations and UI commands.
- [Handler Server](https://github.com/listyque/TACTIC-Handler/wiki/Handler-Server) and [thin-client protocol](https://github.com/listyque/TACTIC-Handler/wiki/Thin-client-protocol).
- [DCC API](https://github.com/listyque/TACTIC-Handler/wiki/DCC-API): selected native clients and their execution ownership.
- [Cache and invalidation](https://github.com/listyque/TACTIC-Handler/blob/modern-main/docs/cache_invalidation_policy.md).
- Product guides: [Script Editor](https://github.com/listyque/TACTIC-Handler/wiki/Help-script_editor),
  [triggers](https://github.com/listyque/TACTIC-Handler/wiki/Help-script_triggers), [shelf](https://github.com/listyque/TACTIC-Handler/wiki/Help-script_shelf).

## Architecture and current contracts

- [Application architecture](https://github.com/listyque/TACTIC-Handler/wiki/Architecture) and [UI behavior](https://github.com/listyque/TACTIC-Handler/blob/modern-main/docs/application_ui_explained.md).
- [Component policy](https://github.com/listyque/TACTIC-Handler/blob/modern-main/docs/ui_component_policy.md), [component map](https://github.com/listyque/TACTIC-Handler/blob/modern-main/docs/ui_component_map.md),
  [user UI contract](https://github.com/listyque/TACTIC-Handler/blob/modern-main/docs/user_ui_contract.md), [popups](https://github.com/listyque/TACTIC-Handler/blob/modern-main/docs/popup_architecture.md), [localization](https://github.com/listyque/TACTIC-Handler/blob/modern-main/docs/qml_localization.md).
- [Search](https://github.com/listyque/TACTIC-Handler/blob/modern-main/docs/search_architecture.md), [tasks](https://github.com/listyque/TACTIC-Handler/wiki/Task-Manager-contract), [work hours and costs](https://github.com/listyque/TACTIC-Handler/wiki/Work-hours).
- [Communication](https://github.com/listyque/TACTIC-Handler/blob/modern-main/docs/communication_and_feed_contract.md), [Knowledge Base](https://github.com/listyque/TACTIC-Handler/wiki/Knowledge-Base-contract),
  [Administration](https://github.com/listyque/TACTIC-Handler/wiki/Administration).
- [QML performance](https://github.com/listyque/TACTIC-Handler/blob/modern-main/docs/qml_performance.md) and [performance ownership rules](https://github.com/listyque/TACTIC-Handler/blob/modern-main/docs/ui_performance_rules.md).
- [Feature contracts](https://github.com/listyque/TACTIC-Handler/tree/modern-main/docs/qml_ui_contracts) and [shared Frame contracts](https://github.com/listyque/TACTIC-Handler/wiki/Frame).

## Server references: a different owner

- [Original TACTIC database](https://github.com/listyque/TACTIC-Handler/blob/modern-main/docs/tactic_database/README.md) documents server tables;
  it does not describe Handler's in-memory Python objects.
- [TACTIC compatibility](https://github.com/listyque/TACTIC-Handler/wiki/TACTIC-compatibility) records native client interpretation.
- Stream server APIs, structures, web Help and administrator instructions are owned
  by the separate TS repository. In a paired checkout use its
  [documentation index](https://github.com/listyque/TACTIC-Stream/wiki/Documentation).

## Verification and delivery

- [Testing strategy](https://github.com/listyque/TACTIC-Handler/wiki/Testing), [vertical workflows](https://github.com/listyque/TACTIC-Handler/blob/modern-main/docs/vertical_stabilization.md),
  [isolated test project](https://github.com/listyque/TACTIC-Handler/blob/modern-main/docs/tactic_test_project.md).
- [Release readiness](https://github.com/listyque/TACTIC-Handler/wiki/Release-readiness), [acceptance checklist](https://github.com/listyque/TACTIC-Handler/wiki/Release-acceptance).
- File project delivery: [English](https://github.com/listyque/TACTIC-Handler/wiki/File-projects) / [Russian](https://github.com/listyque/TACTIC-Handler/wiki/File-projects-ru).

## File ownership

`thlib` owns the native client; `tactic_handler_api` its public facade;
`handler_server` the local router; `tactic_handler_dcc` native connectors;
`side_tools` reusable installed tools; `tests` and `scripts` verification and tooling.
Product Help remains in `thlib/ui/help_articles` with its EN/RU pairs and viewer.
Do not duplicate that manual in this directory.

Keep maintained engineering documents in English and link new material from this
index or the relevant domain index. Use AGENTS for engineering rules. Backlogs,
handoffs, dated measurements and obsolete plans belong in the workspace's local
`agent-work/` archive, outside Git and release bundles. Settings, scripts written by
users, logs, update payloads and caches are local state, not discarded application source.
