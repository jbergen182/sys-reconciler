# sys-reconciler

A unified framework for monitoring system health, automating resource provisioning, and reconciling deployment states.

sys-reconciler serves as a comprehensive engine designed to manage the lifecycle, health, and persistent state of deployed systems. It unifies data acquisition from remote sources, provides automated resource provisioning, monitors critical operational metrics, and orchestrates corrective actions necessary to align the current system state with the desired configuration.

## ✨ Features

- **System Health Monitoring:** Continuously monitors system health metrics and configurations, enabling real-time assessment of operational status.
- **Automated Provisioning:** Automates the provisioning of necessary resources across various environments using custom provisioning logic.
- **State Reconciliation:** Features a core reconciliation engine that actively compares deployed states against desired states, identifying drift and managing necessary corrective actions.
- **Remote Orchestration:** Utilizes remote communication protocols (e.g., SSH) and flexible mechanisms to manage systems remotely.
- **Reporting and Logging:** Provides advanced reporting capabilities including drift reports and detailed historical logging to aid debugging and governance.
- **API Interfaces:** Exposes robust internal and external APIs for integration, including user interface embedding, database interaction, and notification services.
- **Agent/Daemon Support:** Designed to function effectively as a monitoring agent interacting with operational infrastructure.

## 🏗️ Architecture and Core Concepts

`sys-reconciler` is built upon a modular design, separating core logic, data handling, networking, and utility functions.

### Core Modules

**Reconciliation Engine (`reconciler.go`, `engine_logic.go`)**
This is the heart of the system, responsible for analyzing the current state of the environment against the stored desired state. It calculates the differences (drift) and coordinates the provisioning or remediation workflow to bring the system into compliance.

**Provisioning Service (`provision.go`)**
Handles the mechanics of resource management, allowing the framework to automatically deploy, modify, or tear down resources as defined by the synchronization logic.

**Monitoring & Alerting (`alert_handler.go`, `logs_handler.go`)**
Manages the process of collecting, processing, and alerting based on system health data gathered from various endpoints.

**Data Persistence (`server_data.go`, `dml_update.go`)**
Utilizes stored data points, checkpoint sampling, and subscription patterns to maintain a historical record of system states and deployment configurations.

### Data Flow

1.  **Acquisition:** Data is gathered from remote systems via network channels (e.g., SSH, cron providers) and agents.
2.  **Processing:** Collected data is handled through streams and utilities for format conversion (using `output_renderer`, `style_handler`).
3.  **Comparison (Reconciliation):** The acquired live state is compared against the persisted system data (`server_data.go`).
4.  **Action:** If drift is detected, the `engine_logic` triggers the provisioning service to perform necessary updates.
5.  **Notification:** Health status and drift reports are channeled through various external interfaces (e.g., Telegram bots, UI embedding).

## 🛠️ Setup Instructions

To set up and build `sys-reconciler` locally, follow these steps:

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/jbergen182/sys-reconciler.git
    cd sys-reconciler
    ```

2.  **Dependency Installation:**
    Install required Go modules using the provided go version specified in `src/go_mod.go`.
    ```bash
    go mod tidy
    ```

3.  **Build the Application:**
    Compile the main application executables and library.
    ```bash
    go build ./cmd  # Assuming main entry points are defined
    ```

4.  **Testing:**
    Run the comprehensive suite of automated tests to ensure framework correctness and stability.
    ```bash
    go test ./tests/...
    ```

5.  **Operation:**
    Start the primary reconciliation service and configure system endpoints via related utility files. Consult the setup information in relevant utility files (e.g., `install_command.go`, `caller_info.go`).