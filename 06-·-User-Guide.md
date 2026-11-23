**Engineering Knowledge Advisor**

The Engineering Knowledge Advisor helps you explore existing machines and record the engineering knowledge behind their assemblies and parts. You can import a STEP model, inspect its structure and 3D representation, and attach knowledge to the relevant element.

The instructions below describe tasks, required information and expected results. **Machines** and **Settings** refer to functional areas of the application.

## Contents

- [1. Get started](#1-get-started)
- [2. Find or create a machine](#2-find-or-create-a-machine)
- [3. Import a CAD file](#3-import-a-cad-file)
- [4. Explore the machine and its parts](#4-explore-the-machine-and-its-parts)
- [5. Read and capture engineering knowledge](#5-read-and-capture-engineering-knowledge)
- [6. Edit or delete a machine](#6-edit-or-delete-a-machine)
- [7. Adjust your viewing preferences](#7-adjust-your-viewing-preferences)
- [8. Resolve common problems](#8-resolve-common-problems)

## 1. Get started

Open the application at the address provided by your team. For installation and local setup, see [Installation & Setup](https://github.com/amosproj/amos2026ws02-engineering-knowledge-advisor/wiki/03-%C2%B7-Installation-&-Setup).

To import a machine, prepare a STEP file with the extension `.step` or `.stp`. Use only data approved for the environment you are working in.

Three terms are used throughout this guide:

| Term | Meaning |
| --- | --- |
| Machine | The machine record you open, with its descriptive information and associated CAD model. |
| Element | A selected item in the machine structure, such as an assembly or part. An occurrence is a particular placement of an item within that machine. |
| Knowledge item | A written explanation linked to an element, for example a design decision, requirement or lesson learned. |

The main workflow is to find or create a machine, import its model if needed, select an element, inspect it, and read or add knowledge about it. If the machine is already available, you can start directly with inspection.

## 2. Find or create a machine

### Find an existing machine

1. Open the machine list.
2. Identify the machine by its name, identifier or customer. Use the list's search to narrow down the entries when needed.
3. Use the preview image alongside the entry to recognise the model visually. Check the descriptive information as well, since different machines can look similar.
4. Open the matching machine to inspect its structure and details.

**Preview images:** A preview is generated during STEP processing. If no preview is available, the list shows a placeholder. A missing preview does not by itself mean that the CAD import failed; check the import status and open the machine to determine what is available.

The list search helps you locate machine records. It is separate from AI-assisted search across engineering knowledge (not implemented yet).

### Create a machine

1. Start creating a machine from the machine list.
2. Enter a machine name. Add an identifier, customer and description where useful; these additional details are optional.
3. Attach a STEP file now, or leave the file empty and import it later.
4. Save the machine record.

**Expected result:** The machine appears in the list. If you attached a file, the upload starts. Without a file, the record is still available, but its imported assembly tree and 3D model are not yet available.

## 3. Import a CAD file

### Upload and process the model

1. Identify the correct machine record. If you attached a STEP file while creating it, continue with the upload already in progress.
2. For a machine without an imported file, start its CAD import and select a `.step` or `.stp` file.
3. Start the transfer and keep the application tab open until uploading has finished.
4. Follow the import status. Uploading transfers the file; processing prepares the machine structure and visualisation.
5. Once the import is ready, open the machine and inspect the assembly tree.

| Import state | What it means | What to do |
| --- | --- | --- |
| No CAD file | A machine record exists without an imported model. | Select a STEP file when you are ready to import it. |
| Uploading | The file is being transferred from your computer. | Keep the tab open until the transfer finishes. |
| Processing | The server is preparing the model and structure. | Wait, or return to the machine later. |
| Ready | Import processing has completed. | Open the machine and inspect the available structure and model. |
| Failed or interrupted | The upload or processing did not complete successfully. | Read the message, address the cause and retry the import for the same machine. |

### Cancel, leave or retry an import

- Cancelling during upload stops the transfer.
- Closing or reloading the application during upload can interrupt it. If interrupted, return to the existing machine and retry its upload.
- Once the upload has finished and processing has started, the server can complete the import even if you leave the page. Return to check the result.
- A failed preview generation does not make the whole import fail. A placeholder can remain even when other imported information is available.

Do not create another machine record merely to retry a failed upload.

## 4. Explore the machine and its parts

1. Open an imported machine from the machine list.
2. Browse the assembly tree, which represents the hierarchy imported from the STEP model. Expand assemblies to find their child assemblies and parts.
3. Select the element you want to inspect.
4. Review its available details, such as its name, identifier and dimensions, alongside the 3D view.
5. Check the selected element's position in the tree and its machine context before attaching knowledge.

Use the 3D view to rotate the model, move the view and zoom in or out. To inspect an element more closely, frame the selection, isolate it from the rest of the model, or temporarily hide surrounding elements. Exit isolation or restore visibility to return to the wider machine context. These viewing actions do not delete elements.

Mouse gestures depend on your navigation profile. Open the viewer settings to see the bindings for your selected profile rather than assuming the same mouse buttons apply to every profile.

If an element appears more than once, pay attention to the selected occurrence and its place in the tree. Similar geometry or names do not necessarily mean that the same engineering explanation applies in every location.

## 5. Read and capture engineering knowledge

### Read knowledge about a part or assembly

1. Open the relevant machine.
2. Select the part or assembly in the machine tree.
3. Review the knowledge associated with that selection, including its text and author.
4. If no knowledge is listed, you can add an entry for that element.

Knowledge adds context that the CAD geometry alone cannot explain: why a component was selected, which constraints mattered, or what was learned during operation.

### Add a knowledge item

1. Select the element the knowledge concerns. For a note about a particular part, select that part rather than a neighbouring assembly.
2. Check that you are in the correct machine and have selected the intended element.
3. Start a new knowledge entry for the selection.
4. Enter the knowledge text and your author name. Both are required.
5. Add any relevant supporting details offered by the form, such as reasoning, conditions or a reference. Complete any fields the form marks as required.
6. Save the entry and wait for the save result.
7. Review the saved item on the selected element. When you reopen that element, the item should still be linked to it.

**Illustrative example:** “These gripper jaws were chosen to avoid marking the workpiece surface. This applies to the coated variant; reassess the jaw material if the surface treatment changes.”

Write enough context for another engineer to understand the decision. State relevant conditions and uncertainty, and distinguish an observation from a recommendation. Optional templates can help structure an entry, but the essential task is to explain the knowledge and link it to the correct element.

**Machine context:** Do not assume a note automatically applies to an identical-looking part in another machine. Check the machine and selected element whenever you add or reuse knowledge.

### Edit an existing knowledge item

1. Select the element and open the knowledge item you want to change.
2. Update the relevant information.
3. Save and review the resulting entry.

Editing replaces the saved content. Revision history (not implemented yet) would retain earlier versions. If another person changed the item after you opened it, your outdated change is rejected rather than overwriting their work. Keep a copy of your intended changes, reopen the latest item, reconcile the differences and save again.

### Cancel an edit or delete knowledge

To abandon an unfinished entry or edit, cancel it and confirm discarding changes if prompted. Unsaved changes are not stored. If the application warns before reloading, remain on the page and save first if you want to keep your input.

To delete an item:

1. Open the knowledge attached to the correct element.
2. Select the item to remove and request deletion.
3. Check the confirmation and confirm only if it is the intended item.
4. Verify that it no longer appears in that element's knowledge list.

Cancelling the confirmation leaves the item unchanged. If deletion fails because the item was changed or already removed, reload the latest information before trying again.

## 6. Edit or delete a machine

To change descriptive information, locate the machine, open its editing action, update the relevant fields and save. Check the updated information afterwards. Editing the name or description does not modify the original CAD geometry.

To remove a machine, locate the correct record, request deletion and review the confirmation carefully. Confirm only if you intend to remove that machine; otherwise cancel. After successful deletion, the record no longer appears in the list. Treat deletion as permanent rather than as a temporary way to hide a machine.

If an operation fails, read the message and check the current state before repeating it.

## 7. Adjust your viewing preferences

Open **Settings** to adapt the application to the way you work:

- **Appearance:** Choose a light theme, a dark theme or your operating system's appearance.
- **Navigation profile:** Choose mouse bindings familiar from your CAD software and review the displayed controls. Some profiles require a three-button mouse.
- **Navigation:** Adjust rotation, pan and zoom speed, reverse zoom direction or enable zoom towards the cursor.
- **Orientation and selection:** Show the view cube, frame a selected part automatically, and choose how surrounding parts are displayed.

You can restore the default settings if needed. These preferences change how you view the application; they do not edit the machine's CAD model or knowledge.

## 8. Resolve common problems

| Problem | Suggested action |
| --- | --- |
| The machine does not appear in the list. | Clear or adjust the list search, check other result pages, and reload the list if necessary. |
| A machine has no preview image. | Check its import status. A placeholder is expected when a preview is unavailable; try opening the machine. |
| The file is rejected before upload. | Use a non-empty `.step` or `.stp` file and follow the displayed validation message. |
| The upload was interrupted. | Check your connection and retry the file upload for the existing machine. Keep the tab open during transfer. |
| The import is still processing. | Return later and check the status. Avoid starting a duplicate import while processing continues. |
| The assembly tree or 3D model cannot be displayed. | Check that import has finished, retry loading the view, and use any available tree or details. If the problem persists, report the machine and the displayed error. |
| An element seems to have disappeared from the 3D view. | Check whether it is hidden or outside the isolated selection, restore visibility and frame the model again. |
| Knowledge cannot be saved. | Complete required fields, follow the validation message and retry. Keep a copy of the text before leaving the editor. |
| Someone else changed a knowledge item. | Preserve your intended edits, reopen the latest item and reconcile the changes before saving. |
| Saved knowledge is not where you expected. | Reopen the same machine and element. Check that you selected the intended occurrence and that the save succeeded. |

For further terminology, see the [Glossary](https://github.com/amosproj/amos2026ws02-engineering-knowledge-advisor/wiki/07-%C2%B7-Glossary).

This edition covers machine management, STEP import, previews, model inspection, knowledge capture and viewing preferences. Assembly labeling (not implemented yet) and AI-assisted solution search (not implemented yet) are outside the scope of this guide.