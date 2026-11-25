The main components that make up the dashboard along with the **Tree** are:

* **Settings**
* **Map**
* **Legend**, with the **Video** player
* **Metadata**
* **Assistant** (alpha)

These components can be shown or hidden using the respective toggles located at the top of the main workspace, depending on your work needs. The cards of the settings, the legend and the assistant can be moved over the page by taking them by the handle in their header, and put back by dropping them on their column.

Before delving into the details of these components, let's quickly mention the functions present in the top bar:

* **Search functions** (magnifying glass icon): finds a function of SPREAD by its name and points it out in the interface.
* **Macros** and **Notes**: open the panels described below.
* **Light and dark mode** (moon icon): switches between light and dark mode. Without a choice, SPREAD follows the mode of the system or of the browser, and the choice is kept in the browser. Exported images are always light.
* **Full screen**: shows the dashboard on the whole screen.
* **Language** (globe icon): opens the panel to change the language of the interface.
* **Info** (info icon): displays useful information and links.

Let's take a closer look at the various parts that make up the dashboard.

# Settings

By activating the settings, you will enter a sort of "edit mode" and you will see a series of cards divided into thematic areas, which allow you to configure the tree. Each card can be expanded or collapsed based on your needs. Below, you will find descriptions of the various available configurations, also visible within the application by clicking on the `?` icon of the respective card.

## Tree layout

The *Tree Layout* section contains tools to modify the appearence and layout of the tree, as well as options to revert the tree to previous state and undo changes and modifications.

* **Centre Tree:** adjusts view settings so that the tree's core is at the centre of the working area.
* **Static Redraw:** refreshes the tree and redraws it with the preset layout.
* **Original Tree:** reloads the page and reverts the tree to the state and layout it was in when it was first loaded. It will ask for confirmation before leaving the page. **Caution**: this function will cause you to lose all the changes you made to the tree.

## Node style

Under this category you can find options to change the node's appearance or displayed information.

* **Colour by:** from the dropdown menu of this section it's possible to choose the fill-in colour of the nodes according to metadata.
* **Show Labels:** the switch will allow you to choose whether to show the node labels or hide them. You can choose which label to show from the dropdown menu just below.
* **Font Size:** the font size for the labels can be chosen either by dragging the slider or by specifying a size in the box.
* **Highlight Label:** use the text box to provide a search term for the labels to highlight the corresponding nodes. Supports Regular Expressions.
* **Individual segments:** use the switch to turn each node into a pie chart showing the breakdown of the members contained in it. The breakdown is based on the category used for the Colour by settings.

## Node shape

In this section you can change the shape and the border of the selected nodes. Select some nodes in the tree, then click a cell to apply its value.

* **Geometry:** circle, square, triangle, hexagon or octagon. Every shape keeps the area of the circle, so the node size still reflects the number of members.
* **Border:** normal, double, dashed, dotted, or a decoration around the node: crown, gear, rounded gear, spikes, wavy crown.
* **Select by style:** the round button at the top right of each cell selects the nodes with that shape or border; click it again to deselect them.
* **Grouped nodes:** a node grouping several samples takes the value shared by its samples, otherwise the most frequent one; on a tie, circle and normal border.
* **Reset shapes and borders:** brings all the nodes back to circle and normal border, after a confirmation.

The value shared by all the selected nodes is highlighted in blue. Shapes and borders are saved in the complete JSON and in the settings.

## Node size

* **Node Size (%):** the overall node size can be increased or decreased with the *Node Size (%)* option, either by using the slider or through the box.
* **Kurtosis (%):** by default the area of the nodes correlate with the members in them. Using the *Kurtosis (%)* section's slider or box, the node's size can be increased or decreased based on the distribution's kurtosis of the nodes. By increasing this value, you raise the percentage by which the node size grows per member in the node, thus nodes with a larger number of members will have a larger area and will stick out more.

## Branch style

In this section you'll find options to customize the tree's branches.

* **Show Labels:** the *Show Labels* switch will allow you to choose whether to show the branch labels or hide them.
* **Font Size:** options from where the font size for the labels can be chosen by means of the slider or the box.
* **Scaling (%):** the main *Scaling* option allows you to increase or decrease the overall branches' length, by using the slider or by specifying a value in the box below the slider.
* **Collapse Branches:** use the slider or enter a value in the box to collapse all branches shorter than the specified length. Nodes falling in that interval will be merged together. Branch length values are scaled to the branch lengths defined in the original tree data.
* **Log Scale:** by checking the box, all lengths of all branches will be scaled logarithmically.

