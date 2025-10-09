
<img width="750" height="203" alt="Updates   Versions Spanish Startup" src="https://github.com/user-attachments/assets/92098d34-abea-449c-901a-33db52a6005a" />


# Updates and Versions

If you start FooocusPlus with "run_FooocusPlus.bat" or most of the other optional files from FooocusPlus/UserDir/batch_startups, the program will automatically update. For most people this is probably the best option because your program will stay current with the latest bug fixes and new features. But due to a lack of reliable or affordable Internet access or for security concerns, "run_FooocusPlus_without_update.bat" provides another choice.

To convert one of the optional startup files to operate in the "no-update" mode, first copy the batch file you want to the FooocusPlus directory and then open it with a text editor such as Windows Notepad. In this example we are going to edit "run_FooocusPlus_español.bat" so that it will not auto-update:

> @echo off

> :: Please copy this file to the FooocusPlus directory to run it

> python_embedded\python.exe -s FooocusPlusAI\entry_**_with_**_update.py --language es  %*

> pause****

To disable auto-updates, change "entry_with_update" to "entry_without_update", as follows:

> @echo off

> :: Please copy this file to the FooocusPlus directory to run it

> python_embedded\python.exe -s FooocusPlusAI\entry_**_without_**_update.py --language es  %*

> pause

<img width="750" height="203" alt="Updates   Versions Spanish Startup No Update" src="https://github.com/user-attachments/assets/4a2bbed2-4e44-4d03-acb3-0d0271e78489" />

## The Version and Hotfix System

FooocusPlus uses a system of Version identification based on a three groups of digits followed by a Hotfix extension. For example,
> FooocusPlus 1.0.7.09
means the program is running with Version 1.0.7 and Hotfix 9.

Program versions are planned releases that contain several more or less significant changes, usually combining new features with bug fixes. Each version is also described as a "Project", as listed [here](https://github.com/DavidDragonsage/FooocusPlus/projects?query=is%3Aopen).

Hotfixes are small, interim and unplanned releases containing from one to three new items. Hotfixes contain bug fixes and/or minor new features.

The versioning system is tracked in the [FooocusPlus log](https://github.com/DavidDragonsage/FooocusPlus/blob/main/fooocusplus_log.md). When running FooocusPlus, a link to this log file is provided at the bottom of the Extras tab, underneath System Information.

<img width="510" height="274" alt="System Information" src="https://github.com/user-attachments/assets/0c3f7a3a-4ceb-4c05-90c6-724ef5b5a19d" />

## Updating Messages

When an automatic updates occur there are status messages, both in the console window and the user interface. While the log holds complete information on the update, these multilingual update messages provide a one line summary of the changes, as shown in the somewhat fictitious example below:

<img width="812" height="536" alt="Update Info" src="https://github.com/user-attachments/assets/b48d4e89-8086-4aa0-a007-c40edf98457f" />
<img width="634" height="198" alt="Update Console Info" src="https://github.com/user-attachments/assets/46ed9cfd-45b7-407e-8d08-07e27ba65db5" />


## What if Automatic Updating Fails?

There may be times when for reason or another, FooocusPlus cannot auto-update and fails with an error. If this happens try restarting the program and see if if fails again. If there is still a failure, it is worth opening a Bug Report in the [Issues section](https://github.com/DavidDragonsage/FooocusPlus/issues) or if you are a Facebook user, visit the [Pure Fooocus](https://www.facebook.com/groups/fooocus) group.

If you are reasonably sure that the problem is with the updating system - especially if the failure is almost immediate - current users can try installing this [Program Archive](https://huggingface.co/DavidDragonsage/FooocusPlus/resolve/main/support/FooocusPlusAI.7z). The file only contains the FooocusPlus coding and not the supporting model files. This archive is only 671MB in size and typically downloads in less than a minute.

<img width="1576" height="999" alt="Updates   Versions Program Archive" src="https://github.com/user-attachments/assets/ec394225-4a1f-43a0-b5bd-91ce079168f6" />



