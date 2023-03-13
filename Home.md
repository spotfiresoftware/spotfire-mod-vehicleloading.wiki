This Mod for TIBCO Spotfire® can be used to display a graphical representation of cargo loading in transportation and logistics, showing percentage loading of a vehicle capacity and with the ability to show state of cab or cargo doors open or closed.

# Installation

## Opening the visualization in TIBCO Spotfire® Analyst

1. From this repository [Releases section](https://github.com/tibcoSoftware/spotfire-mod-vehicleloading/releases), locate and download the .mod file.
2. Drag the .mod file into an analysis in TIBCO Spotfire® Analyst.

For information on how to use and share visualizations mods, [read the TIBCO Spotfire® documentation](https://docs.tibco.com/pub/sfire-analyst/latest/doc/html/en-US/TIB_sfire-analyst_UsersGuide/modvis/modvis_what_is_a_visualization_mod_.htm).

## Running the project in TIBCO Spotfire®

1. From this repository [Releases section](https://github.com/tibcoSoftware/spotfire-mod-vehicleloading/releases), locate and download the source code.
2. [Build the project](https://github.com/tibcoSoftware/spotfire-mod-vehicleloading) in your preferred code editor. [Microsoft Visual Studio Code](https://code.visualstudio.com) is highly recommended.
3. Open an analysis in TIBCO Spotfire® and select Tools > Development > Create visualization mod from the menubar to connect to the project.

For information on how to get started with visualization mod development, [read the TIBCO Spotfire® documentation](https://docs.tibco.com/pub/sfire-analyst/latest/doc/html/en-US/TIB_sfire-analyst_UsersGuide/modvis/modvis_how_to_use_a_visualization_mod.htm).

# Data Requirement

**Every mod handles missing, corrupted and/or inconsistent data in different ways. It is advised to always review how the data is visualized.**

To make the vehicle loading mod work properly, the underlying data must be formatted in a certain way. The data must exist in a single table. 

# Setup

Specify the data table with marking and filters as usual. This mod does not support marking within the visualization so set the Marking property to (None).

Set the Consignment Units property. This value should be the total number of units to be loaded on the vehicle.  

Optionally set the Order by property, which will determine what order the data will be rendered.

Set the Vehicle Capacity  property, which represents the number of units the vehicle can carry. This must be at the same scale as the Consignment Units property. For example, the vehicle may have a Consignment Units value of 250 units and a capacity of 500 units, it will be 50% loaded.

Optionally set the Cab Open property. This must be a boolean value. If set to True then the cab doors will be displayed in an open state.

Optionally set the Cargo Open property. This must be a boolean value. If set to True then the cargo doors will be displayed in an open state.

Select a column for the Color by property. This will determine the color of the cells in the vehicle using standard Spotfire color picker.

# Usage

Once the chart is configured and has data provided it will render a loading representation of your vehicle.