# SwingWorkbench

17 Java Swing libraries for desktop applications: dockable panels, toolbars, tables, charts, planning, text editing and dialogs. Each one comes with its own demo.

- **Java 11 or later** for the libraries. The downloadable demo needs Java 21.
- **No extra JARs from third parties.** Docking includes MIT-licensed code from ModernDocking, credited in the package. DataGrids works with the JDBC driver you already use.
- **English and Italian** labels, tooltips and messages, chosen from the Java language.
- **Light and dark themes:** the components follow the colours of the Swing look and feel.

The screenshots show version 1.12.1 on Windows. The windows use the original library name, Ponte.

[Request an evaluation or a licence](#evaluation-and-licences)

## Libraries

| Area | Library | What it does |
| --- | --- | --- |
| Windows | [Docking](#docking) | Panels that dock, float, auto-hide and share tabs, with saved layouts |
| | [Actions](#actions) | Toolbars and menu bars that move, float and hide |
| | [Components](#components) | Document tabs with unsaved marks and close confirmation |
| | [Desktop](#desktop) | Text documents: open, save, recent files, changes made by other programs |
| | [Dialogs](#dialogs) | Wizards, paged preferences, tips and error details |
| Data | [Grids](#grids) | Tree tables, property tables, filters, frozen columns, CSV and Excel export |
| | [DataGrids](#datagrids) | Database tables over JDBC: paging, sorting, transactions |
| | [Pivot](#pivot) | Sum, count, average, minimum and maximum by row and column fields |
| | [Charts](#charts) | Bars, lines, areas, points and pie, with PNG export |
| | [Gantt](#gantt) | Tasks, dependencies and milestones, editable with the mouse |
| | [Dashboard](#dashboard) | Tiles you can reorder, with periodic refresh |
| Text | [Editor](#editor) | Code editor for Java, XML, SQL, JSON and properties files |
| | [Diff](#diff) | Side-by-side comparison with changed words highlighted |
| | [Feed Reader](#feed-reader) | RSS 2.0 and Atom feeds, shown as plain text |
| Controls | [Common](#common) | Checked lists, search as you type, completion, date and multiple-choice fields |
| | [Shortcuts](#shortcuts) | Shortcut editor with conflict detection |
| | [Icons](#icons) | 25 vector icons that follow the theme colour |

## Try Common on your desktop

[Download the standalone Common demo](https://raw.githubusercontent.com/xlollom2003x-coder/swingworkbench-demos/main/SwingWorkbench-Common-Demo.jar). With Java 21 installed, run:

```sh
java -jar SwingWorkbench-Common-Demo.jar
```

This demo contains an earlier version of Common, with Italian labels and fewer controls than the screenshot below. Move the two sliders in **Intervallo**, then open **Destinatari** to select or clear the three recipients.

No licence file is needed. If the licence window appears, choose **Continua demo** to keep using the demo. The JAR is obfuscated and includes its evaluation terms in `LICENSE.txt`.

There is also a [24-second walkthrough (MP4)](media/walkthrough.mp4) of Docking, Actions, Grids and Common, recorded on an earlier version.

## Windows and documents

### Docking

Drag a panel to a side, onto another panel as a tab, or out into its own window. Layouts are saved and restored.

![Project tree, document tabs, event log and guide docked in one window](media/docking.png)

### Actions

Toolbars and menu bars can be moved to any side, floated or hidden. Users can keep several arrangements as profiles.

![Toolbars on the top and left sides, with a control panel and an event log](media/actions.png)

### Components

Document tabs can be reordered by dragging. A dot marks unsaved changes, and a document can refuse to close.

![Four document tabs next to a collapsible side section](media/components.png)

### Desktop

Handles new, open, recent and save for text documents. If another program has changed the file, saving asks what to do instead of overwriting it.

![A text document with the unsaved mark on its tab](media/desktop.png)

### Dialogs

Wizards with checks on each step and steps that can be skipped, preferences with a page tree and search, tips and error details.

![First step of a wizard with a project name field](media/dialogs.png)

## Data and planning

### Grids

Expandable tree tables, editable properties with validation, grouping, merged cells, sorting on several columns and filters in the header. Exports to CSV and Excel without external libraries.

![Expanded project hierarchy in a tree table](media/grids.png)

### DataGrids

The database does the sorting and paging. Changes are written in one transaction, and a cell changed by another user is reported instead of overwritten. Tested on H2; other databases are checked during the evaluation.

![First 200 of 2,000 rows read from a database](media/datagrids.png)

### Pivot

Choose the fields for rows and columns. Totals are recalculated, and each cell can show the records behind it.

![Totals by area and product, split by year and quarter](media/pivot.png)

### Charts

One or more series with legend, titles and values under the mouse. Patterns and shapes keep the series distinct without relying on colour.

![Bar chart with three series over eight months](media/charts.png)

### Gantt

Drag a bar to move a task or an edge to change its duration. Dependent tasks can follow, and circular dependencies are refused.

![Project plan with dependencies, progress and a line for today](media/gantt.png)

### Dashboard

Tiles can span several columns. Automatic refresh stops while the dashboard is hidden.

![Dashboard with clock, load and notes tiles](media/dashboard.png)

## Text

### Editor

Syntax colours, line numbers, matching brackets, find and replace, undo. Saving keeps the original line endings.

![Java source in the code editor](media/editor.png)

### Diff

Added, removed and changed lines side by side, with the different words marked inside each line. It compares; it does not merge.

![Two versions of a Java class compared side by side](media/diff.png)

### Feed Reader

Feeds are treated as untrusted: no HTML, scripts or images, with limits on time, size and redirects.

![Feed list, entries and preview](media/feedreader.png)

## Controls and icons

### Common

Fields with hint, completion, multiple choice and date, plus checked lists, range sliders and search as you type for lists, trees and tables.

![Fields with hint, completion, multiple choice and date](media/common.png)

### Shortcuts

Users press the new combination to assign it. Conflicts are reported, and the result can be saved to a file.

![Commands with their keyboard shortcuts](media/shortcuts.png)

### Icons

Each icon is drawn at the size you choose and stays sharp on scaled screens.

![25 icons at 16, 24 and 48 pixels](media/icons.png)

## Evaluation and licences

The libraries are commercial software. Using them in your application requires a written licence agreement.

1. Tell us which libraries you need: open a [licence request](https://github.com/xlollom2003x-coder/swingworkbench-demos/issues/new?template=licence-request.yml) or write to [xlollom2003x@gmail.com](mailto:xlollom2003x@gmail.com).
2. Try them in a private evaluation on your own project.
3. Receive an offer for the libraries you choose.

Issues are public. Use email for company details, prices and contracts.

Looking for finished programs instead? See the [desktop programs for Windows](https://github.com/xlollom2003x-coder/desktop-apps).

Copyright © 2026 Lorenzo Miragoli. All rights reserved. The images and the walkthrough are published for presentation only. The downloadable Common demo is available for evaluation under the terms in its `LICENSE.txt`.
