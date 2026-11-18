## Core Workflows

### 1. Importing a CAD File
1. Navigate to **Machines**
2. Click on **New machine**
3. Fillout the metadata and upload a 3D CAD file (currently `.stp` / `.step` format)
4. The system parses the CAD hierarchy into a single **Machine** anchored at the top-level overview assembly and persists its tree of assemblies and parts

<img alt="image" src="https://github.com/user-attachments/assets/7c53c9e1-c721-4c21-8f14-45f3d188f43f" />

*Note:* Working assemblies used solely for collision or function checks are automatically skipped during import to prevent duplicate branches.

### 2. Exploring the Machine Structure
1. Select an imported machine from the overview list to open the **Machine View**
2. Browse the hierarchical element tree
3. Select any element in the tree to inspect its metadata alongside the interactive 3D visualization

### 3. Tagging Assembly Groups _(not implemented yet)_
1. Select a module or assembly in the machine tree
2. Add or edit its **Function Tag**—a short label describing what the module does (e.g., gripper station, base frame)—to make functional units easier to identify

### 4. Capturing & Viewing Engineering Knowledge _(not implemented yet)_
1. Select the target element in the machine tree
2. Enter a free-text **Knowledge Item** documenting design decisions, constraints, specifications, or lessons learned, along with your **Author** name
3. Save the entry

*Note:* Knowledge items are **machine-scoped**—they apply specifically to the concrete machine where they were recorded, as the rationale for using a component can differ across projects

### 5. Search & AI Chat Assistant _(not implemented yet)_
* Future releases will enable searching across all machines, metadata, and knowledge items, as well as querying the knowledge base in natural language via an integrated open-source LLM chat assistant.