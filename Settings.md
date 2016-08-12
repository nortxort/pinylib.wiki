##Pinylib settings
Pinylib comes with some basic settings, these can be found on line [19](https://github.com/nortxort/pinylib/blob/master/pinylib.py#L19) in pinylib.py
The default settings should work in most cases, but you can change them as you see fit.

**swf\_version** - The current swf file that tinychat uses. To get the version number you can go in to any room and do the command `/version` the chat will respond with something like:
**You are running TinyChat version 1.0.0.0669.** the swf version is the last 4 digits. So in this case its 0669

**chat\_logging** - Enable/disable chat logging. Enabling this will log all chat events to a file. Chat events are when someone joins, leaves, sends a message and so on. The default location for logs is files/roomname/logs/

**debug\_mode** - Setting this to True will show additional info and errors in the console.
**NOTE:** *If chat\_logging is set to True, then this information will also be in the chat log.*

**debug\_to\_file** - This is not to be confused with chat\_logging or debug\_mode. Setting this to True, will log information from core files in pinylib and it's sub modules. The name of the debug file can be set with *debug\_file\_name*. The location of this log will be in the root directory. It is not recommended to leave this set to True for a long periode of time, as this file can get rather big. **NOTE:** *It is only possible to use this, if you are running pinylib.py as the main file. If you plan on subclassing pinylib.py, then you must create a logger inside your subclass.*

**console\_colors** - Setting this to True, will use colors in the console for different events that may occur in the chat.

**enable\_auto\_job** - Just like using a browser, this will fetch a file from tinychat's server every 5 minutte. It is recommended to set this to True, as it could help keep the client alive.

**use\_24hour** - The time format for the console and chat logs.

**reset\_time** - This has no effect when running pinylib.py as main. 

**reconnect\_delay** - In the event that pinylib should encount an error it can not recover from, pinylib will try to reconnect when this time has elapsed. The time is in secconds. This time will increase everytime a reconnect is done, however should the time get larger then 30 minuttes, then the time will be reset to it's original time.

**auto\_job\_interval** - The time interval for *enable\_auto\_job*. The time is in seconds, and the default value is 300 (5 minuttes).

**debug\_file\_name** - The file name of pinylib's debug log. *See debug\_to\_file above.*

**config\_path** - The path where pinylib should create room folders. Inside the room folder is also where the log files are found.