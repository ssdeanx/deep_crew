# AGENTS.md

This file provides guidance to Verdent when working with code in this repository.

## Table of Contents

1. Commonly Used Commands
2. High-Level Architecture & Structure
3. Key Rules & Constraints
4. Development Hints

## Commands

- `crewai run` - Run the crew with default inputs (generates report.md)
- `crewai install` - Lock dependencies and install them
- `deep_crew` or `run_crew` - Alternative entry points to run the crew
- `train <iterations> <filename>` - Train the crew for a given number of iterations
- `test <iterations> <eval_llm>` - Test crew execution and return results
- `replay <task_id>` - Replay crew execution from a specific task
- `run_with_trigger '<json_payload>'` - Run crew with JSON trigger payload
- `uv` - Use uv to install.

## Architecture

### Major Subsystems & Responsibilities

- **DeepCrew Crew** (`src/deep_crew/crew.py`): Main orchestration class using crewAI framework
  - Defines agents (researcher, reporting_analyst)
  - Defines tasks (research_task, reporting_task)
  - Uses sequential process execution [inferred]
  
- **Agents** (configured via `src/deep_crew/config/agents.yaml`):
  - `researcher`: Senior Data Researcher - uncovers cutting-edge developments on given topics
  - `reporting_analyst`: Creates detailed reports from research findings
  
- **Tasks** (configured via `src/deep_crew/config/tasks.yaml`):
  - `research_task`: Conducts thorough research, outputs 10 bullet points
  - `reporting_task`: Expands research into full report sections, outputs to `report.md`

- **Tools** (`src/deep_crew/tools/`): Custom tool infrastructure using crewAI BaseTool
  - Template for creating custom tools with Pydantic schemas

- **Knowledge Base** (`knowledge/`): Static knowledge sources for crew context
  - Contains user preferences and domain knowledge [inferred]

### Key Data Flows

```mermaid
graph TD
    A[main.py] -->|kickoff with inputs| B[DeepCrew.crew]
    B --> C[researcher agent]
    C -->|research_task| D[Research Output]
    D --> E[reporting_analyst agent]
    E -->|reporting_task| F[report.md]
    G[config/agents.yaml] -.->|configures| B
    H[config/tasks.yaml] -.->|configures| B
    I[knowledge/] -.->|provides context| C
```

### External Dependencies

- **crewAI[tools]==1.7.2**: Core framework for multi-agent orchestration
- **Python >=3.10,<3.14**: Runtime requirement
- **UV**: Dependency management and package handling
- **OpenAI API**: Requires `OPENAI_API_KEY` in `.env` file

### Development Entry Points

- `src/deep_crew/main.py`: Main execution script with run/train/test/replay functions
- `src/deep_crew/crew.py`: Crew definition and agent/task orchestration
- `src/deep_crew/config/agents.yaml`: Agent configuration and prompts
- `src/deep_crew/config/tasks.yaml`: Task definitions and expected outputs

## Key Rules & Constraints

### Configuration Requirements

- **Environment**: Must set `OPENAI_API_KEY` in `.env` file before running
- **Python Version**: Strictly >=3.10,<3.14
- **Package Manager**: Use UV for dependency management (not pip directly for project deps)

### Agent Configuration

- Agents use role/goal/backstory pattern defined in YAML
- Topic interpolation via `{topic}` and `{current_year}` variables in config files
- Agents are verbose by default (verbose=True)

### Task Configuration

- Tasks must specify: description, expected_output, agent
- Tasks execute sequentially (Process.sequential)
- Final task output can be written to file (e.g., `output_file='report.md'`)
- Markdown output should not include code fences [```](inferred from tasks.yaml)

### Code Organization

- Custom tools must inherit from `BaseTool` and define `args_schema` with Pydantic
- Crew class must use `@CrewBase` decorator
- Use `@agent`, `@task`, and `@crew` decorators for automatic registration
- Main.py should remain minimal - don't add unnecessary logic there (per comment)

### Warnings & Filters

- SyntaxWarnings from pysbd module are suppressed [inferred]

## Development Hints

### Adding a New Agent

1. Add agent configuration to `src/deep_crew/config/agents.yaml` with role/goal/backstory
2. Create agent method in `DeepCrew` class with `@agent` decorator
3. Return `Agent(config=self.agents_config['agent_name'], verbose=True)`
4. Agent automatically added to `self.agents` list

### Adding a New Task

1. Add task configuration to `src/deep_crew/config/tasks.yaml` with description/expected_output/agent
2. Create task method in `DeepCrew` class with `@task` decorator
3. Return `Task(config=self.tasks_config['task_name'])`
4. Optionally add `output_file` parameter for file output
5. Task automatically added to `self.tasks` list

### Creating Custom Tools

1. Create new file in `src/deep_crew/tools/`
2. Define input schema class inheriting from `BaseModel`
3. Define tool class inheriting from `BaseTool`
4. Implement `_run()` method with tool logic
5. Assign to agent via `tools` parameter [inferred]

### Modifying Crew Inputs

- Default inputs in `main.py`: `topic` and `current_year`
- These interpolate into agent/task configurations via `{variable}` syntax
- For trigger-based execution, use JSON payload with `run_with_trigger()`

### Training & Testing

- Training requires: number of iterations and output filename
- Testing requires: number of iterations and eval_llm model name
- Replay requires: specific task_id from previous execution

### Output Files

- Default output: `report.md` in project root
- Change via `output_file` parameter in task definition
- Markdown format without code fences as per reporting task specification
