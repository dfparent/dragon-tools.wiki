<h1>What is Memory for Macros?</h1>
<p>
Memory for Macros is a utility application that remains resident in memory as a COM server.  VB code like KnowBrainer macros can access this application by creating an object reference to the Memory for Macros application.  The Memory for Macros application automatically starts the first time a macro creates a reference to it and remains running until commanded to unload or at user log off.  
</p>
<p>
Memory for Macros does two main things:
<ul>
<li>keeps in memory any number of "dictionaries" which contains 1 or more entries that can be accessed by macros.  The dictionaries are initially loaded from data files and are kept in memory as long as Memory for Macros is running.  Changes to the dictionaries can be made to the files on disk and will be available to macros the next time Memory for Macros is reloaded.  Alternatively, dictionaries can be changed by macros in real time and those changes can be then saved to disk in real time.  This is very powerful functionality that can give macros access to data shared across macro runs.  This data can keep state or remember settings or can access large collections of data without having to reload the data with each macro run, providing a performance benefit.</li>
<li>provides a way to execute commands in a delayed fashion.  This can be useful when you have a macro does not seem to want to execute steps in proper order.  This is especially true when Dragon does not seem to want to execute a command until after the macro process finishes.  When you have multiple of these types of commands that you want to run from the same macro, you need the Memory for Macros Delayed Commands. For example, sometimes multiple HeardWord commands in the same macro don't seem to run in proper order.  When inserting Wait statements doesn't solve the problem, the Memory for Macros delayed commands most likely will.  You can also use this function to have commands repeat a specified number of times.</li>
</ul>
</p>

<h1>How do I run Memory for Macros?</h1>
<p>
Memroy For Macros is started when VB code instantiates it like this:
<pre>
dim memoryApp As Object
memoryApp = CreateObject("MemoryForMacros.Application")
</pre>
Note that the memoryApp object will not have any intellisense because it is typed as Object.
</p>
<p>
Chances are you will never need to do this, though, because the cache.bas file has helper functions that take care of the loading details and make it very easy to access dictionaries without worrying about the Memory For Macros object.  Simply using one of the helper functions will load Memory For Macros if necessary.  If these helper functions don't work for you and you feel adventuresome, you can browse through the comments of the Memory For Macros source code for interface specifics and create your own references.
</p>
<p>
Most of the time you can access Memory For Macros services using the helper functions in cache.bas as well as helper functions found in other files.  For example, if you want to get a defined path, file or URL, include paths.bas and use the getPath(), getFile() or getUrl() functions.  These functions call other helper functions in cache.bas which will load Memory For Macros if needed or access the already running service.  The files that you can include to access Memory For Macros dictionaries are:
<ul>
<li>apps.bas</li>
<li>menus.bas</li>
<li>paths.bas</li>
<li>people.bas</li>
<li>settings.bas</li>
<li>snippets.bas</li>
<li>touch.bas</li>
</ul>
</p>

<h1>What data files are available out-of-the-box?</h1>
<p>
The data that is loaded by Memory For Macros via the cache.bas functions is found in C:\Users\Knowbrainer\CommonModules\Data.  Not all files in this folder are necessarily loaded, but only those specifically loaded by cache.bas.  Currently, these data files are:
</p>

