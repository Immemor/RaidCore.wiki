#How to use Logs

This page explain how to retrieve log from the WildStar game, and how to analyze them under a google sheet document.

Example: https://docs.google.com/spreadsheets/d/17MY1aoLPQ9HPUc0m_gio57MVgXDdDYUjQZTC0ku4KRg/edit#gid=0

[![LogUnderGoogleSheet](http://img11.hostingpics.net/pics/317344LogUnderGoogleSheet.png)](http://hpics.li/b1f17e8)

##1. Explanation about the Log mechanism

When RaidCore is activated, every events from carbine will be recorded in an array. In others words, each event is saved and processed after. The time (or cpu load) requested to add an entry in an array is low, so the player will not be disturb during the encounter.

For each entry added in the array, the current game time will be associated. To ease the readability, the time when the player entering in combat is saved too. When log will be dump later, the date difference will be used.

##2. Retrieve Log from Game to Clipboard

When you combat is ended (by wipe or boss killed), you will be able to retrieve log trough few commands.

First, open the Log windows manager, with: **/rclog**
A windows will be opened, and you have to click on "**Get Log**".
At this moment, the Array have been printed in this windows, and data are ready to be export through a new button.

If you want export the array to the clipboard, you have to click many times the Copy button.
Between each click, you have to Paste your clipboard in somewhere (a text file).

When you have totally copied to the clipboard, the Copy button will disappear.

As this moment, in your text file, you have retrieved log under the JSON format.

##3. Convert the clipboard to google sheet document

Obviously, google don't take a JSON format directly. You have to convert JSON to CSV, with http://www.convertcsv.com/json-to-csv.htm.

When you have converted your file under CSV format, you can import this last under a google sheet.

##4. Analyze Log in google sheet

With a google sheet, you can easily filter entry with a regular expression.

For that, you can add on last column of the first entry, this formula:
```
=ARRAYFORMULA(REGEXMATCH(C3:C,E2))
```
Note: You have probably to adapt the index C3 or E2