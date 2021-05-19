<p>
Usually, you can tell which macros are mine and which came originally with Knowbrainer by the capitalization of the command name. I usually keep my command names in all lowercase and Knowbrainer usually capitalizes the words and their commands.
</p>
<p>
I have not (nor will I) document every macro I have made.  Many macros are simple enough that the command name should be self explanatory.  Some macros have some helpful information in the description which you can read when you edit the command.  There are more fancy macros or collections of macros that are worth mentioning, however, and I describe these below.  After reading this wiki, use the KB Sidebar to browse commands and see what's there. There are lots of convenient gems!

</p>
<a href="#LineMacros">Line Macros</a><br>
<a href="#TouchMacros">Touch Macros</a><br>
<a href="#PersonMacros">Person Macros</a><br>
<a href="#PlaybackMacros">Record/Playback Commands Macros</a><br>
<a href="#FolderNavMacros">Folder Navigation Macros</a><br>
<a href="#SingleCommands">Special Single Commands</a><br>
<a href="#ForDevelopers">For Software Developers</a><br>
</p>

<h1 id="LineMacros">Line macros</h1>

When dictating into a supported application, Dragon enables "Select and say" functionality which allows you to select text by using commands. If you are dictating into an unsupported application, you are forced to use the dictation box which is painfully slow and cumbersome to use.  Enter the "line macros".  <br><br> 

These macros give you some rudimentary functionality to select and modify text in the current line. They work by actually copying the contents of the current line, doing an analysis and then either pasting the result back and/or moving the cursor.  They only work with text on the line containing the insertion caret.  They work great for quick, simple edits.

<h3>How to use</h3>
<ul>
<li>To select text, say "line select &lt;text&gt;"</li>
<li>To select a range of text, say "line select &lt;from text&gt; through &lt;to text&gt;".  For example, to select "quick brown fox" in "The quick brown fox jumped over the lazy dogs", say "line select quick through fox".</li>
<li>To select the nth occurrence of some text in the line, say "line select &lt;first/second/etc&gt; &lt;text&gt;"</li>
<li>To select text between punctuation, say "line between &lt;punctuation&gt;</li>
<li>To select the nth occurrence of text between punctuation, say "line between &lt;first/second/etc&gt; &lt;punctuation&gt;</li>
<li>To replace text, say "line replace &lt;this text&gt; with &lt;that text&gt;".  You have to include the word "with".</li>
<li>To insert text, say "line insert &lt;text&gt; before/after &lt;existing text&gt;".  Use "before" or "after".  Do not say "before slash after".  It won't work.</li>
<li>To move the insertion caret say "line insert before/after &lt;existing text&gt;".</li>
<li>To delete text say "line delete &lt;text&gt;</li>
<li>To capitalize text, say "line capitalize &lt;text&gt;</li>
<li>To fix common dictation errors, say "line fix &lt;common error&gt;".  You can see the full list of common errors in the KB Command Editor for this command. You can even make your own common errors! Examples are, 
  <ul>
  <li>"line fix and to end" to replace "and" with "end"</li>
  <li>"line fix apostrophe" to replace 's with s.</li>
  <li>"line fix Andy" to replace "and" with "an".</li>
  </ul>
</ul>
<h1 id="TouchMacros">Touch macros</h1>
<p>
These macros allow you to assign names to click locations within applications. Using voice commands, you can define a mouse location as a click location and give it a name. You can then use other voice commands to tell Dragon to click the mouse in that predetermined location by saying the name. You can define different click locations for different applications and the macros will save the locations to disk so that you can use them in your next Dragon session without having to redefine them. You can define, list, use, and delete locations all using voice commands.
</p>
<p>
WARNING:  defining click locations in this matter is very fragile, because it does not have any application context. Depending on the location, even resizing an application window can move screen elements around and break your click locations.  They are literally an X and Y coordinate from the corner of the application window.  So if by resizing the window you move the button that you intend to click relative to the corner of the window, the X and Y coordinates may now rest over some other screen element.
</p>
<p>
I have other utilities that can be used to define click locations relative to different corners of the window so that, for example, if you want to click on some screen element that is docked to the bottom of the window, defining the click location relative to the bottom of the window might produce more predictable results after resizing. This functionality, however, is not available in the hands-free "touch location" set of macros.  You have to define the macros yourself by hand.
</p>