## Branch cutoffs

The settings in this section will allow you to render the branches in different ways depending on their length (branch length values are scaled to the branch lengths defined in the original tree data). Use the box to enter a value. For branches longer than the specified value, it's possible to choose whether to display them, hide them, or shorten them:

* **Display:** show long branches as normal (default).
* **Hide:** makes long branches transparent. Even though the branches are not displayed, it's still possible to interact with them.
* **Shorten:** branches longer than the specified cutoff will be cropped back to the specified cutoff. The branches will appear as dashed lines to indicate those that are affected.

## Rendering

This section contains *Rendering Layout* options, which control how nodes are positioned in the tree. Two modes are available: *Static* and *Dynamic*.

* **Static:** in *Static* mode, the tree layout is calculated when the tree is generated and remains static (but interactive). Relative branch length and scaling (from the original tree data) will always be maintained as long as the **Real Branch Length** option is checked.

* **Dynamic:** nodes are positioned dynamically in a way similar to a [Force Directed Layout](https://gist.github.com/mbostock/4062045) and will try to fan out in order to distance themselves from the neighbors. The tree can be moved around freely by dragging it, and the nodes will spread out to maintain the distances among themselves. The *Dynamic* mode can be used to improve the aesthetics of the tree, but branch length scaling will be modified. Branches will NOT be to scale when in *Dynamic* mode. Toggle on the **Selected Only** option to apply only to selected nodes.

* **Rotation (°):** sets the angle of the whole tree in the *Static* mode. The angle is saved in the complete JSON; the tree can also be rotated with the keyboard and the mouse, see [Tree shortcuts](#tree-shortcuts).

[Watch video](https://genpat.izs.it/genpat_wiki/Dashboards/SPREAD/2023-08-04-grapetree-settings.mp4)

# Map

This area allows you to view an interactive map if geographic coordinates have been defined for the samples (either through metadata files or geoJSON files). On the map, markers are drawn with varying sizes based on the number of samples present in a particular area. By clicking on each marker, you can open an informative popup containing the list of samples within.

The markers reflect the colors of the chosen theme for the tree visualization and also the selection. You can interact with the map through its **context menu**, which can be accessed by right-clicking on the map or by using the button located at the top-right corner with three vertical dots.

## Map tools

Through the options available in this section, you can control the appearance of the map.

* **Join by coordinates/by metadata:** The toggle allows you to aggregate points on the map based on the geographical proximity of the provided coordinates or based on the values of the loaded metadata. In the first case, you can define a numerical value for **delta**, which determines the degree of aggregation.
* **Minimum/Maximum marker radius:** With these two fields, you can adjust the size of the points on the map by defining a minimum and a maximum radius. The initial size is relative to the number of nodes present at the same geographical coordinates.
* **Pie Chart mode/Heatmap mode:** This toggle allows you to change the visualization mode of the points on the map. With the first option (selected by default), the points will be displayed with pie charts based on the categories of the tree nodes, while with the second option, a blur effect is applied to the nodes.

[Watch video](https://genpat.izs.it/genpat_wiki/Dashboards/SPREAD/2023-08-04-grapetree-map.mp4)

# Metadata

By activating the **Metadata** toggle, you can view the metadata within an interactive grid. The grid allows you to move columns, expand and/or reduce them, sort them, or filter them based on search keys. By clicking on a row, you can select/deselect the samples present on the tree. The order of the columns is kept, also in the complete JSON, and the column of the samples is always the first one.

Similar to the map, the metadata table also has tools that can be accessed by right-clicking on the table or by using the button located at the top-right corner with three vertical dots. From this menu the table can also be downloaded as `.tsv` or `.xlsx`.

[Watch video](https://genpat.izs.it/genpat_wiki/Dashboards/SPREAD/2023-08-04-grapetree-metadata.mp4)

# Legend

This is a key tool for both interacting with the tree and for the temporal visualization/selection of data. The legend lists the groups of the category chosen in the select, with their colours and the number of samples. In **video mode**, the legend transforms into a proper timeline.

* **Category:** the select under the title changes the category used to colour the nodes.
* **Selection:** click a row to select the nodes of that group, in the tree, in the map and in the metadata table. In the menu, **Related nodes selection** selects the nodes of the group, **Visual selection** highlights them in the tree without selecting them; **Select all items**, **Invert selection** and **Clean selection** act on all the rows.
* **Filter by selection:** shows only the values of the selected nodes, with their counts; the round button of the box above the list shows the whole legend again.
* **Groups:** **Maximum number of groups** and **Minimum group size** decide which groups have a row of their own; the others are summed in **Others**, always at the bottom of the list. **Group order**, **Data category** and **Color scheme** change the order, the type of data and the colours.
* **List or histogram:** **Legend view** shows the groups as a list or as bars as long as their size, also on a logarithmic scale.
* **Download legend image:** saves the legend as png or svg.

The following video demonstrates how to access the context menu of the legend and its options, how to interact with the legend, and how to modify preferences and the color palette.

[Watch video](https://genpat.izs.it/genpat_wiki/Dashboards/SPREAD/2023-08-04-grapetree-legend.mp4)

# Video

The video player allows you to iterate through the legend elements at a configurable speed. It is shown by the round button next to the category select of the legend. The video functions are completely metadata-driven, so if temporal information is present in the metadata, you can color the legend based on that information, sort it in ascending order, and consequently have a timeline to measure the spread and development of a pathogen over time.

In the following video, you will find a possible use case.

[Watch video](https://genpat.izs.it/genpat_wiki/Dashboards/SPREAD/2023-08-04-grapetree-video.mp4)

# Macros

The Macros component can be accessed via the `player-track-next` icon located in the top bar of the application. This section collects sequences of actions (macros): the built-in ones and the ones you record. Search them by title, description or label; the keys `title:`, `label:` and `desc:` narrow the search.

* **Rec:** starts recording the options you use in the menus, in the settings and in the panels. Pause, stop or discard the recording from the recorder in the top bar; at the stop give the macro a title, a description and a label, and remove the steps you do not want.
* **Run:** applies the steps one after the other. Below the button you read how many were applied and why some were skipped, for instance a column missing in this tree or no node selected. Then the button becomes **Undo macro**, which brings back the state before the macro, until you run another macro; if something else changed in the meantime, you are asked first.
* **Edit and delete:** the buttons at the top right of your macros.
* **Import and export:** the button with the file next to the search opens the area to drop a `.json` file of macros, or to click and choose one, and the **Export** button, which downloads all your macros; the download button of a macro exports only that one. You can also drop a macros file on the tree.

Your macros are saved in the browser and in the complete SPREAD session.

If you have suggestions for new macros, we warmly welcome your input! Please contact us at bionformatica@izs.it.

# Notes

The Notes component can be accessed via the `notes` icon located in the top bar of the application. This panel collects the notes of the session, in the order of the report. Search them by title, text or sample.

* **New:** writes a note on the whole session; when nodes are selected in the tree, the note can take their samples. **Add a note to the selected nodes** in the tree menu starts the note with them.
* **Text:** you can format it with `**bold**`, `*italic*`, lists (lines starting with `-` or `1.`), headings (`#`) and links `[text](https://…)`.
* **Samples:** the nodes holding the samples of a note show a small black mark, and their tooltip lists the titles of the notes. **Notes on the tree** in the tree menu hides or shows the marks. The first round button of a note selects its nodes and brings them into view.
* **Image of the view:** keeps the tree as you see it, with the legend.
* **Order, edit and delete:** the round buttons at the top right of a note.
* **Import and export:** the button with the file next to the search opens the area to drop a `.json` file of notes, or to click and choose one, and the exports: a notes file to import in another session, **Markdown** (a `.zip` with the images when there are some) and a **Word report** with the current view, the notes and the table of the samples. You can also drop a notes file on the tree.

The notes belong to the session: save the complete SPREAD session to keep them. If you leave the page with unsaved notes, the browser asks first.

# Assistant (alpha)

The assistant turns requests written in plain words into SPREAD operations, in English, Italian or French: for instance *colour by serovar*, *show me the metadata where region is Abruzzo*, *how many samples per region?* or *where can I find the node size?*.

* **Plan:** before changing anything it shows the steps; **Apply** runs them, **Cancel** drops them. With **Apply immediately** the plans run without asking, except a change of language, which reloads the page.
* **Questions:** counts and values of the metadata are answered in the conversation; for an option it tells where it is in the interface and points it out.
* **Examples:** at the start, three requests built from the loaded data; click one to write it in the field.
* **Field:** `Enter` sends, `Shift+Enter` starts a new line, the up and down arrows bring back the requests already sent.

The assistant works in the browser: the data never leave the page. It is an **alpha** version and some requests may not be understood. It is turned on in `app.json` (see [Customizing SPREAD](https://github.com/genpat-it/spread/wiki/Customizing-SPREAD)); when it is on, show or hide it with **Assistant** in the components bar.

# Tree

This is, of course, the main component and, therefore, always visible. It displays the tree visualization of the data and is fully interactive. You can interact with this component directly, through the context menu, or through all the other components.

You can interact directly with the tree by moving individual nodes or hovering over them to see tooltips. You can also select nodes by pressing `Shift` and clicking on them or drawing an area with the mouse. The selection will also be reflected in the **Map** and **Metadata** components.

> **TIP**
>
> To enable selection in the chart workspace, press and hold the `Shift` key on the keyboard. As long as the cursor appears as a crosshair, you can select or deselect individual nodes by clicking on them. You can also select multiple nodes by drawing a selection area (dragging the cursor while holding down the left mouse button).

Certainly, more interesting things can be done through the **context menu** or, as mentioned, through interactions with the other components (which we have discuss in their respective sections). You can access the **context menu** by right-clicking on the tree or by using the button at the top-right corner with three vertical dots. The menu options are quite self-explanatory, and we invite you to try them out to better understand their functionality through interaction. The options acting on the selected nodes are disabled until some nodes are selected.

## Tree shortcuts

The keyboard button at the bottom right of the tree card lists the shortcuts of the tree:

* **Wheel:** zoom in and out.
* **Drag:** move the view.
* **Drag a node:** move the node with its subtree.
* **`Shift` + drag:** select the nodes in an area.
* **`Alt` (`Option`) + drag:** rotate the tree (static layout).
* **`Alt` + left or right arrow:** rotate the tree by 15°, with the pointer on the tree.
* **`Ctrl+Z` / `Cmd+Z`:** undo; **`Ctrl+Y` / `Ctrl+Shift+Z` / `Cmd+Shift+Z`:** redo.

## Undo and redo

The changes to the tree can be undone and redone with the two round buttons of the tree card, whose title says what they would undo or redo, or with the keys listed above. They cover the tree menu, the settings cards (node shapes and borders included), the legend options that change the colours of the tree and the nodes dragged in the static layout. Selection, view (zoom, panels, full screen, dark mode) and exports are not part of it, nor the map and the metadata. Loading a tree or new metadata, running a macro or applying a request of the assistant clear the history: macros and requests have their own undo.

Finally, we will focus on the **save functions**.

## Save SPREAD

Through `Save SPREAD` button you will have access to a modal that allows you to save and/or export SPREAD in various formats:

* **Save SPREAD session (.json)**: Allows you to save the current work in a complete `.json` file containing all the information about the tree object, its metadata, and the current configurations of the different components. This functionality is crucial, as it is the only way to save your progress in editing SPREAD, resume it at a later time, or share it with others. The `.json` file stores information such as node placement, colour, shape and border, current category, node visualization modes on the map, workspace layout configuration, which settings cards are expanded or collapsed, the notes and your macros.
* **Save SPREAD session with zooms (.zip)**: available when zooms are loaded, saves the session together with the files of its zooms (see [Zooms with ReporTree](https://github.com/genpat-it/spread/wiki/Zooms-with-ReporTree)).
* **Export newick (.nwk)**: Exports data in the `.nwk` format.
* **Export metadata (.tsv or .xlsx)**: Exports metadata in the `.tsv` or `.xlsx` format.
* **Export geoJson (.geoJson)**: Exports the spatial metadata in the `.geojson` format.
* **Export the notes (Markdown or Word)**: Exports the notes of the session, see [Notes](#notes).

All the files produced are compatible to be reloaded later in the dashboard.

## Download the tree as an image

From the tree download menu you can export the current tree as an image in two formats:

* **`.png`**: a raster capture of the canvas as you currently see it, so it reflects the current zoom and pan and includes only the visible portion of the tree.
* **`.svg`**: a vector rebuild of the **whole** tree, independent of the current zoom and pan, together with the legend and a scale bar.

[Watch video](https://genpat.izs.it/genpat_wiki/Dashboards/SPREAD/2023-08-04-grapetree-tree.mp4)
