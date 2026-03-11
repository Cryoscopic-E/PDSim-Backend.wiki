# 🎮 Navigating the CLI

The PDSim CLI features a modern interactive interface powered by `rich` and `questionary`.

### The Control Plane

When the server starts, you will see the Control Plane dashboard showing the current status, address, and loaded problem.

<p align="center">
  <img src="./images/dashboard.png" alt="Main dashboard showing server status and active problem."/>
</p>

### Tree-based File Browser

Navigating your `/data` and `examples` folders is easy with our tree-like navigation.

1.  Select **Load PDDL Problem**.
2.  Navigate through folders using arrow keys.
3.  The browser remembers your last directory to speed up domain/problem/plan selection.

<p align="center">
  <img src="./images/file-browser.png" alt="Navigating through the /data directory to select PDDL files."/>
</p>

### Problem Inspector

You can inspect the state of the loaded problem, including objects, fluents, actions, and the generated plan before visualizing it in Unity.

<p align="center">
  <img src="./images/fluents-actions.png" alt="Viewing the fluents and action details in the inspector."/>
</p>
