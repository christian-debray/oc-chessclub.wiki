# Execution workflow overview

The program execution workflow is controlled by a main controller, and follows cyclic pattern. Each cycle corresponds to the execution of 1 command. The diagram below illustrates the cyclic execution of the program:

![Overview of the execution workflow](https://github.com/christian-debray/oc-chessclub/wiki/diagrams/MVC-execution-flow-overview.svg)  
_Illustration of the execution workflow, using the command pattern in an MVC architecture_

### Description of the cycle:

- receive(): The main controller receives and stacks commands issued by the views and produced by the dedicated controllers.
- The main controller pops the top-most command found in its commands stack.
- execute(): The main controller executes the command found in the stack
- launch(): Most commands require a specialized controller. The main controller instanciates (loads) the dedicated controller and injects references to required repositories.
- The dedicated controller pilots the business logic, calling the business objects delivered by the repository. Data is updated if needed.
- The controller produces the resulting views, but also the commands to proceed to the execution next steps.
- The view binds the commands with user events
- view(): the view is stacked by the main controller
- render(): the main controller renders all the views produced during the execution of the current command.
- receive(): Eventually, the user triggers an event that issues a new command to the main controller.

The main controller keeps running the main loop until no more commands are found.

