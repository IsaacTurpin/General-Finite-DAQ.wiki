# Requirements
* Developed in LabVIEW
* Acquire finite data from multiple channels
* Display the acquired data on a graph
* Feature the ability to configure the acquired data - options to set the sample rate and number of samples so user has control
* Have the ability to save the data acquired to multiple different file types - txt, csv, tdms
* Capability to read data from an existing file and display it on the graph
* Feature the ability to copy data and graph image to clipboard
* Include the option of basic data analysis - for example, the mean average of the data
* Be able to clear the data on the graph
* Be able to reset the configuration settings of the analysis to default values
* Full application polish - include tool tips, keyboard shortcuts, and unique run time menu
* Full application deployment - executable build and installer to install executable and dependencies to any machine

# Design

## Front Panel (User Interface)
The front panel should have a clear and visually consistent style and look with every component being an 'NXG style' component in LabVIEW. To keep consistent, all buttons should be the same size and be spaced as appropriate for the cleanest visual aesthetic. The front panel should be split into three sections, core controls, graph, and additional controls. 

Core controls should be located on the left hand side as buttons:
* Configure data button - This should trigger a pop up box where users can select the channel(s) of data from the DAQ device, select the number of samples they want to collect, select their desired sample rate, select the minimum and maximum voltage values for their hardware. There should be buttons for them to 'ok' their changes or to cancel them. Having this in it's own pop up dialog box avoids clutter on the front panel. The dialog box will close once the user presses ok or cancel.
* Acquire data button 
* Save data to file button - accompanied by a select file type dropdown menu
* Read data from file button
* Analyse data button 
* Clear graph button
* Reset configuration settings button

The graph should be the most prominent feature, taking up the largest section of the front panel and being the focus of the users' attention. The graph should take up the middle and right side of the front panel, with a small gap between the leftmost point of the graph and the right most point of the buttons on the left side of the front panel. This should be a clear separation of ease of reading but not leave a large blank space.

Underneath the graph should be the section containing the additional controls:
* Copy graph image button
* Copy graph data button
* Actual sample rate indicator

There should be a unique run time menu and tool tips as outlined in the requirements. The run time menu should include:
* File option - opens dropdown where user can save and quit (separated by a delimiter so users don't accidently quit app)
* Data option - opens dropdown menu for all data operations: configure data, acquire data, and analyse data
* Settings option - opens dropdown where users can select to clear graph or reset configuration settings

Every component on the front panel should also feature a tool tip so when the user hovers their mouse over a button they get a brief description of its functionality to ensure user clarity.

## Block Diagram (Code)
The program will be made using an event driven structure combined with a state machine. This is because the program uses buttons to control everything, with each button needing to trigger a different state, meaning an event driven structure is the most appropriate programming paradigm to use. This will be far more efficient than polling for each value change.

To make the event based state machine I will need to use a case structure containing all the possible states, inside of a while loop. One of these cases will need to be a case made to wait for an event, this case will contain an event structure and select the next state to transition to accordingly. The flow of the program will result in this case always being returned to (unless application stopped), ready for the next event to occur.

States and flow:
* **Initialise state** - Initialises the starting data for the application - transitions to **Update user interface state**
* **Update user interface state** - Updates the user interface - transitions to **Wait for event state**
* **Wait for event state** - Waits for an event from the event structure then transitions to _**the relevant state**_
* **Configure data state** - Handles the configuration of the acquisition - transitions to **Wait for event state**
* **Acquire data state** - Handles the data acquisition - transitions to the **Update user interface state**
* **Reset Config data state** - Transitions to the **Initialise state**
* **Clear data state** - Clears the data on the graph - transitions to the **Update user interface state**
* **Analyse data state** - Calculates the mean of the data - transitions to the **Wait for Event state** 
* **Save data file state** - Saves data to a file - transitions to the **Wait for event state**
* **Open data file state** - Opens a data file - transitions to **Wait for event state**
* **Error state** - Displays an error message if an error occurs - transitions to **Stop state**
* **Stop state** - Stops the application

To keep the code tidy, modular, and reusable, each state will call a separate VI to handle all functionality.


# Testing
* Unit test - Event driven state machine functionality, manual unit test. Test each button takes you to the correct case.
* Unit test - Acquire Data VI, verify sample rate output is within acceptable range.
* Unit test - Acquire Data VI, verify Data out array is the correct size.
* Unit test - Configuration Dialogue Box VI, verify Configuration Settings out are the expected values.
* Unit test - Configuration File Path Constant VI, verify the file path is the expected value.
* Unit test - Recovery File Constant VI, verify the file path is the expected value.
* Unit test - Data File Directory Constant VI, verify the file path is the expected value.
* Integration test - Test each SubVI as it is added within each case.
* System test - Test the system as a whole and validate that the program works as expected.
* User Acceptance test - Test the software to ensure the user requirements are all met.

# Deployment
This application will include a build '.exe' file, as well as having an installer to install the build and dependencies to any machine. 
