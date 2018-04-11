LeaderLib provides a handy method for checking if registered mods are active (provided they've registered an active goal).

To use this method, create an entry for this database with the exact parameters/types:

```
DB_LeaderLib_ModApi_ModIsActive((STRING)_ModName, (STRING)_Author, (STRING)_ActiveEvent, (STRING)_InactiveEvent)
```

### Example:
```
PROC
MyMod_CheckIfNamingWizardIsActive()
THEN
DB_LeaderLib_ModApi_ModIsActive("NamingWizard", "LaughingLeader", "MyMod_Events_OnNamingWizardActive", "MyMod_Events_OnNamingWizardInactive");
TimerLaunch("MyMod_Timers_NamingWizardCheckTimeout", 1000);

IF
StoryEvent(_, "MyMod_Events_OnNamingWizardActive")
THEN
GlobalSetFlag("MyMod_NamingWizardActive");
TimerCancel(MyMod_Timers_NamingWizardCheckTimeout");

IF
StoryEvent(_, "MyMod_Events_OnNamingWizardInactive")
THEN
GlobalClearFlag("MyMod_NamingWizardActive");
TimerCancel(MyMod_Timers_NamingWizardCheckTimeout");

IF
TimerFinished("MyMod_Timers_NamingWizardCheckTimeout")
THEN
GlobalClearFlag("MyMod_NamingWizardActive");
NOT DB_LeaderLib_ModApi_ModIsActive("NamingWizard", "LaughingLeader", "MyMod_Events_OnNamingWizardActive", "MyMod_Events_OnNamingWizardInactive");
```

Using the above set of rules in a story script will set a global flag if Naming Wizard is found to be active. Note that we also use a timer in the event that LeaderLib is missing as well.