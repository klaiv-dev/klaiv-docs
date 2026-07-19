<p align="center">
  <img src="assets/klaiv-mark-teal.svg" alt="Klaiv" width="30">
</p>

# Klaiv

Klaiv is a SysML and UML architecture modeling tool that stores your models as plain YAML in git, so your architecture is authored, diffed, and reviewed in the same pull-request workflow as the software it describes. Because the model lives in the repository next to the code, traceability between architecture and software is part of your normal change review, not stranded in a separate tool.

Available today as a VS Code extension.

**[Install for VS Code →](https://marketplace.visualstudio.com/items?itemName=Klaiv.klaiv-vscode)**  ·  [See a real model](https://github.com/klaiv-dev/autoware)

<p align="center">
  <img src="assets/Klaiv_Shot.png" alt="Klaiv in VS Code: the Autoware system decomposition diagram on the left, the YAML it is stored as on the right" width="900">
</p>
<p align="center"><sub>The model is the YAML on the right. The diagram on the left is just Klaiv's view of it.</sub></p>

## The problem

Many regulated fields require system and software development to follow defined processes, and to show evidence that those processes were actually followed. ASPICE, CMMI and ISO 26262 are the usual ones in automotive, and you see the same kind of thing in aviation (DO-178C) or medical devices (IEC 62304). These standards ask for traceability and consistency between the architecture and the implementation. That is the intent. In practice it usually goes differently. The software gets built first, and the architecture is written up afterwards to tick an audit box, not because it drove the design.

Part of that is organizational discipline, but a big part of it is just tooling. The system architect models in a tool that was never built to work with git. The software engineers already work in git, and they are not going to move into a tool that sits outside their version control, so they end up using something else, closer to the code. Now there are two tools and two silos that keep drifting apart, with no single source of truth between them.

Then the audit comes, and everyone spends their time making the two tools agree again. The reasoning gets reconstructed after the fact, and names and IDs get lined up between the tools so the thing looks traceable. The wasted time is not even the main issue. The real problem is that an architecture you rebuilt to pass an audit does not describe the system anymore, so the evidence you are presenting, and the safety argument built on top of it, is sitting on a document that is no longer true.

## Why I built this

I have spent more than a decade on the left side of the V in automotive, from system requirements and architecture down to software design, SYS.2 through SWE.3. I have written the architecture, owned the traceability, and sat in the audits. The problems on this page are not ones I read about. I lived them, on real programs.

I tried to fix them too, more than once, with what was available: scripts to keep two tools in sync, naming conventions to make them look like they agreed. None of it held, because none of it touched the root problem, that the model did not live where the code did. Klaiv starts from that root instead of patching around it.

## Root cause

The root cause is the format. These tools store the model in a way that was made for the tool, not for version control.

- **It is not human-readable.** XMI or a proprietary binary, so a reviewer cannot read a change, only the tool can open it.
- **The whole model is one file.** A single blob, so unrelated edits land in the same place and parallel work collides.
- **Layout and meaning are mixed together.** Move a box on a diagram and the file changes, so the diff is full of noise that has nothing to do with the design.
- **Merging is not native.** Because the file cannot be merged the way text is, working in parallel means locking a part of the model so only one person can edit it at a time, or paying for a separate add-on that bolts git on from the outside. Neither is the branch-and-merge you already have for code.

## How Klaiv solves it

Klaiv makes two basic decisions, and everything else follows from them.

**The model is stored as plain YAML.** No XMI, no proprietary binary, no database. SysML and UML elements, relationships, and diagrams are written to small YAML files, and every action in the GUI is a read or write on those files. That answers the first two root causes directly. The format is readable, so a reviewer can read a change instead of needing the tool to open it. And the model is split across many small files instead of one blob, so unrelated edits land in different places and parallel work stops colliding.

**Layout is stored separately from meaning.** In UML and SysML the meaning lives in the model, not in the picture. Where you put a box on the canvas, and its color and size, carry no meaning. The few things that look positional, like the order of messages in a sequence diagram or which swimlane an action sits in, are recorded as facts in the model, not read off coordinates. So Klaiv keeps the semantic model in one set of files and the diagram layout in another. Moving a box changes only the layout file, and the semantic diff stays clean.

Those two decisions are what put architecture changes inside normal git review:

- A diagram's YAML maps to what you see on the canvas, so a change in the file is a change you can recognize.
- Elements and relationships live in their own store. A diagram is a view into that model, not a separate copy of it.
- A semantic change shows up as a clean diff. Layout edits are still committed and still there when you care about them, a review comment or a merge, but they do not bury the change that matters.
- The model is plain text, so it merges like the rest of your code.

## What it unlocks

Because the model is plain text in git, it inherits everything git already gives your code: full history, branches, tags, and recovery of any past version. You can tag the architecture alongside a release, or check out exactly how it looked on the day of an audit.

On top of that, Klaiv adds what a closed-format tool cannot:

**Available today**

- **Validation in the editor.** Klaiv checks the model against a set of rules as you edit and flags problems with suggested fixes in place.
- **Visual merge.** When two branches change the same diagram and git cannot merge it, Klaiv shows both versions and lets you resolve the conflict on the canvas.
- **Your own types.** You can extend the metamodel with custom element, relationship, and diagram types in a profile file that travels with the repo, so the tool fits your domain without leaving the format.
- **Diagram diffs on pull requests.** When a PR changes diagrams, the Klaiv GitHub action posts a single comment linking the before and after of each one, so reviewers see what changed on the canvas, not just in the YAML. The rendered images live on a separate branch, so they never clutter your real history and the comment stays compact even when several diagrams change. It covers every diagram type. Setup is a workflow you add to your .github/workflows folder, and the [diagram-diff action repo](https://github.com/klaiv-dev/diagram-diff-action) has the full setup.

<p align="center">
  <img src="assets/pr-diagram-diff.png" alt="A diagram diff on a pull request, showing the system decomposition before and after the change" width="850">
</p>
<p align="center"><sub>What a reviewer sees on a pull request: the diagram before and after the change.</sub></p>

**Coming next**

On the way, at different stages from planned to built but not yet released.

- **A validation gate for CI.** The same checks Klaiv runs in the editor, available from the command line so a pull request can fail when the architecture is invalid or a reference does not resolve.
- **Bidirectional traceability.** The model and the code live in the same repository, so you can link an architecture element straight to the code that implements it and walk the trace either way, with no second tool to cross. Klaiv flags a link when it goes stale, so the trace does not drift out of date between audits.

## See it on a real project

[Autoware](https://github.com/klaiv-dev/autoware), the open-source autonomous-driving stack, modeled in Klaiv. This is a real, medium-sized system, not a toy example: over two dozen diagrams spanning UML, SysML, and a custom profile, exercising every diagram type Klaiv supports, with names, topics, and message types taken from the actual Autoware source.

Each diagram was built in its own pull request, so you can [browse them through their diagram-diff previews](https://github.com/klaiv-dev/autoware/pulls?q=is%3Apr) and see Klaiv's output without installing anything.

## Where Klaiv is now

Klaiv is in Preview and publicly available on the VS Code Marketplace. You can install it and model a real system today, in both UML and SysML, with validation, custom profiles, and visual merge.

It is pre-1.0 and under active development. File format and schema can still change. Some edges are still rough, and a few capabilities are built but not yet packaged for general use. It is solid enough to model real architecture, and early enough that your feedback shapes what GA becomes.

Your model itself is safe, because it is plain YAML in your own git repository, with stable identifiers and readable diffs, so what you produce is yours and stays readable whatever happens to the tool. Preview applies to the tooling, not to the durability of your data.

## Why this matters now

Architecture is intent, written down in a form you can check. As coding agents take on more of the implementation, that matters more, not less. In a regulated setting you cannot ship code from an agent you have no way to hold to account. A precise architecture is the yardstick you measure the generated code against: it says whether the agent built what was actually intended. That is what turns agent assistance into something you can audit, rather than a liability.

There is a format angle too. When an agent changes the architecture, the change is a YAML diff you review and approve like any other, so you see exactly what it did. A model behind a database or a binary leaves you nothing to inspect. Whether you can let AI near the model comes down to whether you can review what it does.

## Tenets

Tenets are the rules I use to choose between options when I design a feature for Klaiv. They are ordered on purpose: when two of them point in different directions, the one higher up wins. That ordering is the only reason the list is worth keeping. A tenet earns its place by naming what Klaiv is willing to give up, not just what it wants. So this is not a list of nice ideas. It is the test a new feature has to pass before it gets built.

1. **The Model Is The Asset:** The model is the thing you are building, and Klaiv is only how you build it. Your model stays as plain text you can read, diff, and recover, never a blob locked to one product, and its integrity comes before everything else, including a cleaner diff or a faster feature.

2. **Preserve User Intent:** Make the intended change and nothing more. Never rewrite what was not touched, never regenerate an identifier, never drop what the user chose to keep, and always produce the same output from the same input.

3. **Models Are Source Code:** Models are engineering artifacts, not drawings, and belong in the same workflow as the code they describe (branch, review, merge, history). If a choice makes the model harder to treat like source code, it is the wrong choice.

4. **Git Wins:** Git is where the model lives, not an export target, so every feature has to keep diffs meaningful, merges predictable, and history stable. When git-friendliness and tool convenience conflict, git wins, as long as the model itself is not put at risk.

5. **Human Readability:** A person should be able to read a model change in a pull request or a text editor and understand it, which is what makes review real instead of a rubber stamp. Readability earns its place by serving that review, and it comes before a more compact or convenient format.

6. **Fail Locally:** One broken element must not take down the whole model. Klaiv surfaces the problem, keeps the rest usable, and makes errors isolated, visible, and actionable.

7. **Reduce User Effort:** The user should reach the goal in the fewest steps and decisions, and every interaction has to earn its place. This ranks last on purpose, so convenience never overrides model integrity or git-nativity.

## Get started

1. Install Klaiv from the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=Klaiv.klaiv-vscode), or search "Klaiv" in the Extensions panel.
2. Open a folder and run **Klaiv: Initialize New Model** from the command palette (Ctrl+Shift+P).
3. Add an element, open a diagram, and you are modeling. The [getting started guide](docs/getting-started.md) walks through it step by step.

Want a worked example first? [Build your first model](tutorials/01-your-first-model.md) in a few minutes.

## Documentation

- [Status and roadmap (work in progress)](docs/status.md)
- [Getting started (work in progress)](docs/getting-started.md)
- [Examples](docs/examples.md)

## Tutorials

- [Tutorials index](tutorials/README.md)

## License

[Proprietary](LICENSE.md). Klaiv is not open source.
