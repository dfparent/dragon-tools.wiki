<h1>Migrating Macros</h1>

There are many new macros in my collection.  There are also some improvements/bug fixes in the KnowBrainer commands and some KnowBrainer commands that I don't have use for and have disabled or deleted.  Unfortunately, KnowBrainer stores all macros in a huge XML file which are difficult to do diffs on which is why I created the KBCommandsDiff tool.  If you have your own personal macros in the original MyKBCommannds.xml file, you can use KBCommandsDiff to identify the actual changes in the commands file.  Comparison editors compare files line by line so when you compare 2 XML files, it can show MANY differences which are not really differences at all because the order of the contents of the XML file can change without changing the meaning of the data.  KBCommandsDiff lets you do a logical XML compare of the two command files so you can see what has actually changed, even if commands have moved around within the XML structure. Any updates that I make available in my command files will need to be merged with your own customizations of your local MyKBCommands.xml.  To do this:
<ol>
<li>Run KBCommandsDiff (C:\Users\KnowBrainer\CommonModules\KBCommandsDiff\KBCommandsDiff.exe</li>
<li>In the tool, select each of the files you want to compare.</li>
<li>Pick your comparison tool of choice.  KBCommandsDiff curates the XML files and stores them in temporary files so that normal comparison editors can do a line by line comparison and show you the actual differences.</li>
<li>Review the changes in the comparison tool and note which commands you would like to copy over.</li>
<li>At this point, you have to manually copy those commands from the old command file into the new command file.  The nice thing is that KBCommandsDiff shows you exactly what needs to be changed and only what needs to be changed.</li>
<li>Save the changes to the new commands file.</li>
</ol>

<h1>How my macros work</h1>
<h2>Overcoming a nasty Knowbrainer bug</h2>
KnowBrainer has an awful bug that will cause changes you make to global commands to be randomly lost.  It has something to do with how it makes changes to the in-memory macros vs how it persists them in XML.  I can't tell you how many times I have lost hours of work to this bug which they show no interest in fixing in this release (3 years later!).  As a result, I have designed a work around that allows me to store my work in external files and INCLUDE them in my macros stored in the XML.  Note that this is NOT an XML include, but a Visual Basic include and is a function of the VB engine. 
<p>
For example, here is the body of a simple macro in my collection called "center mouse":
</p><p>

`'#Uses "C:\Users\KnowBrainer\CommonModules\mouse.bas"`<br>
`Sub Main`<br>
     `CenterMouseOnActiveWindow`<br>
`End Sub`

<p>
This macro repositions the mouse pointer at the center of the currently active window.  The actual macro code is included with a "'#Uses" directive that points to a Visual Basic file at C:\Users\KnowBrainer\CommonModules\mouse.bas.  Inside that file is a VB subroutine called CenterMouseOnActiveWindow which contains all the code needed to reposition the mouse at the center of the active window.  If this macro ever gets lost by KB, all of the complicated logic will still be in mouse.bas and I only need to recreate the above 4 lines of code to get the macro working again.
</p>


