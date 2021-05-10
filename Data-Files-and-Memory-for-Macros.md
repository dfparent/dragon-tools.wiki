<h1>What is Memory for Macros?</h1>
<p>
Memory for Macros is a utility application that remains resident in memory as a COM server.  VB code like KnowBrainer macros can access this application by creating an object reference to the Memory for Macros application.  The Memory for Macros application automatically starts the first time a macro creates a reference to it and remains running until commanded to unload or at user log off.  
</p>
<p>
Memory for Macros keeps in memory any number of "dictionaries" which contains 1 or more entries that can be accessed by macros.  The dictionaries are initially loaded from data files and are kept in memory as long as Memory for Macros is running.  Changes to the dictionaries can be made to the files on disk and will be available to macros the next time Memory for Macros is reloaded.  Alternatively, dictionaries can be changed by macros in real time and those changes can be then saved to disk in real time.
</p>
<p>
This is very powerful functionality that can give macros access to data shared across macro runs.  This data can keep state or remember settings or can access large collections of data without having to reload the data with each macro run, providing a performance benefit.  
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
data files and the macros that use them.
Folder command, person command, path command, menu command, snippet command, URL command, etc.

<h1>How do I change data files or create my own dictionaries?</h1>
Data file
cache.bas
After changing data files, say  "refresh memroy"
References to other data items/dictionaries.
Be sure to "refresh memory"
automatic startup
"refresh memory"
"unload memory"

