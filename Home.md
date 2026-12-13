> Generated from [docs/README.md](https://github.com/trustmybot/tmb/blob/dev/docs/README.md). Edit it there: a change made on the wiki is overwritten.

# tmb docs

These pages are tmb's design and the ground truth it is built from. They hold the latest design only: when a decision changes, the page is rewritten in place.

```mermaid
flowchart LR
    I["Idea, from the Human"] --> D
    subgraph D["Design"]
        A["architecture/<br/>space: the parts and what each owns"]
        F["flows/<br/>time: the steps tmb takes"]
        A <--> F
    end
    P["prompt-engineering/<br/>rules for every prompt, role and skill"] --> B
    D --> B["Building tmb"]
    C["contributing/<br/>how work on this repo is done"] --> B
    B --> R["reference/<br/>what a user types"]
```

| Folder | Holds | Read it to |
|---|---|---|
| [architecture/](architecture) | The design in space: the parts, what each owns and how they connect | Learn what tmb is and why |
| [flows/](flows) | The design in time: every flow, step by step | Learn what happens when the Human asks for something |
| [prompt-engineering/](prompt-engineering) | The rules every prompt, role and skill follows | Write or change a prompt |
| [contributing/](contributing) | How work on this repo is done: labels, enums, releases | Contribute to tmb |
| [reference/](reference) | Install, setup, every command | Use tmb |
| [models/vocabulary.md](models-vocabulary) | One key per thing the docs name, with its former names; the doc review reads it at a task's close | Rename a thing: add the old name to the retired column in the same commit |

## Who reads these docs

| Reader | Reads | Why |
|---|---|---|
| People and agents developing tmb, in this repo | Every folder | To build tmb to its design |
| A user of tmb | [reference/](reference) only | To install and use tmb |
| A tmb agent at work in a user's project | Nothing here | These pages are not its guide and not its prompt |

- **The docs never ship.** No role prompt, skill, tool or message that tmb puts in a user's project reads, embeds or cites a page here. A rule an agent must follow is written into its prompt directly. [no-docs-citations.test.ts](https://github.com/trustmybot/tmb/blob/dev/tests/lint/no-docs-citations.test.ts) fails the build when shipped text cites or embeds a page here.
- **In this repo the docs are read as any project's design docs are.** An agent developing tmb reads them because tmb is the project it works on, not because tmb's prompts point to them.

## How a page is written

Every page follows [TEMPLATE.md](TEMPLATE).

## Where to start

1. [architecture/README.md](architecture), then [PRINCIPLES.md](architecture-PRINCIPLES): what tmb is.
2. [flows/FLOWS.md](flows-FLOWS): one chart per flow.
3. [ROLES.md](architecture-ROLES): who does what.

These four are the high-level pages the Human reviews. Every other page is the detail under them.

## When two things disagree

These docs are the ground truth: code, specs and issues follow them.

```mermaid
flowchart LR
    X["Two pages disagree, or code, a spec or an issue disagrees with a page"] --> Q["The question goes to the Human"]
    Q --> A["The Human answers"]
    A --> F["Both sides are changed to agree"]
```

- **No side wins by rank.** A high-level page does not overrule a detail page, and code does not overrule a page. A disagreement means one of them is wrong, and the Human says which.
- **Nothing is fixed silently.** Whoever finds the disagreement raises it before changing either side.
- **It ends aligned.** After the answer, every page, spec and piece of code that carried the old version is changed.
