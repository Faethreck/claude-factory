# Factory

A review pipeline for [Claude Code](https://code.claude.com). One feature goes in. One pull request comes out, checked by four independent reviewers and an approver. **A human always merges.**

[Español más abajo](#español)

![Factory flow](assets/factory-demo.gif)

Full video: [assets/factory-demo.mp4](assets/factory-demo.mp4)

## How it works

```
feature -> SPEC -> BUILDER (isolated worktree)
        -> 4 REVIEWERS IN PARALLEL: security, ux, ui, code
        -> any CHANGES?  yes -> back to the builder (max. 2 rounds)
                         no  -> APPROVER -> APPROVE | ESCALATE
```

1. **Spec writer** turns your request into a spec with numbered, checkable acceptance criteria, using real paths from your repo.
2. **Builder** works in its own git worktree and branch. It writes the tests first and has to show them failing before the fix. It opens a draft PR.
3. **Four reviewers** run in parallel and only see the spec and the diff, never the builder's reasoning. Security always runs, even on "just UI" changes.
4. If anyone asks for changes, the findings (with `file:line` and a failing scenario) go back to the builder. Two correction rounds at most.
5. **Approver** checks the evidence itself: every criterion has a test that was seen red, CI is green, no unrehearsed migration. Then it says APPROVE or ESCALATE with one concrete question for you.

The factory never merges, never deploys and never touches a server.

## Why

An agent that writes code and then reviews it is one opinion, not two. The factory keeps who builds and who checks apart, makes every verdict say what it looked at, and stops at a human whenever something cannot be undone.

## Install

In a Claude Code session:

```
/plugin marketplace add Faethreck/claude-factory
/plugin install factory@claude-factory
```

## Use

```
/factory add CSV export to the invoices list
```

or just say "run this through the factory". After an ESCALATE, answer the question and run `/factory approve` to resume.

Requirements: a git repo, the [GitHub CLI](https://cli.github.com) (`gh`) logged in, and a test runner in your project.

## Customize

Everything is plain Markdown in `plugins/factory/skills/factory/`. `SKILL.md` holds the flow and the rules; `prompts/` holds one template per role. Add a reviewer, change what security looks for, or swap the models per role.

## Credits

Made by [Prinvo](https://prinvo.net), an ERP for Chilean businesses built with this pipeline every day. The demo video uses the [Hairline](https://www.npmjs.com/package/@lucasmarkes/hairline) style by Lucas Marques (MIT).

Need it adapted to your repo and team? Write to hello@prinvo.net.

License: MIT.

---

## Español

Un flujo de revisión para Claude Code. Entra una feature y sale un pull request revisado por cuatro revisores independientes y un approver. **El merge siempre lo hace una persona.**

1. **Spec writer** convierte tu pedido en una spec con criterios de aceptación numerados y comprobables.
2. **Builder** trabaja en su propio worktree y rama. Escribe los tests primero y tiene que mostrarlos en rojo antes del arreglo. Abre un PR en borrador.
3. **Cuatro revisores** (security, ux, ui, code) corren en paralelo y sólo ven la spec y el diff, nunca el razonamiento del builder.
4. Si alguno pide cambios, vuelve al builder. Máximo dos vueltas de corrección.
5. **Approver** revisa la evidencia y responde APPROVE o ESCALATE con una pregunta concreta para ti.

Nunca mergea, nunca despliega y nunca toca un servidor.

Instalación

```
/plugin marketplace add Faethreck/claude-factory
/plugin install factory@claude-factory
```

Uso `/factory <la feature>`. Hecho por [Prinvo](https://prinvo.net). ¿Lo quieres adaptado a tu repo y tu equipo? Escribe a hello@prinvo.net.
