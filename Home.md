## Welcome to the MDBookMark wiki!
MDBookmark is a small utility that lets you create a bookmark directory (with icons etc) for each virtual desktop that you use.
It is intended to remind you at what you were doing and quickly go to related locations on disk or on the web.`<br>`
![](https://github.com/Hans-van-B/MDBookMark/blob/master/Img/Screenshot_2023-03-02_184106.png?raw=true)

***
### Shortcuts to folders
The bookmark view does not allow you to browse, this is to prevent loosing focus to the bookmark folder.
So if you want to store shortcuts to folders, you need to add "explorer" before the path:
explorer [FolderName]

***
### The MDBookmark window is outside the visual display area
If the window is outside the display area, for instance after connection to a different display setup, then you can repeatedly click the MDBookmark icon on the task bar. This will reset the window location.
_Please note that when you do this, and another app that has the same function is active, then that app is also repeatedly activated and you will reset the window location of both apps._

***
### WOW Starting MDBookmark

* Copy the program to somwhere on your C drive, for instance: C:\App\MDBookmark\.
* Start it
* Pin it to the taskbar
* Close it
* Edit the icon on the task bar and add the switch --lfm=1
* Start an instance of MDBookmark on each virtual desktop and select the corresponding tab

_lfm stands for log file mode, this switch adds an appendix to the log file name.
By doing this each MDBookmark instance writes to it's own log file._