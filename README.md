# SentinelPipeline

A comprehensive system for managing application pipelines, securing data flows, and coordinating agent-driven content generation and state orchestration.

SentinelPipeline provides a robust framework for complex workflow management, enabling users to secure data flows, orchestrate agent actions, parse content, and manage application processes through integrated pipelines. It combines core backend architecture with extensive testing and UI components to create a secure and manageable workspace.

## Features

*   **Pipeline Orchestration:** Manages end-to-end application pipelines using defined configurations (`spec_repository_port.json`) and core pipeline flow logic.
*   **Data Security:** Implements mechanisms for securing data flows, integrated with API handling and TLS server capabilities to ensure secure communication.
*   **Agent Coordination:** Designed for coordinating agent-driven tasks, utilizing a centralized plugin registry and action configuration consoles.
*   **Content & Format Handling:** Includes advanced modules for content generation and parsing, such as Markdown parser, and content integration utilities.
*   **Extensive Testing Suite:** Includes comprehensive unit and integration testing for various components, including security checks, data coercion, HTML analysis, and external import validations.
*   **Modular Design:** Structured using core components, utility functions, API handlers, and server infrastructure, ensuring a maintainable architecture.
*   **UI Components:** Offers modular UI elements for managing system states and configuration panels (e.g., `trievaluepanel.jsx`, `pipeline.jsx`).

## Installation

### Prerequisites

Requires a modern Node.js environment to run the core services and pipeline orchestration.

### Setup

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/jimmyf121/SentinelPipeline.git
    cd SentinelPipeline
    ```
2.  **Install Dependencies:**
    Refer to `package.json.json` for the exact dependencies required.
    ```bash
    npm install
    ```
3.  **System Configuration:**
    Configure initial parameters via provided JSON files, such as specifying service ports or vector operations:
    *   Edit `spec_repository_port.json`
    *   Review `vector_operations.json` for vector handling setups.

## Usage

SentinelPipeline is designed to be used as a powerful tool for orchestrating complex tasks.

### Starting the Server

The core of the system runs through the dedicated server setup module:

```bash
node root/server_setup.js
```

This script initializes the backend services, sets up the TLS server, and prepares the core system for pipeline execution.

### Agent Actions & Console

Access and visualize orchestrated agent actions through the generated front-end action console:

*   **Agent Action Console:** Access user-driven agent actions via `assets/agent_action_console.html`.

### Pipeline Flow Management

Pipelines are defined by connecting core data functions and execution modules:

1.  Load core operational data via `src/core/data.js`.
2.  Define pipeline sequence in `src/utils/pipeline.jsx`.
3.  Secure the data exchange using the `src/api/api_handler.js` and networking handlers in `src/network/tls_server.js`.
4.  Execute state orchestration, governed by data controls and error handling in `src/core/error_handler.js`.

### Development & Testing

The repository includes a dedicated suite to ensure reliability:

*   **Unit/Integration Testing:** Run testing scripts located under `src/tests/`, such as `security_check.js`, `yaml_manifests_test.js`, and `html_analyzer_test.js`, to validate component security and data integrity.
*   **Performance Benchmarking:** Use `src/tests/benchmark_script.js` to measure execution throughput.
*   **Code Import Validation:** Test data import methods, using `src/tests/import_from_claude_code_test.js` and related components for reliability.

## Architecture

The architecture is built around modularity, ensuring separation of concerns:

| Directory/Module | Responsibility |
| :--- | :--- |
| `src/core/` | Contains the essential logic: pipeline orchestration (`pipeline.jsx`), data management (`data.js`), plugin registry (`plugin_registry.js`), and error handling (`error_handler.js`). |
| `src/api/` | Handles all inbound/outbound communication and API interface management (`api_handler.js`). |
| `src/network/` | Manages secure communication layers, including the TLS server implementation (`tls_server.js`). |
| `src/utils/` | Provides reusable helper functions, including specialized data I/O examples (`data_io_example.js`), component streamable logic, and visual panel layout management. |
| `src/tests/` | Holds a comprehensive suite of internal tests dedicated to security auditing, functional correctness, and system performance validation. |