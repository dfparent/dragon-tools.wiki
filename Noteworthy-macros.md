<p>
Usually, you can tell which macros are mine in which came originally with Knowbrainer by the capitalization of the command name. I usually keep my command names in all lowercase and Knowbrainer usually capitalizes the words and their commands.
</p>
<p>
I have not (nor will I) document every macro I have made.  Many macros are simple enough that the command name should be self explanatory.  Some macros have some helpful information in the description which you can read when you edit the command.  There are more fancy macros or collections of macros that are worth mentioning, however.
</p>
<a href="#LineMacros">Line Macros</a><br>
<a href="#TouchMacros">Touch Macros</a><br>
<a href="#PersonMacros">Person Macros</a><br>
<a href="#PlaybackMacros">Record/Playback Commands Macros</a><br>
<a href="#SingleCommands">Special Single Commands</a><br>
<a href="#ForDevelopers">For Software Developers</a><br>
</p>

<h1 id="LineMacros">Line macros</h1>

When dictating into a supported application, Dragon enables "Select and say" functionality which allows you to select text by using commands. If you are dictating into an unsupported application, you are forced to use the dictation box which is painfully slow and cumbersome to use.  Enter the "line macros".  <br><br> 

These macros give you some rudimentary functionality to select and modify text in the current line. They work by actually copying the contents of the current line, doing an analysis and then either pasting the result back and/or moving the cursor.  They only work with text on the line containing the insertion caret.  They work great for quick, simple edits.

<h3>How to use</h3>
<ul>
<li>To select text, say "line select &lt;text&gt;"</li>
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

<h1 id="PlaybackMacros">Record/playback commands macros</h1>

<h1 id="SingleCommands">Special single commands</h1>
"run startup commands"
type
dictate
big type

<h1 id="ForDevelopers">For Software Developers</h1>
Static case
under case
camel
pascal
hyphen case
"code" macros
"symbol"
"dot"
set coding language vb/c#
</table>