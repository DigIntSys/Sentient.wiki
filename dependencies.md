Sentient is currently loading [assemblies dynamically](https://github.com/DigIntSys/Sentient/Sentient/Factory), which can cause dependency problems if you use external packages.
To solve this issue, either reference these packages directly in the startup project, add them to the loading process, or implement a new node [factory](https://github.com/DigIntSys/Sentient/Resources/Interfaces/IFactory).

To add new nodes using the current compilation process, you need to reference the assemblies in the appropriate [text](https://github.com/DigIntSys/Sentient/Resources) files.