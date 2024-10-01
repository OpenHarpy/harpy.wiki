## How does it work?

Harpy has a few components working together to provide a parallel execution experience:

1. **Client Engine** - This is the driver for the user. It is the entry point for the user to interact with the Harpy engine. The client engine handles the session and the task-sets that are submitted to the engine.
    - The client engine uses gRPC to communicate with the python client and with other components of the system and it can be executed either in the same machine as the python REPL or in a different machine all together.
2. **Remote Runner** - This is the component that actually runs the tasks. The remote runner gets commands directly from the client engine (via gRPC) and executes the controls the execution of the tasks reporting back progress as it goes.
    - Although the remote runner is designed to be run on a different machine, it can also be run on the same machine as the client engine mainly for testing purposes.
3. **Resource Manager** - This component is responsible for managing the resources that are available to the client-engine. It serves as a "catalog" of the resources that are available to the client engine and it is responsible for allocating resources to the client engine.
    - The resource manager will use diferent providers to allocate resources (This will be explained in a different section and it is still a WIP).

---

DOC WIP