<table>
<tr><td><b>Data File</b></td><td><b>Description</b></td></tr>
<tr><td>apps-&lt;machine name&gt;.txt</td><td>Contains definitions of the apps pinned to the taskbar.  For use with the "app" macros.  NOTE:  for these macros to work, the names of the apps must be defined in the taskbar_apps list.  See [[Special Single Commands|Noteworthy-macros#SingleCommands]] for details.</td></tr>
<tr><td>menus.txt</td><td>Defines menu shortcuts for use with the "menu" command.</td></tr>
<tr><td>paths.txt</td><td>Defines paths for use with the "path" command or "folder" commands.  Is used in many other macros as well.</td></tr>
<tr><td>paths-&lt;machine name&gt;.txt</td><td>Same as paths.txt, but only for a specific PC.</td></tr>
<tr><td>people.txt</td><td>For use with the "person" macro.  See [[Person Macros|Noteworthy-macros#PersonMacros]] for details.</td></tr>
<tr><td>settings.txt</td><td>Used by other macros to access special settings.</td></tr>
<tr><td>snippets.txt</td><td>Defines frequently used text snippets for use with the "snippet" macro.</td></tr>
<tr><td>touch-locations-&lt;process name&gt;.txt</td><td>Used in conjunction with the "touch" macros.  These files are normally populated using macros, not by editing by hand.  See [[Touch Macros|Noteworthy-macros#TouchMacros]] for details.</td></tr>
<tr><td>urls.txt</td><td>Defines common URLs for use with various browser-specific macros.</td></tr>
<tr><td>urls-&lt;machine name&gt;.txt</td><td>Defines URLs for use on a particular PC.</td></tr>
</table>

<h1>How do I change data files?</h1>
<p>
For most types of data, you can manually edit the data files (described above) and then reload the Memory for Macros application by saying "reload memory".  This will cause the changes to be reloaded into memory.
</p>
<p>
Some types of data can be modified using macros.  The "touch-locations" data should be modified using the "touch" macros.  The "person" data can also be modified using the "manage people" command.
</p>

The files follow the Windows "INI" format:
<ul>
<li>Comment lines start with a ;</li>
<li>Dictionaries are defined using INI file sections which are demarked with square brackets containing the dictionary name.  Dictionary names must be unique across all dictionaries.  You can access the dictionary from Memory for Macros using this name.</li>
<li>You can define multiple dictionaries per file.</li>
<li>Dictionary entries are defined on a single line consisting of the entry name, an equal sign, and one or more entry values separated by commas.  NOTE:  make sure there are no extra spaces on either side of the equal sign.  The spaces will be considered to be part of the entry name or entry value.</li>
<li>Each entry can contain either a single value or multiple values separated by commas.</li>
<li>Any dictionary entry can include a reference to the value of another dictionary entry.  You specify the reference using ${...} notation.  To reference an entry within the same dictionary, include the entry name within the curly braces, e.g., ${another entry}.  To reference an entry in a different dictionary, include the dictionary name, a colon, and the entry name within the curly braces, e.g., ${another dictionary:another entry}.</li>
<li>When referring to an entry with multiple values, the first value will be used.</li>
</ul>

<p>
For example:
<pre>
; This is a comment line
; The comment header block at the top of the page will be retained when modifying the file in real time using the Memory For Macros.  The comment header block ends on the first non-comment line.
; Comments anywhere else in the file will be lost when modifying the data file in real time using Memory for Macros.
<br>
[paths]
documents=C:\Users\Doug\Documents
videos=C:\Users\Doug\Videos
taxes=${documents}\Taxes

[my dictionary]
my folder=${paths:documents}\My Folder
tests=C:\Tests
</pre>
</p>

<h1>How do I add my own dictionaries?</h1>
<p>
To create your own dictionaries you need to:

<ul>
<li>Create a new data file following the guidelines described above.</li>
<li>Make sure there are no other dictionaries using the new dictionary name.</li>
<li>Modify the LoadCache() method in cache.bas to load your new dictionary, creating module level variables as necessary.</li>
<li>Create helper function(s) to provide easy access to your new dictionary, following the example of existing helper functions.</li>
<li>Optionally create a separate bas file to provide additional helper functions to access your dictionary as needed.  Additional code files make it easier to see what functions should be used when importing into macros.</li>
</ul>

<h1>How do I use the Delayed Commands feature?</h1>
<p>
You can use the Delayed Command helper functions found in cache.bas.  This set of functions are really convenient in certain circumstances.  I created it because I found that "EmulateRecognition" in KnowBrainer does not work.  If you have a number of EmulateRecognition calls in a macro, they do not execute in proper order.  So if you want to issue a number of commands in a particular order, you can use the Delayed Commands feature.  See cache.bas for details on how to call these methods.
<table>
<tr><td>Delayed Command Function</td><td>Description</td></tr>
<tr><td>AddDelayedCommand</td><td>Adds a delayed command to the queue.  This does NOT cause the command to execute, but only adds it to the queue.  The order that you add them to the queue will determine the order in which they are run.</td></tr>
<tr><td>RunDelayedCommands</td><td>Runs all the queued commands in order and with the prescribed delays.</td></tr>
<tr><td>KillDelayedCommands</td><td>Stops the queue of delayed commands from executing.  You can issue this command by saying "stop commands". </td></tr>
<tr><td>ClearDelayedCommands</td><td>Empties the delayed command queue.  After commands are executed, they will remain in the queue and can be re-executed.  Before you want to run a new set of delayed commands, use this function to empty the queue.</td></tr>
</table>
</p>
<p>
You can use these functions in your own macros.  You can also see them in action in the "repeat commands" and "play commands" macros.
</p>