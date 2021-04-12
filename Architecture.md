# The Editor
The EditorUI consists of three storage areas:

Toolpool - allows executable programmes to be imported via drag and drop. However, simple files can also be used for testing.
Datapool - allows data sources to be imported by drag and drop.
Graphpool - is used as a creation interface for analytical process graphs.

To create analytical processes, content from the toolpool or datapool can be dragged and dropped into the graphpool. This creates a new GlobalGraph. A GlobalGraph consists of several timeslots, each of which can contain several elements. These elements can be either individual tools or data sources. The available timeslots can be used to define individual processing steps in the analytical process. Created graphs can be saved and loaded via the top menu. The ExecutorView can also be started there.

# The Executor
The ExecutorView is called up via the top menu. This opens a new window for processing the created graph. The user can work through the graph step by step by using the buttons at the bottom.

# Settings
The settings offer the option to set global parameters. In the future, these will also include cross-application parameters such as scales, colour tones, etc.