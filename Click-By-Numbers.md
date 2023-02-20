<p>
KnowBrainer has a built in "display numbers" feature that will display a bunch of numbers overlayed on top of the UI elements of the current application.  You say the number of the UI element that you want to click and the feature will click the mouse.  It supports left click, right click and double-click.
</p>
<p>
The "Click by Numbers" application that I built adds in functionality on top of that and in some cases may perform faster.  Below is a list of features in Click by Numbers.  You can configure each of these differently for particular applications or set them as "defaults" which will apply to any application that does not have application-specific settings.

<ul>
<li>Configure the tool to automatically display flags when initially switching to another application (by default it does not initially display the flags).</li>
<li>Configure the tool to be "sticky".  That is, once you use the tool to perform a mouse action, the tool can automatically redisplay the numbers.  By default, once you use the numbers to perform a mouse action, the numbers disappear until you tell them to reappear.</li>
<li>Customize the transparency of the numbers</li>
<li>Choose from 3 different methodologies that can be used to determine available UI elements.  Some methodologies are very fast, but produce few results or other methodologies are slower but produce more results, depending on the application.  Some methodologies for some applications runs excruciatingly slow, so I tend to disable those methodologies for those particular applications.</li>
<li>Choose to "prefetch" the flags. If you have an application that you sometimes display numbers and sometimes don't, and just want the numbers ready to be used if you want them, you can prefetch them which means that it loads the numbers in the background but does not display them. By doing this, when you choose to display the numbers, they display much more quickly.
</ul>
</p>
<p>
The mouse actions supported by Click by Number are:

<ul>
<li>Left click</li>
<li> Shift left click</li>
<li> Control left click</li>
<li>Double-click</li>
<li>Right click</li>
<li>Mouse down/Drag</li>
<li>Mouse up/Drop</li>
<li>Move mouse (no click)</li>
</ul>
</p>

<h1>How to use Click By Numbers / Flags</h1>

<table>
<tr><td><b>To do this...</b></td><td><b>... say this</b></td></tr>
<tr><td>Start the flags application</td><td>start flags</td></tr>
<tr><td>Display the flags</td><td>show flags</td></tr>
<tr><td>Hide the flags without performing a mouse action</td><td>hide flags</td></tr>
<tr><td>Left click the mouse on a UI element marked by a flag</td><td>click flag &lt;flag number&gt;<br>flag &lt;flag number&gt;</td></tr>
<tr><td>Shift left click the mouse on a UI element marked by a flag</td><td>shift click flag &lt;flag number&gt;</td></tr>
<tr><td>Control left click the mouse on a UI element marked by a flag</td><td>control click flag &lt;flag number&gt;</td></tr>
<tr><td>Double-click the mouse on a UI element marked by a flag</td><td>double-click flag &lt;flag number&gt;</td></tr>
<tr><td>Right click the mouse on a UI element marked by a flag</td><td>right click flag &lt;flag number&gt;</td></tr>
<tr><td>Start a mouse drag on a UI element marked by a flag</td><td>drag flag &lt;flag number&gt;<br>pick up &lt;flag number&gt;<br>mouse down flag &lt;flag number&gt;</td></tr>
<tr><td>Finish a mouse drag/drop on a UI element marked by a flag</td><td>drop flag &lt;flag number&gt;<br>put down &lt;flag number&gt;<br>mouse up flag &lt;flag number&gt;</td></tr>
<tr><td>Display a dialog that will allow you to customize Click By Numbers</td><td>show flag options</td></tr>
<tr><td>Refresh the displayed tags to match the current UI elements</td><td>refresh flags</td></tr>
</table>

<p>
<ul>
<li>To bring focus to the flags application:  Type ctrl+shift+alt+f.  NOTE:  this keystroke combination is customizable. See the Flags Help for more info.</li>
<li>Display flags help:  Type ctrl+shift+alt+f, then F1.</li>
</ul>
</p>