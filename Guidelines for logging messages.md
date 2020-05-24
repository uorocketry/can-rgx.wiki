The goal of this document is to establish some general rules/guidelines to follow when logging a message. When possible, some of these rules may be enforced by the software.

# Overview

The **logging** library from Python is used for all logging messages, let it be informational or error messages. There is essentially two parts of the logging system that are important for this document: the part of code creating these logs, and the code showing these logs to the user in the GUI. Both the RPi and the Laptop can create a log message.

When showing these logs to the user, there is again two parts. First, there is the actual log shown to the user in a window, and the log can be colored depending on its [severity](#logging-level). Second, when received, a log can update the status indicator in the control window.

![Logging Window](images/logging.png)
*Example of the Logging Window*

![Status Indicator](images/status.png)
*Example of the Status Indicator*

# Logging level

The **logging** library has several logging levels to choose from, with each level representing a different severity of the issue.

Level | When to use | Color in Log Window | Color in Status Indicator
:---: | :---: | :---: | :---:
DEBUG | Made to provide extra information to the user in the event of an issue. Will be logged to a file or shown to the user only when needed. | Black, when enabled | Green, when enabled
INFO | Use sparingly. Provide reinsurance to the user that the software is working correctly by logging main events. | Black | Green
WARNING | Event may or may not affect the experiment. | Blue | Blue
ERROR | Event will definitely and gravely affect the experiment, let it be collecting information or controlling a component. | Red | Alternating between red and white