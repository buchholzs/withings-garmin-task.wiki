This guide shows you the task I have created in the Windows 10 task scheduler. This task syncs the weight from Withings to Garmin every Sunday at 4 o'clock.

First, start the task scheduler (sorry, German only). You see the following picture:
![Task scheduler](https://github.com/buchholzs/withings-garmin-task/blob/master/Images/TaskScheduler.png?raw=true)

In the folder "Aufgaben", I have created the task "Withings Sync". It is scheduled to run every Sunday at 4 o'clock.
Here are the task settings I used:
# Allgemein
![Allgemein](https://github.com/buchholzs/withings-garmin-task/blob/master/Images/Allgemein.png?raw=true)
# Trigger
![Trigger](https://github.com/buchholzs/withings-garmin-task/blob/master/Images/Trigger.png?raw=true)
# Aktionen
![Aktionen](https://github.com/buchholzs/withings-garmin-task/blob/master/Images/Aktionen.png?raw=true)
# Aktion bearbeiten
![Aktion bearbeiten](https://github.com/buchholzs/withings-garmin-task/blob/master/Images/AktionBearbeiten.png?raw=true)
# Bedingungen
![Bedingungen](https://github.com/buchholzs/withings-garmin-task/blob/master/Images/Bedingungen.png?raw=true)
# Einstellungen
![Einstellungen](https://github.com/buchholzs/withings-garmin-task/blob/master/Images/Einstellungen.png?raw=true)
# Verlauf
![Verlauf](https://github.com/buchholzs/withings-garmin-task/blob/master/Images/Verlauf.png?raw=true)

The task is executed on its schedule, but you can select it in the task scheduler and run it manually.
If there are problems executing the task, look in the tab "Verlauf" and in the log file (sync.log).

