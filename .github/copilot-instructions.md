# DeepCrew Copilot Instructions

Follow these instruction files for detailed guidelines:

- [#file:instructions/crewai.instructions.md](instructions/crewai.instructions.md) - Comprehensive best practices for developing with the CrewAI library, covering code organization, performance, security, testing, and common pitfalls
- [#file:instructions/memory-bank.instructions.md](instructions/memory-bank.instructions.md) - Structure and usage of the Memory Bank for the project, including core files, workflows, and task management
- [#file:instructions/python.instructions.md](instructions/python.instructions.md) - Python coding conventions and guidelines, including style, documentation, and testing approaches
- [#file:instructions/update-docs-on-code-change.instructions.md](instructions/update-docs-on-code-change.instructions.md) - Rules for automatically updating README.md and documentation files when application code changes require documentation updates

## Lock and install the dependencies

Lock the dependencies and install them by using the CLI command:

Terminal
```bash
crewai install
```

If you have additional packages that you want to install, you can do so by running:

Terminal
```bash
uv add <package-name>
```

Run your crew

To run your crew, execute the following command in the root of your project:

Terminal

```bash
crewai run
```
