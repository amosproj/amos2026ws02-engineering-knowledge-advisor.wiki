### Overview: End-to-End User Flow

The diagram below illustrates the full user journey across managing machines, importing CAD files, and capturing engineering knowledge.

<img width="1600" alt="image" src="https://github.com/user-attachments/assets/69767161-ac8a-44b3-b008-fd8ee63c8f44" />

### Managing Machines & Importing CAD Files

Navigate to **Machines** to view existing entries, create new machines, or upload 3D CAD files.

#### Creating a Machine & Importing a CAD File
1. Navigate to **Machines** and click **New machine**
2. Fill out the metadata and optionally attach a 3D CAD file (`.stp` / `.step` format)—or save the machine first and upload the CAD file later
3. Wait for the import to complete, or retry the upload if an error occurs
4. Once ready, the system parses the CAD hierarchy into a single **Machine** anchored at the top-level overview assembly and persists its tree of assemblies and parts

<img alt="image" src="https://github.com/user-attachments/assets/7c53c9e1-c721-4c21-8f14-45f3d188f43f" />

*Notes:*
* Working assemblies used solely for collision or function checks are automatically skipped during import to prevent duplicate branches.
* **Cancelling vs. leaving:** Cancelling *during* the upload aborts the transfer. Navigating away *after* the upload finishes (while processing) stops live tracking in the browser, but the server completes the import in the background.

#### Editing & Deleting a Machine
* **Edit:** Open an existing machine to update its metadata and save your changes.
* **Delete:** Select **Delete** and confirm the prompt to permanently remove the machine record.

---

### Exploring the Machine Structure
1. Select an imported machine from the overview list to open the **Machine View**
2. Browse the hierarchical element tree
3. Select any element (assembly group or part) in the tree to inspect its metadata alongside the interactive 3D visualization

---

### Tagging Assembly Groups _(not implemented yet)_
1. Select a module or assembly in the machine tree
2. Add or edit its **Function Tag**—a short label describing what the module does (e.g., gripper station, base frame)—to make functional units easier to identify

---

### Capturing, Editing & Deleting Engineering Knowledge _(not implemented yet)_

#### Adding or Editing a Knowledge Item
1. Select the target element (machine, assembly group, or instance) in the machine tree
2. For a new entry, choose its **type** and **scope**; for an existing entry, open it and select **Edit**
3. Enter or update the **Knowledge Item** (design decisions, constraints, specifications, or lessons learned) along with your **Author** name
4. Click **Save** and review the saved entry (or cancel at any time to discard unsaved changes)

*Notes:*
* **Scope:** Knowledge items are **machine-scoped**—they apply specifically to the concrete machine where they were recorded, as the rationale for using a component can differ across projects.
* **Save conflicts:** If an entry was modified concurrently or fails validation, you remain in the editor to reconcile and re-save your draft without losing your input.

#### Deleting a Knowledge Item
1. Open an existing **Knowledge Item** and select **Delete**
2. Confirm the deletion prompt *(if the entry was already deleted or updated by another user, you will receive an error notice to refresh)*

---

### Search & AI Chat Assistant _(not implemented yet)_
Future releases will enable searching across all machines, metadata, and knowledge items, as well as querying the knowledge base in natural language via an integrated open-source LLM chat assistant.