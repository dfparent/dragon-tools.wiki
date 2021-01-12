<h1>Migrating Macros</h1>

There are many new macros in my collection.  There are also some improvements/bug fixes in the KnowBrainer commands and some KnowBrainer commands that I don't have use for and have disabled or deleted.  Unfortunately, KnowBrainer stores all macros in a huge XML file which are difficult to do diffs on.  If you have your own personal macros in the original MyKBCommannds.xml file, you will have to manually copy them into mine if you wish to use it.  Note that any updates that I make available will also need to be merged with your own customizations of your local MyKBCommands.xml.  Perhaps in the future KnowBrainer will fix this by splitting their commands up into multiple files and allow "including" command files.  This would make upgrading and sharing commands much, much easier!  (Hint hint!)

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

<h2>Storing values</h2>
One of the tools in my collection (Memory For Macros) allows you to store values in memory and/or save them in between dictation sessions.

TBD...

<h1>Noteworthy macro collections</h1>
<p>
I have not (nor will I) document every macro I have made.  Many macros are simple enough that the command name should be self explanatory.  There are more fancy macros or collections of macros that are worth mentioning, however.  The below table summarizes them:
</p>
 
<table>
<tr>
<td><b>Collection/Command Name</b></td><td><b>Description</b></td>
</tr>
<tr>
<td>"Line" macros</td><td>TBD</td>
<td>"Touch" macros</td><td>TBD</td>
<td>"Person" macros</td><td>TBD</td>
<td>Record/playback commands macros</td><td>TBD</td>
</tr>
</table>