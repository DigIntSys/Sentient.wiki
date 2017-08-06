1. Clone the repository. 
2. To use the oxford dictionary api, get the provided public test credentials <a href="https://developer.oxforddictionaries.com/documentation" target="_blank">hera</a>. Just click on an action and copy the app_id and app_key to your app.config file located in the startup project (Sentient).
3. Set up your SQL server database by selecting the Restore Database option in SSMS and using the bak file in the [Backups](https://github.com/DigIntSys/Sentient/blob/master/Database/Backups/) folder to generate the database.
4. Add your connection string to the app.config file (you can use entity frame work update model from database option).
5. Run unit tests to check if assemblies are being loaded properly.
6. Build and run the application.