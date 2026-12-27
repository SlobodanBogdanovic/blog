# Blog

Jekyll blog by Slobodan Bogdanović about software quality, test automation, and agile delivery. Published at [slobodanbogdanovic.com](https://slobodanbogdanovic.com).

A change is one GitHub issue. It becomes one spec, one branch, and one pull request. The human merges.

## How a ticket starts

Open an issue. Comment the single word `agent`. Do not also write `@cursor` in that comment.

Cursor Automation **Site ticket** listens for that comment. It continues only when the author is `OWNER`, `MEMBER`, or `COLLABORATOR`, then follows [`.cursor/commands/ticket.md`](.cursor/commands/ticket.md). `/ticket` and `/post` run the same command.

```mermaid
flowchart LR
  issue[GitHub issue]
  comment["Comment: agent"]
  auto["Cursor Automation: Site ticket"]
  ticket["ticket.md"]
  issue --> comment --> auto --> ticket
```

## Subagent pipeline

The main agent orchestrates. Roles live in [`.cursor/agents/`](.cursor/agents/). Each role writes its part and stops.

```mermaid
flowchart TD
  spec["role-spec writes specs/NNN-slug.md"]
  review["role-review writes Review"]
  impl["role-write and/or role-frontend"]
  test["role-test writes Test"]
  pr["Orchestrator opens pull request"]
  spec --> review
  review -->|"NEEDS CHANGES, once"| spec
  review -->|APPROVE| impl
  impl --> test
  test --> pr
```

`role-review` runs at most twice. `role-test` may repair once, then test once more.

## Markdown inputs

Every role reads [`AGENTS.md`](AGENTS.md) and the spec. `role-spec` also copies [`specs/_template.md`](specs/_template.md).

```mermaid
flowchart LR
  spec[role-spec]
  review[role-review]
  write[role-write]
  front[role-frontend]
  test[role-test]
  spec --> specIn["blog-conventions, site-conventions, blog-writing-guide for a post, frontend-design for a design change"]
  review --> reviewIn["blog-conventions, site-conventions, blog-writing-guide for a post, revision-protocol, fact-checking, source-hygiene"]
  write --> writeIn["blog-conventions, blog-writing-guide, source-hygiene"]
  front --> frontIn["site-conventions, frontend-design for a design change"]
  test --> testIn["blog-conventions, site-verification"]
```

| Role | Reads |
| --- | --- |
| Orchestrator | [`ticket.md`](.cursor/commands/ticket.md), [`AGENTS.md`](AGENTS.md) |
| `role-spec` | [`blog-conventions`](.cursor/skills/blog-conventions/SKILL.md), [`site-conventions`](.cursor/skills/site-conventions/SKILL.md), [`blog-writing-guide`](.cursor/skills/blog-writing-guide/SKILL.md) for a post, [`frontend-design`](.cursor/skills/frontend-design/SKILL.md) for a design change, [`specs/_template.md`](specs/_template.md) |
| `role-review` | the same conventions and writing guide, plus [`revision-protocol.md`](.cursor/skills/editorial-methodology/references/revision-protocol.md), [`fact-checking.md`](.cursor/skills/editorial-methodology/references/fact-checking.md), [`source-hygiene.md`](.cursor/skills/editorial-methodology/references/source-hygiene.md) |
| `role-write` | `blog-conventions`, `blog-writing-guide`, `source-hygiene.md`, the spec |
| `role-frontend` | `site-conventions`, `frontend-design` for a design change, the spec |
| `role-test` | `blog-conventions`, [`site-verification`](.cursor/skills/site-verification/SKILL.md), the spec |

One issue, one spec, one pull request. The agent does not merge. Full steps: [`docs/agent-workflow.md`](docs/agent-workflow.md).
