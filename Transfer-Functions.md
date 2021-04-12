**_The following functions were developed as part of a master's thesis and have been revised in new versions of the software._**

# Execution of the scenario

To run the scenario, the two programmes Microsoft Excel and Plant@Hand3D are required.
In addition, a .csv file is needed that contains the activity data of the visualisation from Plant@Hand.
This file can be found in the project under the name "activityDataCSVRGB.csv".
Unfortunately, reading out the parameters of the interaction carried out within PlantAtHand only works through
a file called "parameters.json", which is generated/overwritten with every selection within PlantAtHand.
In order for this file to be generated at all, the PlantAtHand code must be extended - more precisely, the lower two methods of the class
ToolModule.cs must look like this:

TODO Image Import

If PlantAtHand cannot be adapted in this way, a "parameters.json" file can be found in the resources/files folder of this project.
This data must be in the same folder as the .exe of the PlantAtHand programme.
The scenario is to be carried out as follows:

The .exe files "EXCEL" and "Plant@Hand3D" must be dragged into the tool pool.
The .csv file "activityDataCSVRGB.csv" must be dragged into the datapool.

"EXCEL" is dragged into the graph pool first, "Plant@Hand3D" must be dragged to the right of it.

activityDataCSVRGB.csv" must be linked to "EXCEL", i.e. dragged into the same timeslot.
The "[] Draw Edges" checkbox must be selected, as ConnectionNodes can only be created in this mode.
An edge must be drawn between "EXCEL" and "Plant@Hand3D" by dragging an edge from "EXCEL" to "Plant@Hand3D".
Now a ConnectionSettings opens and the "[] Draw Edges" checkbox can be deactivated again.
Within the ConnectionSettings, both Add connection buttons must be selected.
In the two halves of the ConnectionSettings, the configuration menus of the ExchangeProcesses now open, which must be configured as follows:

TODO Image Import

Now the upper left Add transform button must be selected so that a transformation is carried out when exchanging data from "EXCEL" to "Plant@Hand3D".
A menu opens in which the Tabular Data button must be selected.
Now the transformation window has been opened, in which the individual columns of the data set linked to the tool can be edited.
Since all columns are to be edited in the scenario, the upper right Add rule button must be selected 7 times.
From left to right, the dropdowns are to be selected so that each table column is selected once.
The German translations of the table columns are then written into the text fields below the dropdowns.
In both columns of the variables Time and colour, the Add rule buttons below them must be selected once each.
The dropdown pairs that are then created are configured as follows:

TODO Image Import

The transformation window can now be closed by selecting the Apply button.
By selecting the menu Edit-->Execute Toolchain, the scenario can now be started.
In the Executor window, the first step should be started by interacting with the Next Step button.
Microsoft Excel opens and displays the file "activityDataCSVRGB.csv".
The file should not be interacted with in this step.
For a correct transformation, Excel must now be closed again!
After Excel has been closed, the second step should be started.
Plant@Hand3D opens and, depending on the configuration, either the hospital scene is started directly or it must be selected in the StartMenu under "scenes/hospital.pah".
The Examination manager should be selected at the bottom of the application.
The billboard of any patient should now be selected.
In the newly opened lower right window, the Start button should now be selected to open the visualisation tool.
Through an interaction within the visualisation, any time interval can now be selected.
As a result of a selection, a file called "parameters.json is created in the Plant@Hand3D directory, which is of no further interest to the user.
Plant@Hand3D can now be closed and the executor can be used to return to the first step.
Excel opens again, but this time a file called "activityDataCSVRGB_modified was opened, which consists of the selected sub-area.
To sort the data, the Data-->Sort menu of Excel must be opened.
In this menu, the Add-Level button is selected 5 times, after which the variables from sleeping to jogging are selected in the left dropdowns.
The sorting is then carried out by selecting the OK button.
The file must now be saved, after which Excel must be closed again!
The executor can now be used to execute the second step again, whereupon the visualisation can be opened again as in steps 21-24.
The visualisation now shows the sorted sub-area of the total data set and the scenario is completed at this point.

Since some files are overwritten by the scenario, they must be reset for a renewed execution of the scenario:

- On the one hand the "activityDataCSVRGB file.
- Secondly, the visualisation file in Health@Hand, which is located in the path "DIRECTORY_OF_P@H_EXE\Plant@Hand3D_Data\StreamingAssets\hospital\anomaliedata\IGD_DEMO_WEB\activity.html".

These two original files are stored in the resources/files folder of this project.

# Basic structure and flow of ConnectionNodes & ExchangeProcesses

The important classes for enabling the configuration of exchange processes are the following:

ConnectionSlot --> Basically the equivalent of Timeslot. After a timeslot has been created by drag&drop, an invisible connection slot is automatically created behind it.
invisible ConnectionSlot is instantiated behind it. A ConnectionSlot holds 0-n ConnectionNodes.

ConnectionSettings --> Is the window that is created after dragging an edge between two SourceInSlotViews. After creation, it is placed in the corresponding ConnectionSlot.
A ConnectionSettings holds a reference to its source and target tool. The buttons can be used to create ExchangeProcessViews

ExchangeProcessView --> Is the row consisting of the 4 dropdowns that let you define the parameters for Action, Scope, Segmentation and Reuse.
An ExchangeProcess object is only instantiated when a step is changed.

ExchangeProcess --> Based on the ExchangeProcessViews, ExchangeProcess objects are created by the ExchangeProcessCreator.
An ExchangeProcess is structured as follows:

2x SourceInSlot --> Holds a reference to the source and target tool, needed to find the linked records.

Action --> Abstract class from which PlantAtHandSelection and ExcelSorting inherit. Action is primarily there to return the parameters of a performed interaction.

Scope --> Enum which can take the values Parameter, Dataset or Combination. The TransportData is then generated according to the selection.

Quantity --> Interface which is implemented by PlantAtHandDeltaQuantity, FullQuantity, EmptyQuantity and ExcelFullQuantity. Depending on the selection, the data set
of the source tool is returned, or (in the case of PlantAtHandDeltaQuantity) a subset is extracted (based on the parameters read from the action).

Reuse --> Interface implemented by PlantAtHandDeltaModifier and DefaultReuse. Of interest here is the PlantAtHand class, which injects the result of the extraction of delta data into the .html file.
into the .html file that represents the visualisation.

TransportData --> Class which only holds references to the transferred data set and/or the parameter file.

Transformation --> Created after pressing Apply in the transformation menu. A transformation is an abstract class that holds a reference to the name of the table column to be processed.
Depending on the type of transformation selected (Rename = ColumnNameConverter, TimeConversion = TimeConverter, ColourConversion = ColorConverter), the values of the assigned column will be
are processed differently in each case

After the transformations and the ExchangeProcesses have been defined in the respective windows, the toolchain can be started.
Based on the ExchangeProcessViews within the ConnectionSettingsView, the ExchangeProcesses are instantiated.
The generateTransportData() method is then called, which generates the transport data to be transferred based on the variables of the types Action, Scope and Quantity.
transport data to be transferred based on the variables of the types Action, Scope and Quantity. All previously defined transformations are then applied to this transport data.
If the TransportData object of an ExchangeProcess was successfully transformed, the defined reuse is then applied.