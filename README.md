# Political Redistricting Tool V2

## Overview

The Political Redistricting Tool V2 is a standalone QGIS plugin designed to support interactive political redistricting, population balancing, district evaluation, and Communities of Interest (COI) analysis.

The plugin allows users to modify electoral district boundaries by reassigning individual or multiple Census Blocks while evaluating the effects of their decisions through population statistics, compactness, contiguity, and demographic information.

Unlike Version 1, which required a separate Processing Initialization Tool, Version 2 operates independently through a single plugin interface.

## Key Features

- Interactive Census Block selection and district reassignment.
- Multiple Census Block selection using Ctrl on Windows or Command on macOS.
- Multi-level Undo functionality.
- Automatic identification of population and district identifier fields.
- Calculation of ideal district population.
- Real-time district population calculations.
- Population deviation in both people and percentages.
- District compactness using the Polsby-Popper formula.
- District contiguity evaluation.
- Predicted contiguity before confirming reassignment.
- Dynamic district colors and population labels.
- Communities of Interest demographic analysis.
- Area-weighted demographic estimates for multiple Census Block selections.
- Export of completed redistricting plans to GeoPackage.
- Preservation of original Census Block attribute values during editing.

## Requirements

- QGIS 4.x
- Three prepared polygon vector layers:
  - Existing Districts
  - Census Block Groups
  - Census Blocks

No external Processing Initialization Tool is required.

## Required Input Data

### 1. Existing Districts

A polygon layer representing the original electoral district boundaries.

The layer must contain a district identifier field that corresponds to the district identifier field in the Census Blocks layer.

### 2. Census Block Groups

A polygon layer containing demographic attributes for Communities of Interest analysis.

Demographic variables may include:

- Race and ethnicity
- Poverty
- Household income
- Employment
- Education
- Other user-defined numeric demographic attributes

The availability of demographic percentages depends on whether an appropriate denominator or corresponding percentage field is available.

### 3. Census Blocks

A polygon layer containing individual Census Blocks.

The layer must contain:

- A numeric total-population field.
- An existing district identifier assigned to each Census Block.
- A unique Census Block identifier, preferably GEOID.

Census Blocks serve as the geographic units for interactive district reassignment and population calculations.

The Census Blocks must already contain their original district assignments before being loaded into the plugin.

## Installation

1. Download the `redistricting_editor_2.zip` file from this repository.
2. Open QGIS.
3. Navigate to **Plugins > Manage and Install Plugins**.
4. Select **Install from ZIP**.
5. Browse to the downloaded ZIP file.
6. Click **Install Plugin**.
7. Enable Redistricting Editor 2 if necessary.
8. Open the plugin from the QGIS Plugins menu or toolbar.

Do not extract the ZIP file when installing through the QGIS Plugin Manager.

## Known Installation Issue and Troubleshooting

The plugin has been successfully tested on both macOS and Windows using QGIS 4.2.

ZIP files created on macOS may contain an additional `__MACOSX` folder that stores system-generated metadata. This folder may not always be visible when opening or extracting the ZIP file.

During installation, QGIS may incorrectly attempt to recognize this folder as a plugin, resulting in errors such as:

- ModuleNotFoundError
- Metadata not found
- Couldn't load plugin

Users experiencing installation issues on either macOS or Windows may use one of the following solutions.

### Option 1: Remove the Additional Metadata Folder

1. Open the downloaded ZIP file.
2. Locate and delete the `__MACOSX` folder, if present.
3. Retain the `redistricting_editor_2` folder and all its contents.
4. Remove the unsuccessful plugin installation from QGIS, if necessary.
5. Reinstall the corrected ZIP file through the QGIS Plugin Manager.

If your ZIP utility supports deleting folders directly, there is no need to extract or recompress the ZIP file.

### Option 2: Manual Plugin Installation

If installation through the QGIS Plugin Manager is unsuccessful, the plugin can be installed manually.

1. Extract the downloaded ZIP file.
2. Open QGIS.
3. Navigate to Settings > User Profiles > Open Active Profile Folder.
4. Locate the `python` folder and open the `plugins` folder.
5. Close QGIS.
6. Copy the entire `redistricting_editor_2` folder into the `plugins` directory.
7. Restart QGIS.
8. Navigate to Plugins > Manage and Install Plugins > Installed.
9. Locate and enable Redistricting Editor 2.

Ensure that the plugin folder directly contains the `metadata.txt`, `__init__.py`, and other required plugin files.

Do not copy the `__MACOSX` folder into the QGIS plugins directory.

Both installation methods are applicable to macOS and Windows.

No modifications to the Python source code or metadata file are required to resolve the ZIP packaging issue.

If the original ZIP file installs successfully, these additional steps are not necessary.


## How to Use

1. Load the Existing Districts, Census Block Groups, and Census Blocks layers into QGIS.
2. Open Redistricting Editor 2.
3. Select the corresponding layers from the three dropdown menus.
4. Click **Load Layer**.
5. Select a Census Block directly from the map.
6. Hold Ctrl on Windows or Command on macOS to select multiple Census Blocks.
7. Review the selected population and current district statistics.
8. Select the destination district.
9. Click **Reassign Block**.
10. Review the predicted contiguity results and confirm the reassignment.
11. Click **Update Map** to refresh district colors and population labels.
12. Use **Undo** to reverse previous reassignment actions when necessary.
13. Enable Communities of Interest analysis to explore demographic characteristics.
14. Click **Save Plan** to export the completed redistricting plan.

