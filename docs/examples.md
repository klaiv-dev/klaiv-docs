# Examples

## Autoware, modeled in Klaiv

[Autoware](https://github.com/klaiv-dev/autoware), the open-source autonomous-driving stack, modeled in Klaiv as a real, medium-sized project. The model is SysML and UML kept as plain YAML under `architecture/`, versioned in git, and reviewed as diagram diffs on pull requests.

It was built to run Klaiv against a large, real codebase rather than a toy example, so the names, topics, parameters, and message types are the real ones from the Autoware source. It spans over two dozen diagrams across context and requirements, system structure, software, behavior, deployment, and a custom ROS 2 profile, and it exercises every diagram type Klaiv supports.

### Three ways to engage it

- **Browse without installing.** Every diagram was built in its own pull request, and the diagram-diff action rendered each one. The [full diagram inventory in the demo README](https://github.com/klaiv-dev/autoware#whats-inside) links each diagram to the PR where you can see it rendered, no install required.
- **Open it in VS Code.** Clone [the repo](https://github.com/klaiv-dev/autoware), install the [Klaiv extension](https://marketplace.visualstudio.com/items?itemName=Klaiv.klaiv-vscode), and open the `architecture/` folder. It starts on the Model Overview diagram. Click a subsystem block to drill into its internal structure, edit on the canvas, and watch the YAML update underneath.
- **See the review workflow.** [Browse the modeling pull requests](https://github.com/klaiv-dev/autoware/pulls?q=is%3Apr) to see how each diagram landed as a reviewable change with a before-and-after diagram diff.

For the full write-up, the diagram list, and the repository layout, see the [demo README](https://github.com/klaiv-dev/autoware).
