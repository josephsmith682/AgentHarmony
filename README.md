# AgentHarmony

AgentHarmony is an advanced orchestration and testing framework designed for managing complex systems of autonomous agents, managing intricate flow workflows, and maintaining structured data lineage within complex AI systems. It provides the necessary tools to manage agent lifecycle, enable structured data tracking, and ensure robust testing and validation of multi-step AI operations.

## Features

AgentHarmony facilitates the complexity required in modern, multi-agent AI environments by providing integrated solutions for orchestration, memory management, lineage tracking, and validation.

*   **Autonomous Agent Management:** Functions including the definition, execution, memory management (`memory_system`), and self-assessment (`self_assessment_agent`) of autonomous agents.
*   **Workflow Orchestration:** Tools to manage complex flow processes and define conditional logic, ensuring reliable execution of multi-step workflows.
*   **Data Lineage Tracking:** Systematically tracks the flow of data and decisions throughout the agent workflow, providing clear lineage for auditing complex AI processes.
*   **Prompt and Logic Composition:** Utilities for composing structured prompts (`prompt_composer`), defining system directives, and managing internal reasoning based on observation feedback.
*   **Networking & External Services:** Interfaces for interacting with various external systems, including a core orchestration API and batch Large Language Model (LLM) server functionality.
*   **Structured Data Management:** Handles persistent storage, querying, and handling of structured results utilizing internal storage handlers and database methods.
*   **Comprehensive Testing Suite:** Extensive testing components are integrated across the system to ensure the reliability and correctness of agent states, decision services, security processes, and model outputs.

## Architecture Overview

AgentHarmony is structured to handle three core aspects of complex AI system management:

1.  **Core Orchestration (`src/core`):** This engine manages the core logic for agents, workflows, communication, and historical record keeping. Key components include memory systems, event bus mechanisms, data propagation (`propagation`), observation services, lineage tracking, and state history mechanisms.
2.  **Networking and Interaction (`src/network`):** This section handles the external interfacing aspects, providing modules for orchestration APIs, batch serving of LLMs, and specific hooks for prompt design and graph control.
3.  **Data Persistence and Utilities (`src/db` and `src/utils`):** This provides the infrastructure for data storage (DB integration, store handlers) and utility functions required for processing complex inputs (e.g., OCR batch processing).

## Setup Instructions

### Prerequisites

This project requires a working Python environment and access to necessary data persistence layers (e.g., database configuration, depending on actual setup requirements).

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/josephsmith682/AgentHarmony.git
    cd AgentHarmony
    ```

2.  **Install dependencies:**
    (Assuming standard Python dependency installation, typically via a `requirements.txt` if defined.)
    ```bash
    pip install -r requirements.txt
    ```

3.  **Configuration:**
    Configure API keys, database connections, and other system defaults using the configuration definition files found in `src/config_defaults.py`.

### Running Examples

Use the modules provided in `src/` to begin implementing agent workflows and connecting systems with predefined components such as the orchestrator API (`src/network/orchestration_api.py`) or the data processor (`src/core/data_processor.py`).