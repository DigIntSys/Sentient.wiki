1. Clone the repository. 
2. To use the oxford dictionary api, you need to register to get the credentials [here](https://developer.oxforddictionaries.com/documentation). After getting the credentials add the app_id and app_key to your [app.config](https://github.com/DigIntSys/Sentient/blob/master/Sentient/App.config).
3. Set up your SQL server database by selecting the Restore Database option in SSMS and using the bak file in the [Backups](https://github.com/DigIntSys/Sentient/blob/master/Database/Backups/) folder to generate the database.
4. Add your connection string to the app.config file (you can use entity frame work update model from database option).
5. Run unit tests to check if assemblies are being loaded and the connection string is properly configured.
6. Build and run the application.