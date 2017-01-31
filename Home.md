GenericSettingsLoader

The GenericSettingsLoader library is intended to be used like this!

SettingsHandler<T> is the main class.

```
public class MyApplicationSettingsItem
{
        public string MyField;
}

public class MyApplication
{
        private SettingsHandler<MyApplicationSettingsItem> mSettings;

        public MyApplication()
        {
            // Initializa Settingshandler
            // This will Open or create MyApplication.ini
            mSettings = new SettingsHandler<MyApplicationSettingsItem>(Path.Combine(
                Environment.GetFolderPath(
                    Environment.SpecialFolder.ApplicationData), 
                    "MyApplication\\MyApplication.ini"));

            // After Construction mSettings.Settings contains the 
            // specific object and lets say
            mSettings.Setting.MyField ="Hello World!";
            
            // Commit is for now Manual and is done like this
            mSettings.Commit();

            // So the next time MyApplication is Constructed 
            // Settings.MyField will have the value of "Hello World!"
        }
}
```
Thats it!

There are tons of possible features where automatic commit on "Property Change Notification" is the most obvious i think...

This is my first Git Repo and GitHub publish so tell me if I got something wrong! :)

/T