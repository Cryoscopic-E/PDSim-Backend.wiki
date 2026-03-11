# PDSim Backend Wiki

Welcome to the **PDSim Backend** documentation. This server provides the logic layer for PDSim, using the [Unified Planning Library](https://github.com/aiplan4eu/unified-planning) to parse PDDL, generate plans, and communicate with the Unity frontend via ZeroMQ and Protobuf.

---

## 🚀 Getting Started

### 1. Using Docker (Recommended)

The easiest way to run the backend is using the pre-built image from **[Docker Hub](https://hub.docker.com/r/cryoscopice/pdsim-backend)**. This handles all planning engine dependencies (FastDownward, ENHSP, etc.) automatically.

#### Launch Interactive Mode

The interactive mode provides a tree-like file browser to select your domain, problem, and optional plan files. For a detailed guide on using the interface, see **[CLI Navigation](CLI-Navigation)**.

**Using Docker Compose:**

```bash
docker compose up
```

**Using Docker Run:**

```bash
docker run --rm -it --network host -v ./data:/data cryoscopice/pdsim-backend
```

Replace the data mount point with your folder containing the pddl or up files.

---

### 2. Using Pip (Local Installation)

If you prefer to run locally, ensure you have **Python 3.10+** installed.

#### Installation

```bash
pip install pdsim-backend
```

#### Usage

Once installed, you can launch the server directly using the `pdsim-server` command:

**Interactive Mode:**

```bash
pdsim-server
```

**Direct Launch:**

```bash
pdsim-server --domain ./examples/pddl/blocks/domain.pddl --problem ./examples/pddl/blocks/problem.pddl
```

---

## 🛠 Integration & Development

### Using UPF Scripts

You can run custom Python scripts that define problems using the Unified Planning Framework (UPF).

```python
from pdsim_unity import pdsim_upf

# Define your UP problem...
# problem = Problem('my_problem')
# ...

# This will launch the PDSim server and serve this problem object
pdsim_upf(problem, planner_name='fast-downward')
```

### Supported Planners

PDSim Backend supports a wide variety of planners via the UPF ecosystem:

- [FastDownward](https://github.com/aibasel/downward) (General PDDL)
- [ENHSP](https://github.com/aiplan4eu/up-enhsp) (Numeric Planning)
- [Tamer](https://github.com/aiplan4eu/up-tamer) (Temporal Planning)
- [Pyperplan](https://github.com/aiplan4eu/up-pyperplan) (Lightweight)

---

## 📦 Project Structure

The project is organized into modular components for high readability:

- `pdsim_unity.main`: CLI entry point and argument parsing.
- `pdsim_unity.interactive`: The main interactive UI loop.
- `pdsim_unity.ui`: Modular UI components (dashboard, file browser, inspector).
- `pdsim_unity.planning`: Core planning and problem preparation logic.
- `pdsim_unity.server`: ZMQ communication layer.
