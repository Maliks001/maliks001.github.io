# Deedwork skills (for AI coding tools)

Instructions for writing code on the Deedwork framework (.NET 10). Claude Code loads them as the `deedwork` plugin
([setup](https://deedwork.github.io/reference#ai-tools)). Other tools: link this file from your project's `AGENTS.md`, either the online copy
(https://github.com/deedwork/deedwork.github.io/blob/main/ai/deedwork/AGENTS.md) or a copy of this folder inside your project, and open the
skill that matches the task before writing code. The skill links below are relative, so they work in both.

| When | Read |
|---|---|
| Adding or changing a command, query, rule, event or handler (a vertical slice) | [deedwork-feature](skills/deedwork-feature/SKILL.md) |
| Screens: entity pages, actions, create buttons, forms, pickers, tasks, edit forms, views, user flows | [deedwork-screens](skills/deedwork-screens/SKILL.md) |
| Between modules or with external systems: published events, notices, subscribers, host wiring, webhooks | [deedwork-messaging](skills/deedwork-messaging/SKILL.md) |
| Many events, slow or data-sized work, work at a later time, importing a list: follow-up work, timed work, batches | [deedwork-long-work](skills/deedwork-long-work/SKILL.md) |
| Ids, entities, the module's context, seed data, indexes, migrations, "the database generates no value" | [deedwork-data](skills/deedwork-data/SKILL.md) |
| Caching a query's result: `[Cached]`, `VaryBy`, personalizers, Redis | [deedwork-caching](skills/deedwork-caching/SKILL.md) |
| Writing tests: rules, through the gate, follow-ups, messaging, time, screens, schema; scenarios (the book's verified examples, DW064-DW066) | [deedwork-testing](skills/deedwork-testing/SKILL.md) |
| A `DWxxx` build diagnostic or a Deedwork startup exception | [deedwork-diagnostics](skills/deedwork-diagnostics/SKILL.md) |
| What the project contains (commands, events, reads, modules): the project model / catalog; the application's book (`/_deedwork/book`: chapters, processes, who can do what, verified examples) | [deedwork-model](skills/deedwork-model/SKILL.md) |

Always: write data only through events of a command, keep rules pure and named, ask authorization only in the gate (`IApp`), let the app (not
the database) generate every value, and fix diagnostics instead of suppressing them.
