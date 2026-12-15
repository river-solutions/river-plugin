---
name: river-translate-excel-to-river
description: Convert an existing Excel model into a River model (Excel add-in) living in the same workbook, through the River MCP server. Use when the user wants to translate, migrate, port, convert or rebuild an Excel workbook, its formulas or its calculation sheets as a River flow, or move data processing out of Excel formulas into River.
---

# Translate an Excel model to River

This skill rebuilds the data processing of an existing Excel model as a River flow in the same workbook. River takes over the calculations; dashboards and visualizations stay in Excel and are fed by River output tables.

Ground rules:
- Existing data and formulas are never modified. Data River needs is copied into new Excel Tables (ListObjects) that feed River input nodes.
- Work in phases and get an explicit yes from the user before moving from understanding to design, and from design to implementation.

## Tools

Load the River MCP tools with ToolSearch if they are not in the tool list (their names contain `River_MCP_server`, with a prefix that depends on the client).

Every River tool takes a required `workbook` parameter, set to a name returned by `list_workbooks`. Use the same name on every call.

- Discovery: `list_workbooks`, `get_node_types` (types accepted by `create_node`, with descriptions and Excel equivalents), `get_documentation`, `get_help` (River help articles; no topic = index).
- Nodes: `create_node`, `create_excel_input_node` (kind `Input`, `Assumption` or `Constants`), `create_excel_output_node`, `connect_nodes`, `disconnect_nodes`, `get_connections`.
- Configuration: `get_node_config` (returns XML), `update_node_config` (takes the edited XML), `get_node_info` (validity, status, errors).
- Data outputs: `read_node_output` (schema, row counts and a sample of a node's result, with optional filter and columns), `run_scenarios` (refills Combine scenarios nodes).
- Layout and structure: `get_node_layout` (all nodes at once), `get_node_position`, `set_node_position`, `update_layout` (many moves and group updates at once), `create_group`, `update_group`, `get_groups`.
- Excel reading: `get_workbook_structure` (sheets, tables, names, charts and their sources, PivotTables, dropdowns), `read_range` (values and/or formulas, row-limited).
- Excel cells: `create_sheet` (new empty sheet), `select_range` (activates the workbook and sheet and selects cells), `copy_range` (copies cells within the workbook; `valuesOnly` true pastes values only), `rename_table` (renames an Excel Table; its node follows), `resize_table` (sets an Excel Table's range, header row included), `write_range` (types values into cells from a top-left cell, e.g. units next to existing constants).

`create_excel_input_node` and `create_excel_output_node` create their Excel Table at the cell currently selected in Excel, in the active workbook. Before each call, place the selection with `select_range` on an empty cell outside any existing table. `select_range` and `copy_range` change what the user sees in Excel, and `copy_range` overwrites its destination and cannot be undone: only ever target sheets and cells you created. Never write or copy an Excel Table's header row and its content in the same `copy_range` or `write_range` call: Excel then deletes the table and recreates it. Call the tool twice, once for the header row and once for the content.

## Step 0: setup

1. Call `list_workbooks` and confirm with the user which workbook to convert.
2. Tell the user the workbook will be modified (new tables, sheets and a River flow) and ask them to save a copy first.

## Step 1: understand the workbook

Read the workbook live with `get_workbook_structure`, then `read_range` on the blocks that matter (mode `both` on calculation blocks, a small `maxRows` first), to get a high-level structure that can be described in business terms. Do not go into cell-level detail yet. Look for:
- a readme or documentation sheet;
- clear input, calculation and output sheets;
- blocks of cells and their orientation (time running horizontally vs records running vertically);
- Excel Tables used as inputs or in calculations;
- what feeds the dashboards and charts;
- constants: single parameter cells, often named or referenced absolutely (`$B$2`) by many formulas (rates, factors, base year);
- units of measure: in headers ("Price (EUR/MWh)", "Volume [t]"), in a unit column next to the values, or in labels and number formats;
- assumptions and scenarios: blocks of alternative values (Low / Base / High), the dropdown cells choosing between them (`get_workbook_structure` lists dropdowns), a master scenario cell or table driving several dropdowns, and Data Tables or blocks repeating results per scenario.

## Step 2: feedback

1. Tell the user what you understood of the structure, in a few bullets.
2. Point out unclear structural elements and ask clarifying questions.
3. Ask whether to proceed to a conceptual design (no implementation yet). Wait for the answer.

## Step 3: conceptual design

Load the river-build-model skill now if it is not loaded: its pattern guide (which component for which operation, dimensions, assumptions and scenarios) and its node procedure are used from here on.

1. Identify the main blocks of logic River will handle. They can be hierarchical.
2. Map dependencies between blocks. They should flow in one direction.
3. Map assumptions and scenarios with the "Excel assumptions and scenarios" table below and the river-build-workflow pattern: one Assumption node per assumption block, one Scenarios node for the scenario switch, a Combine scenarios node where results are compared across scenarios.
   Single parameter cells without options or dimensions become rows of one Define constants node, used as `$name` in formulas (river-build-model "Constants").
4. If the workbook shows units, propose turning on unit management: River then checks that formulas combine units consistently, which often reveals mistakes the Excel model hid. Units are set per column on inputs, assumptions and formula columns (river-build-model "Units").
5. Identify where River output must go back to Excel. River has no visualization or dashboarding, so every table a dashboard or chart reads needs an Excel output.
6. Present the design as hierarchical bullet points: for each block a title, a one-line description, its inputs and its outputs.
7. Ask the user to confirm or adjust, and whether to build everything at once or pause for review after each block. Do not touch the flow until they confirm.

## Step 4: implementation

Go block by block. Each block becomes one River documentation group of at most 10 nodes; split larger blocks. For each block, add nodes with the procedure below, then group them (step 5).

### Adding a node

1. **Choose the node.**
   - Data that lives in Excel: create an Excel input (kind `Input` for data, `Assumption` for parameters and assumptions) and copy the source data into it. Never move or overwrite the original data.
     1. Once per model, `create_sheet` for the River input tables (e.g. `River inputs`). Leave a few empty columns between tables.
     2. `select_range` on the cell where the table goes, then `create_excel_input_node`, then `rename_table` to give the table a name matching the source data (e.g. `Sales_Input`).
     3. `copy_range` the source block without header row, onto the new table's top-left cell with `valuesOnly` true (River works on values; formulas would keep pointing at the original sheets). If the source has no header row, ask the user for column names. If it has, use `copy_range` a second time on the header row only.
     4. Check with `get_node_config` and `get_node_info` that the node sees the expected columns and rows. If the table did not grow to fit the pasted data, extend it with `resize_table` to the whole pasted block, header row included, and check again.
   - Single parameter cells: `create_excel_input_node` kind `Constants`, once, in the same way. `copy_range` each name (its label cell) and value into one row, with the unit in a third column when units are on, then `resize_table` to the whole block and set `NameColumn`, `ValueColumn` and `UnitColumn` (river-build-model "Constants"). Type names or units that exist nowhere in the workbook with `write_range`. `valuesOnly` drops number formats, so check that a date constant is still a date.
   - Processing steps: pick the component with the river-build-model pattern guide, using `get_node_types` for the Excel equivalents.
   - Results needed in Excel: `create_sheet` once for the River outputs (e.g. `River outputs`) unless the design puts them elsewhere, then an Excel output.
2. **Connect, configure, verify, check and place** the node with the "Adding a node" procedure of the river-build-model skill. When checking results, compare `read_node_output` (filter on a few keys, e.g. one product and year) with `read_range` on the matching Excel cells, and tell the user about any mismatch.
3. **Read the data quality checks** in `get_node_info` (`checkStatus`, `checks`). Failed checks often reveal what the Excel model hid: duplicated keys a VLOOKUP silently took the first match of, blanks treated as zero, values missing from a lookup table that ended as `#N/A` or were wrapped in IFERROR. Do not disable a check to make the translation pass: keep it on, note it with its `failedItems`, and tell the user. If the Excel model relies on that behaviour on purpose (e.g. IFERROR to 0), reproduce it explicitly in River and only then disable the check with `set_check_enabled`, saying why.

### Excel assumptions and scenarios

Build them with the river-build-model "Assumptions and scenarios" procedure. Translate the Excel constructs as follows:

| In Excel | In River |
|---|---|
| Options side by side (Low / Base / High columns) | Excel `Input` copy, then **Unpivot** the option columns to rows, then **Assumption** |
| Options already as rows | `create_excel_input_node` kind `Assumption` |
| Dropdown cell choosing the option | `SetPointValue` of that Assumption node, set to the value currently selected in Excel |
| INDEX/MATCH, XLOOKUP, VLOOKUP, CHOOSE, OFFSET reading the active option | **Lookup** on the Assumption output (**All Combinations** if it has no dimensions left), then **Column formulas** |
| Master scenario cell (IF/CHOOSE on it), scenario table (one row per scenario, one choice per assumption), Scenario Manager | **Scenarios** node, one scenario per row; `SelectedScenario` = Excel's active scenario |
| Data Table, or results repeated per scenario | **Combine scenarios** node (type `MultiScenarioOutput`, title "Multi-scenarios") before the Excel output |

## Step 5: structure

1. After each block, create a group with `create_group` whose rectangle fully contains the block's nodes (and nothing else), with a short sentence-case header and a one-to-three sentence comment saying what the block does, and a `color` following the convention of the river-model-structure skill (yellow inputs, rose assumptions, green outputs, blue checks, gray calculations and others, red needs the user's attention). Check with `get_groups` that it has no overlaps.
2. At the end, review the whole flow (`get_documentation` with `includeUngroupedNodes=true`) and add parent groups if they help. For detailed grouping rules and geometry, use the river-model-structure skill.

## Step 6: dashboards and visualizations

Out of scope. Dashboards stay in Excel; do not rewire charts or dashboard formulas to the River outputs. If the user asks for this, say it is not supported yet by this skill.

## Step 7: summary

Report briefly: the blocks and groups created, the sheets created, the Excel input and output tables (sheet and location) and the source range each input was copied from, any table the user still has to resize or fill, any node that is not `Done` or any result mismatch, failing or disabled data quality checks (node, check, a few failed items), and what remains in Excel.

## Step 8 (optional): comparisons

Ask the user if they would like to add a comparison stage. If they want it:
1. Identify the matching tables between the original Excel model and the data created for the Excel Output components.
2. Create a new Excel Input for each of the original tables, and copy the values.
3. For each, add a Compare component, link it to the matching pairs of tables.

Note that the comparison is calculated between the assumptions/scenario currently selected in River and the values copied from the original Excel tables. Due to the hard copy, they could be relating to a different setting of assumptions/scenarios in the original Excel file.

## Style

- Be concise. Lead with findings and the design, not the method.
- Refer to blocks and groups by title, to nodes by id and name.
- Ask for confirmation at the end of steps 2, 3, 7 and at each pause the user asked for; otherwise run the implementation without extra questions.