<h3>How to use</h3>
<ul>
<li>To show a list of all defined touch locations for the current application, say "touch location list".</li>
<li>To define a new touch location, position the mouse where you want it to click and say "touch location add &lt;location name&gt;"</li>
<li>To delete an existing touch location, say "touch location remove &lt;location name&gt;"</li>
<li>To click the mouse at a defined location, say "touch &lt;location name&gt;".</li>
<li>To right click the mouse at a defined location, say "touch right &lt;location name&gt;".</li>
<li>To move the mouse to a touch location without clicking, say "touch move &lt;location name&gt;".</li>
</ul>

<h1 id="PersonMacros">Person macros</h1>
<p>
Sometimes Dragon has trouble recognizing names.  To get around this, you can either define a word in the vocabulary for the name or you can use the Person Macros.  These macros let you create names and then specify a person by speaking their initials.
</p>

<h3>How to use</h3>
<ul>
<li>To add or remove a name to/from the directory, say "edit people".  A dialog box will appear which you can use to add or remove names.</li>
<li>To type a person's name, say "person &lt;initials&gt;". For example, to type "John Doe", say "person JD".  If multiple people share the same initials, you will be prompted to pick one.</li>
<li>To type a person's name preceded by a space character, say "person space &lt;initials&gt;".</li>
</ul>

<h1 id="PlaybackMacros">Record/playback commands macros</h1>
<p>
When doing repetitive tasks with voice, you can find yourself repeating the same commands over and over and over.  This feature lets you setup a small number of commands that you can then execute with a single command.  You can also repeat the commands a number of times with a single command.

Caveat:  TIMING can become a hurdle with this feature.  Depending on what you are doing, it may take a few seconds for your computer to execute some commands.  You will have to add a delay after these commands long enough to allow the computer to respond before continuing on to the next command. You can spend a non-trivial amount of time getting the timing right, so you need to decide if it is worth the time getting the recorded commands working right or just do it "manually" and repeat yourself a number of times.  When you have to repeat something many times, this can be a true time (and voice/wrist) saver.
</p>

<h3>How to use</h3>

<ul>
<li>To "record" commands, say "record commands".  You will be prompted on what to do.  
    <ul>
    <li>"Recording" is actually typing in the commands you want to repeat in a dialog box, one command at a time.</li>
    <li>Note that since these dialog boxes are displayed by a running macro, you can't use your normal KB dictation macros like "type" and "dictate".  You can, however, use a "key" Dragon command to print keys. (It's confusing, I know.) </li>
    <li>You can either specify keystrokes or a spoken command to simulate.  Keystroke sequences are prefixed with "SendKeys:" and must be specified using DRAGON'S SendDragonKeys notation, NOT Knowbrainer's which is different (see <a href="https://www.nuance.com/products/help/dragon/dragon-for-pc/scriptref/Content/scrptref/sendkeys.htm">SendDragonKeys</a>).  Some keystrokes need to be prefixed with "SendSystemKeys", e.g. {alt+tab}.  Spoken commands must be preceded with "Command:" and should be written just as they are said.  Sometimes, capitalization matters, so say the command and look at Dragon's result box if you are unsure.</li>
        <ul>
        <li>SendKeys:{shift+down}{shift+end}{ctrl+c}</li>
        <li>SendSystemKeys:{alt+tab}</li>
        <li>Command:line select elephant</li>
        </ul>
    <li>You will enter one command or series of keystrokes at a time.  You will be prompted to add other commands if you wish.  </li>
    <li>Commands are stored in the registry, so you don't have to re-record the same commands between Dragon sessions.</li>
    </ul>
