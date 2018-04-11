# Opening the Naming Wizard

## For General Text Input:

Call a character event on the player with event name "LLNWIZ_Events_OpenNamingWizard".
	
* Story:
	* `SetStoryEvent(_Player, "LLNWIZ_Events_OpenNamingWizard");`
* Behavior:
	* `CharacterEvent(_Player, "LLNWIZ_Events_OpenNamingWizard")`
	
## For Renaming a Character

Call a CharacterCharacterEvent with the name "LLNWIZ_Events_RenameCharacter".
The first character is the player and the second character is the target.
	
* Story:
	* `CharacterCharacterEvent(_Player, _Target, "LLNWIZ_Events_RenameCharacter");`
* Behavior:
	* `CharacterCharacterEvent(_Player, _Target, "LLNWIZ_Events_RenameCharacter")`

# Setting the Initial Text

If you wish to set the initial starting text for a Naming Wizard session, simply set the string variable "LLNWIZ_InitialText".

* Story:
	* `SetVarString(_Player, "LLNWIZ_InitialText", "StartingText");`
* Behavior:
	* `SetVar(_Player, "LLNWIZ_InitialText", "StartingText")`

# Setting the Target Name
You may wish to have a "target" displayed in the menu (when naming non-characters). To do this, set the variable "LLNWIZ_TargetName" on the player.

* Story:
	* `SetVarString(_Player, "LLNWIZ_TargetName", "TargetName");`
* Behavior:
	* `SetVar(_Player, "LLNWIZ_TargetName", "TargetName")`

The target name is displayed in the Naming Wizard menu like so:
```
Target: TargetName
```

# Visually Overriding the Custom Name
Normally, if the variable "LLNWIZ_CustomName" is set on the target of a renaming, that value is displayed as the current target's name.
Say for instance, the "TargetName" value is set to a character's default name "Lohse", yet Lohse has been renamed to "Cruella de Vil". The target name would be displayed as:
```
Target: Cruella de Vil (Lohse)
```

If you wish to actually override what the custom name displays, you can do so by setting the variable "LLNWIZ_CustomNameOverride" on the player:

* Story:
	* `SetVarString(_Player, "LLNWIZ_CustomNameOverride", "CustomName");`
* Behavior:
	* `SetVar(_Player, "LLNWIZ_CustomNameOverride", "CustomName")`

This value will supersede the actual custom name value without overwriting it.
	
# Completion Events

* LLNWIZ_Events_NamingComplete
	* Called after the dialog ends, when a player chooses to save the text input.
	
* LLNWIZ_Events_NamingCancelled
	* Called after the dialog ends, when a player chooses to _not_ save the text input.
	
# Retrieving the Completed Text

The finalized text is stored on the player character as a string variable called _"LLNWIZ_FinalText"_. Retrieving it is simple:

* Story:
	* `GetVarString(_Player, "LLNWIZ_FinalText", _Text)`
* Behavior:
	* `GetVar(_Text, _Player, "LLNWIZ_FinalText") `
	
# Clearing Saved Session Variables

To clear the previously saved text and flags for a specific player, you can call the event "`LLNWIZ_Events_ClearSessionVariables`":

* Story:
	* `SetStoryEvent(_Player, "LLNWIZ_Events_ClearSessionVariables");`
* Behavior:
	* `CharacterEvent(_Player, "LLNWIZ_Events_ClearSessionVariables")`
	
	
# Retrieving a Character's Custom Name After Renaming

The custom name is stored on the character as a string variable called _"LLNWIZ_CustomName"_. Retrieve it like _LLNWIZ_FinalText_:

* Story:
	* `GetVarString(_Player, "LLNWIZ_CustomName", _Name)`
* Behavior:
	* `GetVar(_Text, _Player, "LLNWIZ_CustomName") `