## District Evaluation

### Population Equality

District population is calculated directly from the actual population attributes of the Census Blocks currently assigned to each district.

Ideal population is calculated by dividing the total population by the number of active districts.

Population deviation is displayed as both the difference in people and the percentage difference from the ideal population.

Yellow population statistics indicate that a district meets one of the mathematically valid whole-person ideal population targets. Red indicates that the district differs from these targets.

### Compactness

District compactness is calculated using the Polsby-Popper formula:

    Compactness = (4 × π × Area) / Perimeter²

Area and perimeter are calculated using ellipsoidal measurements.

Higher compactness values generally indicate more compact district shapes.

The plugin uses a compactness threshold of 0.05 for its visual classification. This threshold is a tool-specific indicator and does not represent a universal legal standard.

### Contiguity

District contiguity is evaluated using spatial relationships between neighboring Census Blocks.

A graph traversal approach determines whether all Census Blocks assigned to a district are connected through touching neighboring blocks.

The plugin also predicts contiguity before a proposed reassignment is confirmed.

Green indicates a contiguous district, while red indicates a noncontiguous district.

Users retain control over whether to proceed with a reassignment that produces a noncontiguous district.

## Communities of Interest Analysis

The Communities of Interest feature allows users to explore demographic characteristics associated with selected Census Blocks.

For a single Census Block, the plugin displays demographic information from its associated Census Block Group.

For multiple Census Blocks, demographic counts are estimated using area-weighted interpolation based on the geographic overlap between the selected Census Blocks and Census Block Groups.

Area calculations are performed using the EPSG:6933 equal-area coordinate reference system.

Demographic percentages are calculated using appropriate demographic denominators when available.

When a reliable denominator cannot be identified, the plugin displays N/A rather than generating a potentially misleading percentage.

Non-additive demographic statistics, such as median household income, are not summed across multiple geographic areas.

## Output

The completed redistricting plan is exported as a GeoPackage containing district-level polygon geometries.

The output attribute table contains:

| Field | Description |
| --- | --- |
| district | District identifier |
| population | Total district population |
| deviation | Percentage deviation from ideal population |

The exported layer is automatically added to the QGIS project with district colors, boundaries, and population labels.

Original Census Block district attributes remain unchanged during the editing session.

## Version 2 Improvements

Version 2 introduces the following architectural improvements:

- Removal of the external Processing Initialization Tool dependency.
- Elimination of the intermediate initialized analysis layer.
- Direct identification of district identifiers from the selected input layers.
- Simplified installation and workflow.
- Improved recognition of demographic denominator fields.
- Removal of obsolete initialization-related code.
- Preservation of the existing interactive redistricting functionality.

## Testing and Validation

Version 2 has been successfully tested using congressional redistricting datasets from three U.S. states:

- Ohio
- Iowa
- Indiana

Testing across these states demonstrates the plugin's ability to accommodate different geographic datasets, district configurations, population distributions, and demographic attributes without requiring state-specific code modifications.

The plugin has been successfully tested on both macOS and Windows using QGIS 4.2, demonstrating cross-platform compatibility.

In addition to Census Block-level redistricting, the plugin has been successfully tested using Iowa's 99 counties as geographic editing units. County-level editing significantly improves processing speed while supporting Iowa's congressional redistricting requirement to preserve whole counties.

The standalone architecture preserves the core functionality of Version 1 while eliminating the dependency on the external Processing Initialization Tool.


## Limitations

- Input datasets must be geographically consistent and contain the required attributes.
- Census Blocks must already contain their original district assignments.
- Large datasets may require additional processing time during geometry calculations and contiguity evaluation.
- Area-weighted demographic estimates assume a uniform distribution within Census Block Groups and may not represent the exact demographic characteristics of selected Census Blocks.
- Demographic percentages depend on the availability of appropriate denominator fields.
- Contiguity is evaluated using touching polygon relationships, including point-based connections.
- The number of active districts is used in ideal population calculations.
- The plugin supports redistricting analysis but does not independently establish legal compliance with federal or state redistricting requirements.

## Future Development

Potential improvements include:

- Additional compactness measurements.
- User-defined demographic denominator selection.
- Automated preparation of Census Block district assignments.
- Additional performance optimization for large geographic datasets.
- Expanded demographic analysis capabilities.
- Support for additional geographic units and spatial planning applications.

## Previous Version

Version 1 used an integrated QGIS Processing Tool and interactive plugin architecture.

The original repository is available at:

https://github.com/Godiva-bit/Political-Redistricting-Tool

Version 2 preserves the core redistricting functionality while simplifying the workflow through a standalone plugin.

## Author

Godiva Martha Nakayima

The Ohio State University

Developed as a Master's capstone project, 2026.

GitHub: https://github.com/Godiva-bit

## License

This project is distributed under the GNU General Public License v3.0 (GPL-3.0).

## Version

Version 2.0 — December 2026
