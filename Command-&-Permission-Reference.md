# Command & Permission Reference 
CmdCalendar - Developed by Simon_Flash  
Current to Version 1.1.0  

***

## Command List
`/CmdCal`: Opens the in-game command documentation  
`/CmdCal CreateTask <Name> <Type>`: Creates a task named `Name` of type `Type`  
`/CmdCal DeleteTask <Name>`: Deletes a task named `Name`  
`/CmdCal EditTask <Name> <Variable> <Value>`: Changes the `Name` task's `Variable` attribute to `Value`  
`/CmdCal ShowTask <Name>`: Shows detailed information about the task named `Name`  
`/CmdCal StartTask <Name>`: Activates the task named `Name`  
`/CmdCal StopTask <Name>`: Halts the task named `Name`  
`/CmdCal TaskList <Opt-Status>`: Shows basic information about all tasks, or tasks with the specified status  

`/CmdCal Debug <Subcommand>`: Runs a debug command - do not attempt to use unless you know what you're doing! 

***

## Permission List
`cmdcalendar.base`: Gives access to `CmdCal` (required)  
`cmdcalendar.run`: Gives access to task activation commands  
->`cmdcalendar.run.start`: Gives access to `StartTask`  
->`cmdcalendar.run.stop`: Gives access to `StopTask`  
`cmdcalendar.tasks`: Gives access to task administration commands  
->`cmdcalendar.tasks.create`: Gives access to `CreateTask`  
->`cmdcalendar.tasks.delete`: Gives access to `DeleteTask`  
->`cmdcalendar.tasks.edit`: Gives access to `EditTask`  
`cmdcalendar.view`: Gives access to task viewing commands  
->`cmdcalendar.view.tasks`: Gives access to `ShowTask`  
->`cmdcalendar.view.list`: Gives access to `TaskList`  

`cmdcalendar.debug`: Gives access to `Debug`  

***

## Shorthand Notation
CmdCalendar contains a variety of aliases to make it easier to quickly edit tasks in game. Though these are meant to make using the plugin easier, it also opens up doors for issues from a mistype (which is why debug commands do not have a shorthand). Use the aliases you feel comfortable with!

`/CmdCalendar`, `/CmdCal`, `/cc`  
`CreateTask`, `Create`, `ct`  
`DeleteTask`, `Delete`, `dt`  
`EditTask`, `Edit`, `et`  
`ShowTask`, `Show`, `st`  
`StartTask`, `Start`, `on`  
`StopTask`, `Stop`, `off`  
`TaskList`, `Tasks`, `tl`  

Additionally, task variables also have shorthand aliases.

`Command`, `Cmd`, `c`  
`Description`, `Desc`, `d`  
`Interval`, `Int`, `i`  
`Name`, `n`  
`Schedule`, `Sched`, `s` (This is the task `Schedule`)  
`Scheduler`, `Sched`, `s` (This is the task `Type`)  

***

## CmdCal
Usage: `/CmdCal`  
Permission: `cmdcalendar.base`  

The in-game documentation of CmdCalendar is, simply put, your best friend for quick references to commands, permissions, usage, the works. `CmdCal` is the base command for CmdCalendar, meaning that any player using the plugin **must** have the permission for it.

***

## CreateTask
Usage: `/CmdCal CreateTask <Name> <Type>`  
->`Name` is the name of the CmdCalendar task  
->`Type` is the type of the CmdCalendar task [Interval or Scheduler]  
Permission: `cmdcalendar.tasks.create`  

