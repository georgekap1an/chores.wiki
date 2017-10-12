# Introduction
Chores is a simple desktop application to help keep track of recurring chores.  It has some overlap with calendar and to-do list apps, but it's focused on recurring tasks that aren't necessarily appointments (i.e. they should be completed periodically, but not necessarily on certain days and times).   

# Background
I created it for myself originally.  I had more chores than I could keep track of mentally, but none of the existing software tools I tried seemed to solve the problem quite like I wanted.   I used handwritten charts for a while, but that had some limitations, so I wrote Chores.

# User Guide
### Manage Your Chore List
When you launch Chores for the first time, you'll see the main window:

Click the + icon to add your first chore.  A form will pop up to enter the details:

Enter the name of the chore, the frequency in days, and the first due date for the chore.  Then click the "Save" button.

You should now be able to see your chore in the list.  You can continue adding as many chores as needed, just be sure to give each chore a unique name.  The chores in the list will be sorted by due date, so the most urgent items are visible on top.

If you need to delete or change the details for an existing chore, select the chore from the list, right-click, and choose "Edit" or "Delete" from the menu.


### Keep Track of Your Progress
To mark a chore complete, select if from the list, right-click, and choose "Mark Finished".  This will automatically update the due date field to its next value (based on the frequency).  Since the list is sorted by due date, the chore will likely now be pushed toward the bottom.

From time to time, you may need to postpone a chore.  Suppose for instance one of your chores is "Mow the Yard", with a frequency of 7 days.   Further suppose it's very dry one week and the grass doesn't grow much.  In this case, it might make sense to manually defer to a later date.  This can be reflected in the app by simply editing the existing chore and selecting a later due date.

Similarly, you may need to adjust frequencies.  To continue the previous example, perhaps in the fall, you only need to mow once a month.  In that case, you can edit the chore at the beginning of the fall season, updating the frequency from 7 to 30 days.


### Find a Chore
If your list grows long, it may become cumbersome to scroll through the list to find the appropriate chore.  If that's the case, you can always search for a specific chore by clicking the search icon at the top of the window.

### Undo Support
If you make a change to the list by accident, simply click the undo button at the top of the window.

### Keyboard Shortcuts
A number of standard keyboard shortcuts are supported to speed up your workflow.  The following keyboard shortcuts are available in the main window:
* delete : delete the currently selected chore
* ctrl-f : find a chore (click escape to exit search mode)
* ctrl-m : mark as finished the currently selected chore
* ctrl-e / spacebar : edit the currently selected chore
* ctrl-z : undo the last change
* ctrl-n : create a new chore
* ctrl-q / ctrl-w : close the application
* ctrl-s : save (data is saved to disk automatically when application is closed)
* arrow up/down: page up/down : browse the list

The dialog window to add or edit chore details also supports some shortcuts for faster entry.  The tab key can be used navigate from field to field.   When entering the frequency, you can enter the exact value using the keyboard, or you adjust the value using the keyboard: arrow up/down adjusts the value by 1 day; page up/down adjusts the value by 7 days.

### Your Data
The app saves the data for your chore list under ~/.chores.   It's serialized in a simple, human-readable format (Gtk Keyfile).  If you ever need to backup/migrate/export/manually edit the data, it should be relatively easy.



 
