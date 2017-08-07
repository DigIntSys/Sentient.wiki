1. Clone the repository. 
2. Set up your SQL server database by selecting the Restore Database option in SSMS and using the bak file in the [Backups](https://github.com/DigIntSys/Sentient/blob/master/Database/Backups/) folder to generate the database.
3. Run [unit tests](https://github.com/DigIntSys/Sentient/tree/master/Tests) to check if assemblies are being loaded and the connection string is properly configured.
4. Build and run the application.

Note: Due to pre-build and post-build scripts, Visual studio Rebuild doesn't work. You should use clean/build for compiling.