Creates a task named `Name` of type `Type`. The task `Name` must be unique from all others tasks, and should be fairly descriptive - if you need a more advanced explanation of what the task does, use the task `Description`. It is highly recommended to use names that are [HOCON unquoted strings](https://github.com/typesafehub/config/blob/master/HOCON.md#unquoted-strings).

A newly created task will have a status of `Error`. This is because the two required variables, command and either the interval or schedule (depending on the task `Type`), have not been set.

For questions regarding the task `Type`, see the associated Wiki page.

***

## DeleteTask
Usage: `/CmdCal DeleteTask <Name>`  
->`Name` is the name of the CmdCalendar task  
Permission: `cmdcalendar.tasks.delete`  

Deletes the task named `Name` from the task list and config. Tasks may not be deleted if they are active to prevent any error caused by partially executed tasks.

***

## EditTask
Usage: `/CmdCal EditTask <Name> <Variable> <Value>`  
->`Name` is the name of the CmdCalendar task  
->`Variable` is the variable of the task to be changed [Command, Description, Interval, Name, Schedule]  
->`Value` is the new value of the variable being set  
Permission: `cmdcalendar.tasks.edit`  

The primary command for setting or changing variables of a task. Each variable has its own format, and CmdCalendar has checks to ensure the value meets the required format before changing the variable itself.

### Command
Usage: `/CmdCal EditTask <Name> Command <Value>`  
->`Name` is the name of the CmdCalendar task  
->`Value` is the command being set (with or without the preceding `/`)  
Permission: Same as parent  

The task `Command` is the main functionality of CmdCalendar and is the command to be executed when the task runs. The command is always sent through Console, so those that must be run by a player (ex. SetHome) may not be used. It is currently only possible to run one command per task, though a new plugin is in the works that will remedy this.

Due to the way Sponge handles commands, there is no way to ensure that the task `Command` will run properly without actually running it on the server. As such, commands may be set to tasks that will not execute properly - it is up to you to ensure that a command does exactly what you intend prior to setting it.

CmdCalendar does, however, have a check to see if the command is forbidden by the blacklist before setting it as the task `Command`. For more information regarding the blacklist, see Getting Started.

### Description
Usage: `/CmdCal EditTask <Name> Description <Value>`  
->`Name` is the name of the CmdCalendar task  
->`Value` is the description being set  
Permission: Same as parent  

The task `Description` is simply whatever helps you to remember what that task does, and is only shown through `ShowTask`. It is highly recommended to add a description to your task, but not required.

### Interval
Usage: `/CmdCal EditTask <Name> Interval <Value>`  
->`Name` is the name of the CmdCalendar task  
->`Value` is the interval being set (must be a postitive integer)  
Permission: Same as parent  

The task `Interval` may only be set for Interval tasks and is the number of seconds between when the task runs. For more information on what denotes an acceptable interval, see Interval Tasks.

### Name
Usage: `/CmdCal EditTask <Name> Name <Value>`  
->`Name` is the name of the CmdCalendar task  
->`Value` is the new name being set (must not already exist as a task)  
Permission: Same as parent  

The task `Name` is the most basic descriptor of the task and should represent the basic function of that task. Because the name is used as the identifier for the task, the name must be unique to each task and may not include spaces. As mentioned above, it is recommended to choose names that are considered [HOCON unquoted strings](https://github.com/typesafehub/config/blob/master/HOCON.md#unquoted-strings).

### Schedule
Usage: `/CmdCal EditTask <Name> Schedule <Value>`  
->`Name` is the name of the CmdCalendar task  
->`Value` is the schedule being set (must be a valid schedule)  
Permission: Same as parent  

The task `Schedule` may only be set for Scheduler tasks and is the format that encodes when the task runs. For more information on what denotes an acceptable schedule, see Scheduler Tasks.

***

## ShowTask
Usage: `/CmdCal ShowTask <Name>`  
->`Name` is the name of the CmdCalendar task  
Permission: `cmdcalendar.view.tasks`  

Displays a list of information about a task, particularly it's variables and their values in addition to the task `Status`. If the status is locked to `Error`, it means that one of the variables is either not set or was incorrectly configured.

***

## StartTask
Usage: `/CmdCal StartTask <Name>`  
->`Name` is the name of the CmdCalendar task  
Permission: `cmdcalendar.run.start`  

Starts a task as long as the task is not already running and the task `Status` is not locked to `Error`.

***

## StopTask
Usage: `/CmdCal StopTask <Name>`  
->`Name` is the name of the CmdCalendar task  
Permission: `cmdcalendar.run.stop`  

Stops a task as long as the task is running.

***

## TaskList
Usage: `/CmdCal TaskList <Opt-Status>`  
->`Name` is the name of the CmdCalendar task  
->`Opt-Status` is an optional task status [Active, Halted, Error]  
Permission: `cmdcalendar.view.list`  

Displays a list of all tasks, their `Type`, and their `Status`. If a status is provided, it will only display tasks who's `Status` matches the given status. Tasks that have a concealed status may only be viewed through the debug command `ListConcealed`.

***

## Debug
Usage: `/CmdCal Debug <Subcommand>`  
->`Subcommand` is the debug command [ListConcealed, LoadConfig, ReloadTasks, SaveConfig, StopAll, Unconceal]  
Permission: `cmdcalendar.debug`  

Debug commands for actions upon groups of tasks and are intended only for emergency purposes. If you are unsure exactly what a debug command does and whether it's the appropriate time to use it, it is recommended to avoid using any debug commands.

### ListConcealed
Usage: `/CmdCal Debug ListConcealed`  
Permission: Same as parent  

Displays a list of all concealed tasks.

### LoadConfig
Usage: `/CmdCal Debug ListConcealed`  
Permission: Same as parent  

Loads the config file into the server. This will sync the in-game data to the data stored in the config and will delete unsaved data. There must be no active tasks to use this command.

### ReloadTasks
Usage: `/CmdCal Debug ReloadTasks`  
Permission: Same as parent  

Stops all active tasks, refreshes their status, then starts any tasks with an active status. This command should not be used unless a major error has occurred.

### SaveConfig
Usage: `/CmdCal Debug SaveConfig`  
Permission: Same as parent  

Saves the config file from the server. This will sync the data stored in the config with the in-game data and will overwrite data in the config.

### StopAll
Usage: `/CmdCal Debug StopAll`  
Permission: Same as parent  

Stops all active tasks.

### Unconceal
Usage: `/CmdCal Debug Unconceal`  
Permission: Same as parent  

Converts any concealed tasks into unconcealed tasks with the same status.

***
