<p> Do we really need ANOTHER mouse grid application?  I thought so, so I built one.  The benefits of this application are 
<ul>
<li>it comes up very fast</li>
<li>lets you click, double-click, right-click, drag-and-drop and move the mouse.</li>
<li>has customizable row height and column width</li>
<li>you can place the grid in a customized location and size either relative to the screen or relative to an application window.</li>
<li>You can do everything in the application using the keyboard so it is perfectly suited for controlling via macros.</li>
<li>make the grid "sticky".  Usually when you use the grid it disappears.  You can configure it to stay up after you use it.</li>
<li>custom opacity</li>
</ul>
</p>

<h1>How to use the grid</h1>
<p>There are macros that lets you use the grid "out-of-the-box" in some standard arrangements.</p>
<table>
<tr><td><b>Say this command</b></td><td><b>to display the grid this way</b></td></tr>
<tr><td>client grid</td><td>displays a grid that covers the client area of the currently active application</td></tr>
<tr><td>left grid</td><td>displays a grid that covers the left side of the currently active application</td></tr>
<tr><td>right grid</td><td>displays a grid that covers the right side of the currently active application</td></tr>
<tr><td>top grid</td><td>displays a grid that covers the top side of the currently active application</td></tr>
<tr><td>bottom grid</td><td>displays a grid that covers the bottom side of the currently active application</td></tr>
<tr><td>center grid</td><td>displays a grid that covers the center area of the currently active application</td></tr>
</table>

The grid displays as a separate application on top of the currently active application.  As an application, it has its own collection of macros that you can use to control the mouse.  When the grid application has the focus, check out the KnowBrainer sidebar for the full list of macros.

Since it is a separate application, it is possible to switch to another application and leave the grid application running.  Not that this is desirable, but in the event that happens, you can simply return back to the grid application as you would any other application.  Note that the grid application will apply mouse clicks to whatever happens to be beneath it.  With the right combination of toggling, you could end up with the grid application on top of a different application.  If you then use the grid to click the mouse, it will click whatever application happens to be beneath it.

<h2>Grid commands</h2>
<p>Once the grid is displayed, you can control the mouse using macros written for the mouse grid application.  You specify a mouse location by stating the row number followed by the column number of the target cell in the grid.  The row and column numbers can be found along the edge of the grid.  See the table below for details.</p>

<table>
<tr><td><b>To do this…</b></td><td><b>… Say this</b></td><td><b>Keyboard equivalent</b></td></tr>
<tr><td>Left click</td><td>&lt;row number&gt; by &lt;column number&gt;</td><td>r&lt;row number&gt;&lt;enter&gt;c&lt;column number&gt;&lt;enter&gt;s</td></tr>
<tr><td>Right click</td><td>right click &lt;row number&gt; by &lt;column number&gt;</td><td>r&lt;row number&gt;&lt;enter&gt;c&lt;column number&gt;&lt;enter&gt;t
<tr><td>Double-click</td><td>double click &lt;row number&gt; by &lt;column number&gt;</td><td>r&lt;row number&gt;&lt;enter&gt;c&lt;column number&gt;&lt;enter&gt;d
<tr><td>Move the mouse</td><td>move &lt;row number&gt; by &lt;column number&gt;</td><td>r&lt;row number&gt;&lt;enter&gt;c&lt;column number&gt;&lt;enter&gt;m
<tr><td>Drag/drop</td><td>drag &lt;row number&gt; by &lt;column number&gt;<br>drop &lt;row number&gt; by &lt;column number&gt;</td><td>r&lt;row number&gt;&lt;enter&gt;c&lt;column number&gt;&lt;enter&gt;f (drag from)<br>r&lt;row number&gt;&lt;enter&gt;c&lt;column number&gt;&lt;enter&gt;g (go drag)<br>Also, ctrl+g for ctrl-drag and shift+g for shift-drag</td></tr>
<tr><td>Get help</td><td>help</td><td>F1</td></tr>
<tr><td>Make the grid "sticky" (i.e. it reappears after you use it)</td><td>sticky</td><td>y</td></tr>
<tr><td>Change row height</td><td></td><td>up / down arrows</td></tr>
<tr><td>Change column width</td><td></td><td>left / right arrows</td></tr>
<tr><td>Close the grid without doing any mouse action</td><td>close</td><td>x</td></tr>
</table>

<h1>Configuring a custom grid</h1>
<p>
In addition to using the built in macros, you can create your own macros and customize the size, position and other features of the grid to suit your needs.  The process of doing this is:
<ul>
<li>Start the grid in "set" mode.  Do this by saying "set grid".  The grid application starts a bit transparent with a title bar and a menubar.  You can drag the grid application around in this mode, resize it, and use the menu items to set various options.  Press F1 for more help.</li>
<li>Position and size the grid as desired</li>
<li>Choose attributes such as stickiness, opacity, screen/client coordinates</li>
<li>Use the grid application to copy the command line parameters needed to run the grid with the desired settings.</li>
<li>Create a new macro using the functions in grid.bas to run the grid with your copied command line parameters.  Here is an example macro:<br>
<pre>
'#Uses "C:\Users\KnowBrainer\CommonModules\grid.bas"
Sub Main
    ShowClientGridByString("--width 837 --height 786 --location-x 1040 --location-y 148 ")
End Sub
</pre>
</li>
</ul>
</p>
