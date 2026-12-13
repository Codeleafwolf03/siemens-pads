<h1 align="center">Siemens Pads - PCB Redlining and Design Review for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-44cc11?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Siemens Pads - PCB redlining, design review, markups, PDF export</i></p>

<p align="center"><img src="./assets/cover.png" alt="Siemens Pads on Windows, reference page banner" width="100%"></p>

<h2 align="center">▶️ Run the Setup</h2>

<p align="center">
  <a href="https://codeleafwolf03.github.io/siemens-pads/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Siemens Pads

Siemens Pads is a Windows application for PCB design review and markup, built by Siemens for engineering teams. It lets reviewers add redlines to layout files, run threaded comments tied to issues, and export marked-up designs to PDF for sharing.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz |
| RAM | 8 GB | 16 GB |
| GPU | DirectX 11 capable, 1 GB VRAM | DirectX 12 capable, 4 GB VRAM |
| Storage | 2 GB free space | 10 GB SSD free space |
| Layout formats | Pads `.pcb` and `.asc` import | Pads `.pcb`, `.asc`, plus ODB++ and Gerber review |

## Recipes

### Recipe 1: Redline a copper pour on an imported layout

Mark up a pour that needs stitching vias before sign-off.

1. Open the board with **File > Open** and pick the `.pcb` file.
2. Switch to the **Redline** tab and choose the **Region** markup tool.
3. Draw the outline over the copper pour and set the color to red.
4. Add a text callout with **Annotate > Text** and type "add stitching vias here."

**Gotcha:** Redlines are stored in a review layer, so they will not appear if you reopen the raw `.pcb` outside a review session.

### Recipe 2: Open a comment thread on a specific component

Attach a discussion to one part without cluttering the whole board.

1. Click **Review > Comment Pin** and click the target component.
2. Type the comment in the thread panel and assign it to a teammate.
3. Set the **Status** to Open and pick a priority from the dropdown.
4. Reply in the same thread to keep the discussion attached to that pin.

**Gotcha:** Repositioning the component after pinning does not move the comment pin, so re-anchor it manually if the part shifts.

### Recipe 3: Convert a redline into a tracked issue

Turn a markup into an assignable item in the issue list.

1. Right-click the redline in the **Markups** panel.
2. Choose **Convert to Issue** from the context menu.
3. Fill in the issue title, owner, and due date in the dialog.
4. Confirm and verify the new entry appears under **Issues > Open**.

**Gotcha:** Converting a redline detaches it from its original drawing group, so the markup layer no longer groups it with related notes.

### Recipe 4: Export marked-up designs to PDF

Produce a shareable PDF with redlines and comments flattened in.
​
1. Go to **File > Export > PDF**.
2. In the export dialog, enable **Include Redlines** and **Include Comments**.
3. Pick the sheet range and set the resolution to 300 DPI or higher.
4. Click **Export** and choose the destination folder.

**Gotcha:** Comment threads export as a summary appendix, not inline callouts, so long threads inflate the PDF page count.

### Recipe 5: Import a Gerber set for markup review

Review a fab-ready dataset when the native layout file is missing.

1. Choose **File > Import > Gerber** and select the layer files.
2. Map each Gerber layer to a Pads layer in the mapping dialog.
3. Confirm the import and check alignment against the drill file.
4. Apply redlines as usual on the imported stack.

**Gotcha:** Gerber imports are read-only, so redline edits cannot be pushed back into a native `.pcb` file afterward.

### Recipe 6: Filter and resolve open issues before release

Clear the review backlog ahead of a build handoff.

1. Open the **Issues** panel and set the filter to **Status: Open**.
2. Sort by **Priority** and work top-down through the list.
3. Mark each item **Resolved** and leave a closing comment.
4. Export the resolved list as CSV using **Issues > Export**.

**Gotcha:** Resolved issues stay visible until you toggle the filter to **Closed**, which can make the open count look stale.

## FAQ
​
### Can I redline a board someone else owns without editing the source file?

Yes. Redlines and comments are saved in a separate review layer, so the underlying `.pcb` file is left untouched and the original owner can apply changes on their side.

### Does Siemens Pads support threaded replies on a single comment?

Yes. Each comment pin supports a reply chain with status and priority fields, and the whole thread can be converted into a tracked issue.

### What happens to my markups if I export to PDF and later re-import?

PDF export flattens redlines and comments into the output document. The review data stays in the Pads review session, not in the PDF, so re-importing the PDF does not restore editable markups.

### Can I review a board on a machine without the native Pads layout license?

You can import Gerber or ODB++ datasets and redline them directly. This path is read-only, so any requested change has to be applied back in the native layout tool by the owner.

## Notes

Siemens Pads is a product of Siemens Digital Industries Software. Pads, Siemens, and related marks are trademarks of Siemens or its affiliates. Windows is a trademark of Microsoft Corporation. Screen layouts, menu names, and file format support may differ between Pads releases.

<!-- m:2ae56fa7ed -->

