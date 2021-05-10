

# Main Menu

![Main Menu UI](TODO)

# Toolchain Editor
The Editor consists of three storage areas:

1. The **Toolpool** holds all visual analytics tools that are imported to.
2. The **Graphpool** - is used as a creation interface for analytical process graphs.
3. The **Datapool** - allows data sources to be imported by drag and drop.

![Editor UI](TODO)

## Basic Interaction

To provide a natural user experience, Anyproc is largely based on drag and drop interaction. For example, visual analytics tools and data sources can be simply dragged into the corresponding containers to use them for the further design process. To create analytical processes, content from the toolpool or datapool can be dragged and dropped into the graphpool. This creates a new GlobalGraph. A GlobalGraph consists of several timeslots, each of which can contain several elements. These elements can be either individual tools or data sources. The available timeslots can be used to define individual processing steps in the analytical process. Created graphs can be saved and loaded via the top menu. The ExecutorView can also be started there.

## Top Menu

![Top Menu UI](TODO)

## Rightclick Options

![Rightclick Options UI](TODO)

# Toolchain Executor
The Executor is called up via the top menu. This opens a new window for processing the created graph. The user can work through the graph step by step by using the buttons at the bottom.

![Executor UI](TODO)

# Settings
The settings offer the option to set global parameters. In the future, these will also include cross-application parameters such as scales, colour tones, etc.

![Settings UI](TODO)