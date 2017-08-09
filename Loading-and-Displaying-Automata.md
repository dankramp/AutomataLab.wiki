# Loading and Displaying Automata

## Choosing an Automata File
In order to begin using this tool, the first step is to load up an automata to be displayed. There are a few ways to do this from the page header:
1. __Uploading a file__ - The user can upload a file from their local computer that contains the automata data. Any properly formatted .anml or .mnrl file is acceptable and can be drag and dropped into the file selector or chosen manually.
2. __Selecting an ANMLZoo file__ - The user also has the option to select from a built-in list of ANMLZoo automata. Selecting a file from the dropdown menu will automatically load the automata and its corresponding input file (see 'Input Files' for information on the input stream). The last option, "Donut", is a small, custom made automata that is useful for instruction in basic understanding of automata and is not part of the ANMLZoo library.
3. __Loading from URL__ - Any ANMLZoo file can be automatically displayed when the page is loaded via URL queries. Once an ANMLZoo file is selected from the dropdown menu, it is loaded into the URL so it can be reloaded at any time by refreshing the page or following the URL. The syntax for loading a file from the URL as a query is `a=automataName`.

## Automata Constructor Options
When an automata file is loaded, the user is prompted with the "Automata Constructor Options" dialog. This allows the user to add certain optimizations or construction constraints to the automata before displaying. The options have the following behavior:
- __Global Optimization__ - Performs a left minimization of the automata to reduce STEs if possible
- __Remove OR Gates__ - Drops OR gates from the graph as they are only beneficial in certain hardware and the automata functions without them
- __Fan-In Limit__ - *(optional)* The maximum number of incoming connections an STE may have (must be greater than zero)
- __Fan-Out Limit__ - *(optional)* The maximum number of outgoing connections an STE may have (must be greater than zero)
- __Node Position Method__ - The method by which the STEs will be laid out on the screen
  - *Default* - The default hierarchical positioning method
  - *Custom JSON* - Allows the user to upload a custom JSON file containing the graph data - see *Editor Page* for more info

Additionally, if loading an ANMLZoo file via a URL, the construction settings can be automatically added via queries as well. Constructing an ANMLZoo file will append the appropriate construction settings to the URL. The syntax for settings is as follows *(all are optional)*:
- `o=optCode` where optCode is a two-bit number representing the global optimization and OR gate removal in that order. (ex. `o=01` does not perform global optimization but does remove OR gates)
- `fi=#` where '#' is the numerical fan-in limit (ex. `fi=5` applies a fan-in limit of 5)
- `fo=#` where '#' is the numerical fan-out limit (ex. `fo=3` applies a fan-out limit of 3)


The automata file may be changed at any time and will update without page refresh when a new file is uploaded.