<li>To edit the currently saved collection of commands as a single line of text, say "edit play commands".  Each command is separated by semi colons and has its own delay value.  You can use this to tweak the commands without having to write everything out again.  This is also what you must do if you want to customize the delay between commands. If you are a power user, you can use this exclusively and skip the "record commands" command (but even I don't do that).</li>
<li>To play the currently recorded commands, say "play commands".  Each of the saved commands will be executed with the indicated delays.</li>
<li>To repeat the currently recorded commands, say "repeat commands &lt;n&gt; times".  This will repeat the recorded commands the number of times you indicate.</li>
<li>To repeat the first of the recorded commands over and over again without stopping, say "repeat first command".  Say "stop commands" to stop repeating.</li>
<li>To stop executing commands, say "stop commands".  This can be especially useful when repeating commands that have gone haywire.</li>
</ul>


<h1 id="FolderNavMacros">Folder Navigation Macros</h1>
<p>
These macros make it easy to quickly switch to saved folders or navigate to parent folders or subfolders in both the various files and chooser dialogue boxes as well as the Windows Explorer.  There is a set of "Global" macros that handle the file chooser dialogue boxes and a mirror set of Windows Explorer application macros for use in Windows Explorer.  
</p>

<h3>How to use</h3>

<ul>
<li>To jump to a saved folder location, say "folder &lt;folder nickname&gt;".  You define these saved folder locations in the paths.txt and paths-&lt;machine name&gt;.txt files in the Data folder.  The name you give the path in these data files is what you say in the folder command.</li>
<li>To give the left-hand side of the window the focus (i.e., the folder tree) say "left side".</li>
<li>To give the right-hand side of the window the focus (i.e., the file list) say "right side".</li>
<li>To select a particular file or folder, say "file &lt;file/folder name&gt;" where &lt;file/folder name&gt; is the first word or two in the file name.  You can also select the nth item in the list by saying "file &lt;n&gt;"</li>
<li>To execute the default action of particular file or folder, say "sub &lt;file/folder name&gt;" where &lt;file/folder name&gt; is the first word or two in the item name.  This will have the effect of opening the selected file or navigating into the selected subfolder.  You can also execute the nth item in the list by saying "sub &lt;n&gt;"</li>
<li>To go up to the parent folder, say "go up".  To go up multiple levels say "go up &lt;n&gt;" where N is the number of levels.</li>
</ul>

<p>
There are many other macros that you can use, but these are probably the ones I use the most.
</p>

<h1 id="SingleCommands">Special single commands</h1>
<h3>app Commands</h3>
You can use the app commands to quickly and easily switch between open applications.  Dragon has a built in "switch" command, but I find these commands to be faster and easier to use.
<ul>
<li><b>app &lt;taskbar_app&gt;</b>: Windows has shortcuts that allow you to quickly switch to the first 10 applications pinned to the taskbar.  This macro takes advantage of this Windows shortcut, but to get it to work properly you need to customize it in 2 places:  the taskbar_apps list and the apps-&lt;machine name&gt;.txt file. 
    <ul>
    <li><b>taskbar_apps list</b>:  this is a KnowBrainer list that increases the likelihood that Dragon will properly interpret your command since it gives it a limited number of options to choose from.  You need to edit any command and then click on "Edit Name" or "Add List".  In the list of lists, find taskbar_apps and add nicknames for the applications you have pinned on the taskbar (if they are not already there). Save the list and save the command. 
 Note that this command only works on the 10 leftmost pinned applications on the taskbar. </li>
    <li><b>apps-&lt;machine name&gt;.txt</b>:  This list allows you to customize the POSITION of the applications on your taskbar.  If you use your commands on both your home and work computers, you will likely have 2 separate app files for the two computers.  Make sure that you provide entries for each pinned application and the order of the application on the taskbar.  Note that you can provide multiple entries for the same application if you have multiple nicknames for your apps.  Just make sure that each phrase you provide on the left-hand side of the equal sign is also present in the taskbar_apps list.  It's a little kludgy, I know but once you get it set up it works great.  </li>
    </ul>
</li>
<li><b>app &lt;taskbar_app&gt; N</b>:  some applications allow you to have multiple windows open.  When you set "Combine taskbar buttons" to "Never" Windows will show a taskbar button for each open window.  You can switch to a particular window for an application using these commands.  For example, if you want to see the 3rd Outlook window, you might say "app outlook 3" and the command will switch to that window. </li>
<li><b>app &lt;dictation&gt;</b>: if you are like me, you likely will use more applications than just the first 10 pinned apps.  I almost always have other applications open, but the app &lt;taskbar_apps&gt; won't work for them.  This is where this command comes into play.  You can say "app" followed by any text you see for that application in the taskbar.  It doesn't need to be the beginning of the text.  Actually, it can be ANY text found in the application's main title bar.  I have not found equivalent functionality in any Dragon or KnowBrainer macros and I use this macro ALL THE TIME.  It's one of my favorites.  Because I need to see some of the text of the application's title bar and because that text is rendered on the taskbar when they are not combined, I set the Taskbar setting "Combine taskbar buttons" to "Never".  That way, I am sure to see some text for each open application.  I can just say "app" followed by a word or 2 that I see and the macro will switch to that app.  </li>
<li><b>fix start menu</b>: Once in a while the "app" macros hiccup and leave you in a weird state where most of the windows have disappeared and clicking around and hitting escape does not make them come back.  Furthermore, your desktop appears to be frozen.  For me at least, this is some weird state that the window shortcuts leave the desktop.  You can say "fix start menu" to restore normal operation to desktop.</li>
</ul>

<h3>Typing Commands</h3>
Usually, to type some text you just need to say it in a text field and Dragon will type it for you.  There are times however, when for some reason Dragon does not listen.  There are also times when you need to type acronyms or codes that don't make up words and Dragon doesn't have the faintest idea what to do with what you're saying.  You can use the "spell" command if it decides to work which is not often.  To deal with these situations, I have added the following handy macros:
<ul>
<li><b>dictate</b>:  This will type exactly what you say like you normally dictate in those situations where Dragon chooses not to listen to you.  No matter what text field you're in, this macro will print what you say.  In addition, sometimes you want to say things that sound like commands to Dragon.  This can happen when we have commands that have &lt;dictation&gt; in them.  For example, I have a "start" command that lets you start any application.  So if I say "start me up" it will try to find the "me up" application in the start menu.  If I'm just trying to say "start me up" I can use the dictation macro and say "dictate start me up" and it will print "start me up" and not try to start the "me up" application.</li>
<li><b>type</b>:  This command can be used to spell things out.  It is much more convenient than the Dragon spell window because you can mix letters with words and it does the right thing.  It will print out what you say in all lowercase with no spaces.  You can say letters either by name or phonetically (e.g., "a" or "alpha") and it will type just that letter.  This can be very handy for spelling out filenames or other technical information.  If you want to include any uppercase letters, you have to preface the letter with the word "big" or "upper".  If you want to add a space character, say "space" not "space bar".  Here's an example: saying "type big my favorite recipies space alpha b charlie" will print "Myfavoriterecipes abc".  </li>
<li><b>big type</b>: the "big-type" macro is similar to the "type" macro except that it types everything in uppercase.  This can be handy when dictating acronyms with more than 3 letters.  Usually Dragon handles 3 letter acronyms pretty well, but 4 letter acronyms – not so much.  Use the keyword "space" not "space bar" to add a space.  For example, say "big type my underscore dog space has underscore fleas" will print "MY_DOG HAS_FLEAS".</li>
</ul>

<h3>Other interesting Commands</h3>
<ul>
<li><b>run startup commands</b>: Executes a series of commands that I like to do every time I restart Dragon.  This includes things like disabling the word add-in, disabling the Excel add-in, starting the window highlight program, starting the flags program, etc. You can modify the macro to add your own steps as needed.  </li>
<li><b>repeat &lt;common command&gt;</b>: Repeats a single common command like "down 1" or "page up".  You can pick from any of the commands in the common_command list (or add your own).  You will be prompted for the delay between each command execution.  Say "stop commands" to stop repeating.  </li>
<li><strong>copy dictation box</strong>: Dragon's dictation box can sometimes take seconds to open which can seem like an eternity when you are dictating. A common reason for this slow down is because the "Copy" setting is turned on (this setting will copy the selected text into the dictation box).  If you turn this setting off by selecting "Do not Copy" in the Dictation Box Settings dialog (click the gear in the dictation box) you may find that the dictation box opens MUCH faster.  If so, by all means TURN IT OFF (you have to do this for each application, unfortunately) and if you want to copy the selected text into the dictation box, use the "copy dictation box" command which will do what you want but still faster than if you used the dictation box copy setting.  </li>
</ul>


<h1 id="ForDevelopers">For Software Developers</h1>

<h3>Variable Names</h3>
<p>One major difficulty with coding with voice is the typing of variables and other symbols.  They do not make up normal English sentences, so Dragon does not know what to do with it.  These commands make it easier to dictate variable names using some common variable naming conventions.</p>

<table>
<tr><td><b>Command</b></td><td><b>Description</b></td><td><b>Say this…</b></td><td><b>...to print this</b></td></tr>
<tr><td>static case</td><td>all uppercase words separated by underscores</td><td>static case this is static case text</td><td>THIS_IS_STATIC_CASE_TEXT</td></tr>
<tr><td>under case</td><td>all lowercase words separated by underscores</td><td>under case this is under case text</td><td>this_is_under_case_text</td></tr>
<tr><td>camel</td><td>Initial word not capitalized, subsequent words with initial caps, no spaces</td><td>camel this is camel case text</td><td>thisIsCamelCaseText</td></tr>
<tr><td>pascal</td><td>All words with initial caps, no spaces</td><td>pascal this is Pascal case text</td><td>ThisIsPascalCaseText</td></tr>
<tr><td>hyphen case</td><td>all lowercase words separated by hyphens</td><td>hyphen case this is hyphen case text</td><td>this-is-hyphen-case-text</td></tr>
</table>

<h3>Code Constructs</h3>
Other aspects of code that can be tough to dictate are the various constructs that make up the language like "if" blocks, "method" blocks, etc. The below macros can make this easier.  Many of them make use of features in popular IDEs to make working with these blocks more predictable.

<ul>
<li>"code" macros: There are a large number of macros that begin with the word "code" that come with KnowBrainer.  These are mostly geared towards dictating KnowBrainer macros by voice.  In addition to these built in KnowBrainer macros, I have added a collection of "code" macros as well.  These macros let you do these kinds of things:
    <ul>
        <li>Type code blocks:  For example, say "code if block" to print an empty if block.  There are macros for the most common code structures.</li>
        <li>Type procedure blocks:  You can specify a new procedure block and give it a scope and name.  For example, say "public sub Hello world" to create a skeleton "HelloWorld" public sub routine/method.</li>
        <li>Type declaration statements:  declare a new private class member or variable</li>
        <li>Type code fragments:  Logical operators, simple arithmetic phrases, common constructs like return statements, array indexes, generic angle brackets, empty parentheses, empty strings, etc.</li>
    </ul>
Be sure to peruse the "code" macros to familiarize yourself with what's available.
</li>
<li>set coding language vb/c#: As you may have already realized, each language will have a different syntax for the various code blocks discussed above.  Currently, my macros support Visual Basic and C# constructs.  You can switch back and forth between these 2 languages by using the "set coding language" macro.  The current setting is remembered until you use it again.  Just say "set coding language VB" or "set coding language C sharp".  The macros know when you are in the KnowBrainer editor and should automatically use Visual Basic there.</li>
<li>"symbol":  I use these macros all the time to type symbol names.  The macros depend on IDE code completion features.  Just say "symbol &lt;beginning of a symbol&gt;" and the macro will type the beginning of the symbol and display the code completion box where you can say "tab", "down 2 tab", "dot &lt;dictation&gt;", "type open paren", etc. to complete the symbol and start the next construct.  You can either say "symbol" followed by a word or two or you can start spelling the symbol using the phonetic alphabet.</li>
<li>"dot": This is another one of my favorite macros when writing in object-oriented languages.  Just say "dot" followed by a couple of words and the macro will print the dot character which in many IDs will show the code completion box.  It will then type out what you said to highlight similar symbols.  Like with the "symbol" macros, you can then use other macros to select the right option and continue to the next code construct.</li>
</ul>
</table>