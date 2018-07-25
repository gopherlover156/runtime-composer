# runtime-composer

A system for orchestrating AI-driven processes, managing containerized execution environments, and composing dynamic visual outputs based on workflow instructions.

## Description

`runtime-composer` is a comprehensive framework designed to manage complex, multi-stage workflows that integrate large language model (LLM) driven decision-making with containerized execution and dynamic visual composition. It acts as an orchestrator, taking high-level workflow instructions, translating them into executable steps, managing the required execution environments (via containers), and synthesizing the final output (visuals) through a coordinated system.

The core functionality revolves around seamlessly bridging the gap between abstract workflow planning (AI prompting) and concrete system execution (containerized tasks and visual rendering).

## Features

*   **AI-Driven Orchestration:** Utilizes AI models (e.g., Anthropic provider) to interpret workflow goals and generate actionable execution plans.
*   **Containerized Execution:** Manages the lifecycle of processes within isolated containerized environments using tools like Podman and Docker handling.
*   **Dynamic Output Composition:** Enables the generation of dynamic visual outputs by composing frames based on the execution results and workflow instructions.
*   **Workflow Management:** Provides a structured system for defining, executing, and tracking complex, multi-step processes.
*   **Communication and Engagement:** Includes modules for routing external communication (webhook routing) and engaging external platforms (Mastodon auto-engage).
*   **Process Lifecycle Tracking:** Monitors and manages the state and execution history of all orchestrated tasks.
*   **Configuration Resolution:** Handles the resolution of system configurations necessary for accurate process execution.

## Architecture Overview

The system is composed of several interconnected modules designed to handle different facets of the orchestration pipeline:

*   **Orchestration Core (`orbit_engine.py`, `process_lifecycle.py`):** Manages the overall workflow flow and tracks the state of all running processes.
*   **AI Interface (`anthropic_provider.py`, `prompting_guide.py`):** Interfaces with AI models to receive instructions and generate planning directives.
*   **Execution Layer (`podman_launcher.py`, `docker_handler.py`):** Handles the spinning up, managing, and termination of containerized execution environments.
*   **Visual Layer (`frame_composer.py`, `xlib_screen_saver.py`):** Responsible for taking execution results and composing dynamic visual outputs.
*   **Communication Layer (`webhook_router.py`, `mastodon_auto_engage.py`):** Manages external communication channels and event routing.
*   **Configuration and Transformation (`config_resolver.py`, `transform.py`):** Ensures that necessary environment configurations are resolved and data is transformed correctly for execution.

## Setup

This repository is built primarily using Python and relies on a modular structure.

### Prerequisites

*   Python 3.x
*   Container runtime (e.g., Podman or Docker) installed and configured.

### Installation

1.  Clone the repository:
    ```bash
    git clone [repository-url]
    cd runtime-composer
    ```

2.  Install dependencies (typically via `pip install -r requirements.txt`, if a requirements file exists).

3.  Run the main orchestration script to begin a workflow:
    *(Specific execution commands depend on the setup defined in `runtime.py`)*
    ```bash
    python runtime.py [workflow_input]
    ```

## Development

For detailed guidance on workflow design and AI interaction, refer to the `prompting_guide.py` module. Unit and integration testing is handled by the dedicated test files, including `test_run_with_forward_env_multiple.py` and `test_build_resolved_env.py`.