I would like to dedicate this invention of mine in memory of the hero John Galt from the novel Atlas Shrugged by Ayn Rand.  Read it and understand what happened and is happening to America and the world it controls <img align="top" alt="Smile | &lt;img src=" src="http://www.codeproject.com/script/Forums/Images/smiley_smile.gif" />.
<h2>Changes to article that caused this new version</h2>
<p>Since the article is very long as it documents the entire system of Canvas Control Library 
I will use this section to describe what has changed in the article from the last version to this current one so you do not have to go through the entire article again. &nbsp;Towards that end here are the changes:</p><ul><li>New control BoundaryFillableMap. &nbsp;In essence you see those map controls with certain countries painted in colors where the base image is just an outline map of the countries and can be changed dynamically to any color. &nbsp;Well this control does that.&nbsp;</li><li>Latest update is to treeview control as when I went to use it in production the algorithm I used was too unwieldy. &nbsp;Now it uses objects. &nbsp;However the postback system only supported passing strings, numbers and arrays only. &nbsp;So I have modified the entire postback system all 4 stages to support passing objects i.e. var obj = { Test: 10, Test2: 20} types.&nbsp;</li><li>There will be continuous tweaks now for the latest please download from <a title="GitHub download for Canvas Control Library" href="https://github.com/akshaysrin/CanvasControlLibrary/archive/master.zip">here</a>.</li><li>Latest changes are to ComboBox, Treeview controls and a simple new system to pass custom strings and numbers in an array from the client side to the server side which is unwrapped and available in C# as InputParams ArrayList in old way of doing things you would use a hidden field to pass information back to the server.&nbsp;</li><li>New control splitter control.</li><li>Additionally if you need any basic new controls leave me a note at the end and vote and also you can email me at akshay.srin@gmail.com.&nbsp;</li></ul>



<h2>Table of Contents&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</h2>
<ul><li><a href="#Introduction">Introduction</a>&nbsp;</li><li><a href="#UsingTheCode">Using the Code</a><ul><li><a href="#LabelControl">Label Control</a>&nbsp;</li><li><a href="#ButtonControl">Button Control</a></li><li><a href="#GridControl">Grid/ListBox Control</a></li><li><a href="#ComboBoxControl">ComboBox Control</a></li><li><a href="#CheckBoxControl">CheckBox Control</a></li><li><a href="#RadioButtonGroupControl">Radio Button Group Control</a></li><li><a href="#ImageControl">Image Control</a></li><li><a href="#TreeViewControl">TreeView Control</a></li><li><a href="#ProgressBarControl">ProgressBar Control</a></li><li><a href="#SliderControl">Slider Control</a></li><li><a href="#PanelControl">Panel Control</a></li><li><a href="#CalenderControl">Calender Control</a></li><li><a href="#DatePickerControl">DatePicker Control</a></li><li><a href="#AnimatedBarGraphControl">Animated Bar Graph Control</a></li><li><a href="#AnimatedPieChartControl">Animated Pie Chart Control</a></li><li><a href="#AnimatedMultiLineGraphControl">Animated Multi Line Graph Control</a></li><li><a href="#AnimatedGaugeChartControl">Animated Gauge Chart Control</a>&nbsp;</li><li><a href="#AnimatedRadarGraphControl">Animated Radar Graph Control</a></li><li><a href="#AnimatedLineAreaGraphControl">Animated Line Area Graph Control</a></li><li><a href="#CandlesticksGraphControl">Candlesticks Graph Control</a></li><li><a href="#DoughnutChartControl">Doughnut Chart Control</a></li><li><a href="#StackedBarChartControl">Stacked Bar Chart Control</a></li><li><a href="#BarsMixedWithLabeledLine">Bars mixed with Labeled Line Chart Control</a></li><li><a href="#TabControl">Tab Control</a></li><li><a href="#ImageMapControl">Image Map Control</a></li><li><a href="#MenuBarControl">Menu Bar Control</a></li><li><a href="#TextBoxControl">TextBox Control</a></li><li><a href="#ImageFaderControl">Image Fader Control</a></li><li><a href="#ImageSliderControl">Image Slider Control</a></li><li><a href="#BoundaryFillableMapControl">Boundary Fillable Map Control</a>&nbsp;</li><li><a href="#MultiLineLabelControl">Multi Line Label Control</a></li><li><a href="#WordProcessor">Word Processor Control</a></li><li><a href="#VirtualKeyboard">Virtual Keyboard Control</a></li><li><a href="#SplitterControl">Splitter Control</a></li></ul></li><li><a href="#WindowDrawSystem">Window Draw system changed for performance on mobile devices</a></li><li><a href="#CustomComboBoxEx">Example of a customized ComboBox Control with Pictures in the dropdown</a></li><li><a href="#HowToForms">How to use the new Forms Based System</a></li><li><a href="#PHPExample">PHP Example</a></li><li><a href="#WorkingForm">An example of a working form with postback</a></li><li><a href="#Sessions">How to work with Sessions in the New Forms Based System</a>&nbsp;</li><li><a href="#Browsers">Supports the following Browsers</a></li><li><a href="#Note">Note to Readers</a></li><li><a href="#Next">Coming Next</a></li></ul><h2><a name="Introduction">Introduction&nbsp;&nbsp;</a></h2><p>Currently if you want to use controls like Button or ComboBox in HTML5 you have the HTML5 elements to use and place on your web page. These controls that come free with HTML5 are limited in the extent to which they can be made fancy or as in ComboBox if you wanted the text and dropdown list to contain images for backgrounds or complex controls you would find this to be quite hard. Another new element that has been introduced in HTML5 is the canvas element. This element allows for drawing whatever you want on it using 
JavaScript.&nbsp;The current situation though is there are no controls you can use that are available that are purely based on the canvas. To plug this gap I have created a Canvas Control Library with all the common controls and advanced ones like TreeView which due to the nature of canvas allow for great control over the graphical presentation of the controls and their item contents. So in the case of the ComboBox example with my Canvas Control Libraries ComboBox adding images to the background of the text area and list drop down is quite easy. &nbsp;Also animated graphing and charting controls have been ported to first class Canvas Control Library controls.</p><p>Besides the screenshots in this article I am hosting the <a href="http://canvascontrollib.no-ip.org">ASP.NET based example web pages</a>&nbsp;and the &nbsp;<a href="http://canvascontrollib.no-ip.org:8080/phpexample1/public/default.php">PHP example running on Apache</a>&nbsp; and a &nbsp;<a href="http://canvascontrollib.no-ip.org/PhpExample1/Default.php">PHP example running on IIS</a>. &nbsp;You can check the new system out fully functional on any major browser. &nbsp;Also as there is constant new additions will now also tweet the changes on &nbsp;<a href="https://twitter.com/akshaysrin">Twitter</a>.&nbsp;&nbsp;Have created a &nbsp;<a href="http://www.facebook.com/pages/Canvas-Control-Library/345914235491607">Facebook page for the system</a>. &nbsp;So if you like the system are evaluating it or using it follow me on Twitter and like and watch the Facebook page alternatively or as well.&nbsp;</p><p>The main example is the FormsBased.aspx (<a href="http://canvascontrollib.no-ip.org/FormsBased.aspx">ASP.NET</a>/<a href="http://canvascontrollib.no-ip.org:8080/phpexample1/public/FormsBased.php">PHP on Apache</a>/<a href="http://canvascontrollib.no-ip.org/phpexample1/formsbased.php">PHP on IIS</a>/PHP on Ubuntu Linux) if you look at this you will notice the following differences between this new system of mine and the current normal old way of doing web pages with form user input requiring server postbacks and showing the new results on the client:&nbsp;</p><p>1) You do not move away from the page it acts like a Windows Application.</p><p>2) It has better usability the user can input information and get back information after the server has processed it in a quicker fashion that is more like the usability experience of a Windows WPF application.</p><p>3) Since you aren't downloading whole web pages over and over as you click your way to booking a ticket in the example its faster and more responsive to the user. &nbsp;So performance gains in other words.</p><p>4) The final seller is you are free of the limitations graphics presentation looks wise that you will be if you use regular HTML5 controls to build your forms based websites pages even if you are the best CSS3 skinner on the planet. &nbsp;So you can provide the best look and feel and the only limit is your artistic imagination not the technology which has been the limit so far.&nbsp;</p><h2><a name="UsingTheCode">Using the code</a></h2><p>The code for the JavaScript is downloadable from GitHub repository link for&nbsp;<a title="Canvas Control Library" href="https://github.com/akshaysrin/CanvasControlLibrary" target="_blank">Canvas Control Library</a>&nbsp;. Examples for ASP.NET are available currently in the same GitHub repository.</p><p><img src="http://www.codeproject.com/KB/HTML/410856/Screenshot1.png" /></p><p><strong><a name="LabelControl">Label Control :</a></strong>&nbsp;</p><p>The simplest element is Label control and to add a label to your canvas you would make the following 
JavaScript call from your web page after the canvas element on which you mean to draw the label as follows:&nbsp;</p><pre lang="jscript">createLabel(elemId, 'l1', 150, 10, 100, 20, 'Label 1', '#000000', 12, '12pt Ariel', null, highestDepth); </pre><p>The basic function call for&nbsp;
creating a&nbsp;label is:</p><pre lang="jscript">function createLabel(canvasid, controlNameId, x, y, width, height, text, textColor, textHeight, textFontString, drawFunction, depth, alignment, clickFunction, backgroundColor, autoAdjustWidth, tag, isHyperlink, url, nobrowserhistory, isnewbrowserwindow, nameofnewbrowserwindow, widthofnewbrowserwindow, heightofnewbrowserwindow, newbrowserwindowisresizable, newbrowserwindowhasscrollbars, newbrowserwindowhastoolbar, newbrowserwindowhaslocationorurloraddressbox, newbroserwindowhasdirectoriesorextrabuttons, newbrowserwindowhasstatusbar, newbrowserwindowhasmenubar, newbrowserwindowcopyhistory) </pre>
<p>So what this means is that the id of the canvas for example &quot;canvas1&quot; is passed in which is the canvas on which you want to draw is the first parameter to the function call.&nbsp;&nbsp;The second and third parameters x, y is the point location of the top left corner of the label you want to draw at&nbsp;on the canvas. The width and the height of the label. The text parameter is the text you want to display for the label in this case the label when drawn will display text Label 1 at location 150, 50 on the canvas1 canvas. The 
<code>textColor</code> is the color of the text you want drawn. The <code>textHeight</code> is essentially the same as the <code>textFontString</code> font point value which in this case is 12 as we are using 12 point Ariel font for drawing the label text. The 
<code>drawFunction</code> is an override so that if you wanted to draw something custom you could supply your own 
JavaScript canvas drawing code to draw the label in any custom way you like. The depth value is the layer on which the control will be drawn and normally you want to use the 
<code>highestDepth</code> variable value which is defined and maintained in the Canvas Control Libraries internal 
JavaScript code. You can also make the label into a hyperlink and supply the parameters.&nbsp; Look at button examples which provide using the extra hyperlink parameters.&nbsp;</p><p><strong><a name="ButtonControl">Button Control :</a></strong>&nbsp;</p>
<p>To add a button to your canvas you would make the following JavaScript call from your web page after the canvas element on which you mean to draw the button as follows:&nbsp;</p><pre lang="jscript">createButton(elemId, 'b1', 10, 10, 100, 30, 'Google Search', '#0000FF', 12, '12pt Ariel', 5, highestDepth, 1, 0, null, null, '#bee6fd', '#a7d9f5', '#eaf6fd', '#d9f0fc', '#3c7fb1', null, 1, 'http://www.google.com'); </pre><pre lang="jscript">createButton(elemId, 'b2', 50, 38, 100, 40, 'CodeProject', '#0000FF', 12, '12pt Ariel', 10, highestDepth + 1, 1, 1, null, null, '#bee6fd', '#a7d9f5', '#eaf6fd', '#d9f0fc', '#3c7fb1', null, 1, 'http://www.codeproject.com', 0, 1, 'CodeProject', '600', '400', 'no', 'no', 'no', 'no', 'no', 'no', 'no', 'no'); </pre><pre lang="jscript">createButton(elemId, 'b8', 500, 74, 250, 56, 'Custom Click Function', '#0000FF', 12, '12pt Ariel', 7, highestDepth + 1, 2, 1, function (canvasid, windowid) { invokeServerSideFunction('AjaxEx1.aspx', 'ClickMe', elemId, windowid, function () { alert('Did Postback'); }); }, null, '#bee6fd', '#a7d9f5', '#eaf6fd', '#d9f0fc', '#3c7fb1'); </pre>
<p>The basic function call for&nbsp;
creating a&nbsp;button is:</p><pre lang="jscript">createButton(canvasid, controlNameId, x, y, width, height, text, textColor, textHeight, textFontString, edgeRadius, depth, theme, hasgloss, clickFunction, drawFunction, bottomColorStart, bottomColorEnd, topColorStart, topColorEnd, borderColor, tag, isHyperlink, url, nobrowserhistory, isnewbrowserwindow,    nameofnewbrowserwindow, widthofnewbrowserwindow, heightofnewbrowserwindow, newbrowserwindowisresizable, newbrowserwindowhasscrollbars, newbrowserwindowhastoolbar, newbrowserwindowhaslocationorurloraddressbox, newbroserwindowhasdirectoriesorextrabuttons, newbrowserwindowhasstatusbar, newbrowserwindowhasmenubar, newbrowserwindowcopyhistory) </pre>
<p>The first example will draw a button on canvas1 at 10, 10 with a width of 100 pixels and a height of 40 pixels with blue 12 pt Ariel font button label text Google Search. The only new thing is that when you click the button you go the URL provided www.google.com. We do not provide a custom drawing 
JavaScript function so we set the <code>drawFunction</code> parameter to null. The parameters bottomColorStart, bottomColorEnd, topColorStart and topColorEnd define the bottom half gradient and top half gradient of the background of the button. The borderColor parameter draws the border line in that color. When isnewbrowserwindow is set to 1 as in the second example you provide all the parameters to customize the new browser window to display the URL in the case of second example www.codeproject.com. In the third example you don't use hyperlinks so you don't provide any of those parameters and just provide a custom javascript click function to do custom logic in the case of the example it pops up an alert box.</p><p>Themes the beautification begins with 2 themes for buttons 1 &amp; 2 with gloss and the screenshot for theme 1 is shown below:</p><p><img align="bottom" src="http://www.codeproject.com/KB/HTML/410856/Screenshot32.png" border="0" vspace="0" hspace="0" /></p><p>The screenshot for theme 2 is shown below which is a more complex theme:</p><p><img src="http://www.codeproject.com/KB/HTML/410856/Screenshot33.png" /></p>
<p><strong><a name="GridControl">Grid/ListBox Control :</a></strong>&nbsp;</p><p>To add a grid to your canvas you would make the following 
JavaScript call from your web page after the canvas element on which you mean to draw the grid as follows:&nbsp;</p>
<pre lang="jscript">createGrid(elemId, 'g1', 10, 150, 400, 90, highestDepth, [['123567891011121314', 'abcdefghijklmnopqrst', '000-89843-8983459'], ['2356789101112131415', 'bcdefghijklmnopqrstu', '000-89843-8983459'], ['35678910111213141516', 'cdefghijklmnopqrstuv', '000-89843-8983459'], ['45678910111213141516', 'defghijklmnopqrstuv', '000-89843-8983459'], ['5678910111213141516', 'efghijklmnopqrstuv', '000-89843-8983459'], ['678910111213141516', 'fghijklmnopqrstuv', '000-89843-8983459']], ['Numbers', 'Alphabets', 'GUIDS'], '#000000', 12, '12pt Ariel', '#000000', 14, '14pt Ariel', null, null, function (canvasid, windowid, c, r) { alert('you clicked cell number ' + c + ' at row number ' + r); }, 20, 30, [150, 150, 200], 1, '#b7bfc8', 1, '#fbfbfb', '#d9dde1', '#f6f8fb', '#e7e7e7', '#eaf1ff', '#d7e5ff');  </pre>
<p>The basic function call for&nbsp;
creating a&nbsp;grid is:</p><pre lang="jscript">createGrid(canvasid, controlNameId, x, y, width, height, depth, rowData, headerData, rowDataTextColor, rowDataTextHeight, rowDataTextFontString, headerDataTextColor, headerDataTextHeight, headerDataTextFontString, drawRowDataCellFunction, drawHeaderCellFunction, cellClickFunction, dataRowHeight, headerRowHeight, columnWidthArray, hasBorder, borderColor, borderLineWidth, headerbackgroundstartcolor, headerbackgroundendcolor, altrowbgcolorstart1, altrowbgcolorend1, altrowbgcolorstart2, altrowbgcolorend2, tag) </pre>
<p>In the <code>createGrid</code> function one of the new parameters is <code>rowData</code> which is simply an array which contains an array for each row which contains the cell text to draw for each cell. The next array 
<code>headerData</code> is an array containing the header cell text to draw for each header row. One of the advantages is that the header row stays put on scrolling the contents of the grid and only the rowData contents rows and cells that is scroll. You can custom draw the cell contents by passing in a 
JavaScript function which draws them for the <code>drawRowDataCellFunction</code> which in the examples case we use the default drawing method supplied by passing in null. You can do the same for drawing the header cells which in the examples case is null so default drawing method will be used. I have supplied a 
<code>cellClickFunction</code> which simply pops up a message box informing you which cell at which row you clicked on the grid but you can change this of course to do whatever complex business or game logic you need. The 
<code>dataRowHeight</code> is the height of each row which has to be uniform and fixed and in the example is set to 20 pixels. Same for the header row height which is set to 30 pixels. The 
<code>columnWidthArray</code> allows you to pass in an array containing the width's of all the columns in your grid. The rest of the three parameters concern how to draw the border of the grid. The last 6 parameters are all used to gradient paint the header and alternate row backgrounds.&nbsp;</p>
<p>In the case of a ListBox all you have to do is create a grid with only 1 column. That is why I have not provided a separate control for ListBox.&nbsp;</p>
<p><strong><a name="ComboBoxControl">ComboBox Control</a></strong>&nbsp;</p><p>To add a ComboBox to your canvas you would make the following 
JavaScript call from your web page after the canvas element on which you mean to draw the&nbsp;
ComboBox&nbsp;as follows:&nbsp;&nbsp;</p><pre lang="jscript">createComboBox(elemId, 'cb1', 10, 280, 200, 20, highestDepth, ['Mumbai','Pune','Juhu','Phoenix','London','New York','San Fransisco','Los Angeles','Houston','Boston'], null, null, null, null, null, '#364635', 10, '10pt Ariel', '#1b213b', 10, '10pt Ariel'); </pre>
<p>The basic function call for create&nbsp;ComboBox&nbsp;is:</p><pre lang="jscript">createComboBox(canvasid, controlNameId, x, y, width, height, depth, data, drawTextAreaFunction, drawButtonFunction, drawListAreaFunction, buttonClickFunction, listAreaClickFunction, textAreaTextColor, textAreaTextHeight, textAreaFontString, listAreaTextColor, listAreaTextHeight, listAreaFontString, onSelectionChanged, tag) </pre>
<p>The data parameter is an array containing the list of strings to display in the dropdown list area. Some of the new parameters here are 
<code>drawTextAreaFunction</code>, <code>drawButtonFunction</code>, <code>drawListAreaFunction</code> which are all passed in as null in the example using default drawing capabilities. You can override these to completely customize the drawing of the ComboBox.</p>
<p><strong><a name="CheckBoxControl">CheckBox Control</a></strong>&nbsp;</p><p>To add a CheckBox to your canvas you would make the following 
JavaScript call from your web page after the canvas element on which you mean to draw the CheckBox as follows:&nbsp;&nbsp;</p><pre lang="jscript">createCheckbox(elemId, 'chk1', 150, 320, highestDepth, 0); </pre>
<p>The basic function call for&nbsp;
creating a&nbsp;CheckBox is:&nbsp;</p><pre lang="jscript">createCheckbox(canvasid, controlNameId, x, y, depth, status, tag) </pre>
<p>In this case the new parameter is status which is 1 for checked and 0 for not checked.</p>
<p><strong><a name="RadioButtonGroupControl">Radio Button Group Control :</a></strong>&nbsp;</p><p>To add a Radio Button Group to your canvas you would make the following 
JavaScript call from your web page after the canvas element on which you mean to draw the Radio Button Group as follows:&nbsp;&nbsp;</p>
<pre lang="jscript">createRadioButtonGroup(elemId, 'rg1', 10, 350, 0, highestDepth, 'test1', ['Dog', 'Cat', 'Horse', 'Cow', 'Giraffe'], 0, '#000000', '10pt Ariel', 10, 10); </pre>
<p>The basic function call for&nbsp;
creating a&nbsp;Radio Button Group is:&nbsp;</p><pre lang="jscript">createRadioButtonGroup(canvasid, controlNameId, x, y, alignment, depth, groupname, labels, selectedid, labelTextColor, labelFontString, labelTextHeight, radius, tag) </pre>
<p>Some of the new parameters are alignment which is right now only possible to set it to 0 and is ignored in the code and will draw the radio buttons in a horizontal line. Later on you will be set it to 1 and have it draw the radio buttons vertically stacked. The 
<code>groupname</code> parameter is the name of the radio button group for easy identification and is test1 in the example. The labels parameter is an array containing the labels text for each radio button and will be drawn in the order supplied. The 
<code>selectedid</code> parameter is the index into the array to start with that is selected.</p>
<p><strong><a name="ImageControl">Image Control :</a></strong>&nbsp;</p><p>To add an Image to your canvas you would make the following 
JavaScript call from your web page after the canvas element on which you mean to draw the Image as follows:&nbsp;</p><pre lang="jscript">createImage(elemId, 'i1', 10, 400, 64, 64, highestDepth, 'test.png', function (canvasid, windowid) { alert('You clicked the image'); }); </pre>
<p>The basic function call for&nbsp;
creating a&nbsp;Image is:</p><pre lang="jscript">createImage(canvasid, controlNameId, x, y, width, height, depth, imgurl, clickFunction, tile, tag, isHyperlink, url, nobrowserhistory, isnewbrowserwindow, nameofnewbrowserwindow, widthofnewbrowserwindow, heightofnewbrowserwindow, newbrowserwindowisresizable, newbrowserwindowhasscrollbars, newbrowserwindowhastoolbar, newbrowserwindowhaslocationorurloraddressbox, newbroserwindowhasdirectoriesorextrabuttons, newbrowserwindowhasstatusbar, newbrowserwindowhasmenubar, newbrowserwindowcopyhistory) </pre>
<p>The new parameters here is the <code>imgurl</code> which as it suggests is the URL link path to the image to draw and 
<code>clickFunction</code> is the function to be executed when the image is clicked which in the case of the example pops up a message 'You clicked the image'. Again this image like button and label can be turned into hyperlinks. Look at button for a description of how to specify the optional parameters.&nbsp;</p>
<p><strong><a name="TreeViewControl">TreeView Control :</a></strong>&nbsp;</p><p>To add an TreeView to your canvas you would make the following 
JavaScript call from your web page after the canvas element on which you mean to draw the TreeView as follows:&nbsp;</p><pre lang="jscript">The example is still to be created by me. </pre>
<p>The basic function call for&nbsp;
creating a&nbsp;TreeView is:</p><pre lang="jscript">createTreeView(canvasid, controlNameId, x, y, width, height, depth, nodes, textcolor, textfontstring, textheight, clickNodeFunction, tag, hasicons, iconwidth, iconheight) </pre>
<p>The nodes parameter replaces the data parameter from the old version. &nbsp;You do not create this yourself any longer you instead use the helper function addChildNodes(nodes, parentnode, imageurl, expanded, label, customextrainfo). &nbsp;Also each node format is { TreeviewNodeInstancesParentNode: parentnode, TreeviewNodeInstancesRootNodes: nodes, ImageURL: imageurl, Expanded: expanded, ChildNodes: new Array(), Label: label, CustomExtraInfo: customextrainfo&nbsp;}. &nbsp;This is self explanatory. &nbsp;The <code>clickNodeFunction</code> is the 
JavaScript function to execute when a node is clicked which in the case of the example just pops up a message giving the id col index value of the node.&nbsp;&nbsp;Now the node array can have an additional element the URL of an icon image to display so for example a node will be [2,1,'Test',1,'MyImage.png']. &nbsp;If you are using icons then hasicons should be 1 and you must provide width and height and all icons therefore obviously must be same width and height or there will be dispay errors.&nbsp;</p>
<p><strong><a name="ProgressBarControl">ProgressBar Control :</a></strong>&nbsp;</p><p>To add an ProgressBar to your canvas you would make the following JavaScript call from your web page after the canvas element on which you mean to draw the ProgressBar as follows:&nbsp;</p><pre lang="jscript">createProgressBar(elemId, 'pg2', 10, 290, 200, 20, highestDepth, '#33ec25', 100, 0, 60); </pre>
<p>The basic function call for&nbsp;
creating a&nbsp;ProgressBar is:</p><pre lang="jscript">createProgressBar(canvasid, controlNameId, x, y, width, height, depth, color, maxvalue, minvalue, currentvalue, tag) </pre><p>Color is the color of the progress bar. The maxvalue parameter is the maximum value or when progress is 100% which is the width of the control. The minvalue parameter is 0 in this example but if you wanted to treat say 30 out of 100 as showing a progress bar at 0% which is no length then this parameter can be useful. The currentvalue is the value of the progressbar and you can use the setProgressBarCurrentValue function to change this value whenever you want to show a different percentage of progress the progressbar is measuring for you. The windowid parameter for this function is returned by the createProgressBar function so you can save this in a variable and pass it in when needed.&nbsp;</p>
<p><strong><a name="SliderControl">Slider Control :</a></strong>&nbsp;</p><p>To add a Slider to your canvas you would make the following JavaScript call from your web page after the canvas element on which you mean to draw the Slider as follows:&nbsp;&nbsp;</p><pre lang="jscript">createSlider(elemId, 's2', 10, 350, 200, 20, highestDepth, 10, 100, 0, 50); </pre>
<p>The basic function call for&nbsp;
creating a&nbsp;Slider is:&nbsp;</p><pre lang="jscript">createSlider(canvasid, controlNameId, x, y, width, height, depth, handlewidth, maxvalue, minvalue, value, tag) </pre><p>You can specify the size of the handle on the slider throught height and handlewidth parameters. The maximum value and the minimum value and the current value which is the position of the handle on the slider have to also be provided as parameters.&nbsp;&nbsp;</p>
<p><strong><a name="PanelControl">Panel Control :</a></strong>&nbsp;</p><p>To add a Panel to your canvas you would make the following JavaScript call from your web page after the canvas element on which you mean to draw the Panel as follows:&nbsp;&nbsp;</p><pre lang="jscript">var panelwindowid = createPanel(elemId, 'p1', 5, 50, 150, 140, highestDepth, 1, '#c8c8c8', 1, '#d1ddff', '#a7afc6');
registerChildWindow(elemId, createProgressBar(elemId, 'pg1', 10, 100, 200, 20, highestDepth, '#33ec25', 100, 0, 60), panelwindowid);
registerChildWindow(elemId, createSlider(elemId, 's1', 10, 150, 200, 20, highestDepth, 10, 100, 0, 50), panelwindowid); </pre><pre lang="jscript">var panelwindowid2 = createPanel(elemId, 'p2', 5, 250, 150, 140, highestDepth, 1, '#c8c8c8', 1, '#d1ddff', '#a7afc6', 1, 150, 0, 'Test Panel', '#000000', 12, '12pt Ariel', '#cfcfcf', '#ababab', 20, '#495be5', 1, 7);
registerChildWindow(elemId, createProgressBar(elemId, 'pg2', 10, 290, 200, 20, highestDepth, '#33ec25', 100, 0, 60), panelwindowid2);
registerChildWindow(elemId, createSlider(elemId, 's2', 10, 350, 200, 20, highestDepth, 10, 100, 0, 50), panelwindowid2);
</pre><pre lang="jscript">var panelwindowid3 = createPanel(elemId, 'p3', 5, 400, 150, 140, highestDepth, 1, '#c8c8c8', 1, '#d1ddff', '#a7afc6', 1, 150, 0, 'Test Panel', '#000000', 12, '12pt Ariel', '#cfcfcf', '#ababab', 20, '#495be5', 0, 7);
registerChildWindow(elemId, createProgressBar(elemId, 'pg3', 10, 430, 200, 20, highestDepth, '#33ec25', 100, 0, 60), panelwindowid3);
registerChildWindow(elemId, createSlider(elemId, 's3', 10, 470, 200, 20, highestDepth, 10, 100, 0, 50), panelwindowid3);
</pre><pre lang="jscript">var panelwindowid3 = createPanel(elemId, 5, 350, 150, 140, highestDepth, 1, '#c8c8c8', 1, '#d1ddff', '#a7afc6', 1, 150, 0, 'Test Panel', '#000000', 12, '12pt Ariel', '#cfcfcf', '#ababab', 20, '#495be5', 0, 7);
registerChildWindow(elemId, createProgressBar(elemId, 10, 380, 200, 20, highestDepth, '#33ec25', 100, 0, 60), panelwindowid3);
registerChildWindow(elemId, createSlider(elemId, 10, 420, 200, 20, highestDepth, 10, 100, 0, 50), panelwindowid3);</pre>
<p>The basic function call for creating a Panel is:&nbsp;</p>
<pre lang="jscript">createPanel(canvasid, controlNameId, x, y, width, height, depth, hasBorder, borderColor, hasBackgroundGradient, backgroundStartColor, backgroundEndColor, iscollapsable, collapsedWidth, collapsedHeight, panellabel, panelLabelTextColor, panelLabelTextHeight, panelLabelTextFontString, headerBackgroundStartColor, headerBackgroundEndColor, headerheight, expandCollapseButtonColor, isexpanded, expandCollapseButtonRadius, tag) </pre>
<p>The panel creation first example is nothing other than a rectangle with a gradient filled as specified by the parameters. To add child controls to the panel you use the registerChildWindow function. In this case I have attached a slider and a progress bar controls to the panel. As you will notice in the screenshot below they are clipped to the region defined by their parent control the panels boundaries. The second and third examples show how to make an expandable collapsable&nbsp;&nbsp;panel. The second example starts the panel expanded and the third collapsed.&nbsp;</p>
<p><img src="http://www.codeproject.com/KB/HTML/410856/Screenshot6.png" /></p><p><strong><a name="CalenderControl">Calender Control :</a></strong>&nbsp;</p>
<p>To add a Calender to your canvas you would make the following JavaScript call from your web page after the canvas element on which you mean to draw the TeeView as follows:&nbsp;</p><pre lang="jscript">createCalendar(elemId, 'cal1', 10, 10, 358, 408, highestDepth, 'July', '2012', '3 July 2012', 50, 50, 50, '#7979AE', '#bbbbc8', '#202020', 16, '16pt Ariel', '#000000', 12, '12pt Ariel', '#D0D0D0', 12, '12pt Ariel', '#d2d2fd', 12, '12pt Ariel', '#9898b7', '#FFFFFF', 12, '12pt Ariel', '#b4b4ff', '#d3d3fb', function (canvasid, windowid, selectedDay) { alert('You selected the date ' + selectedDay.toString()); }, '#6f7791', 12, '12pt Ariel');  </pre>
<p>The basic function call for create Calender is:&nbsp;</p><pre lang="jscript">createCalendar(canvasid, controlNameId, x, y, width, height, depth, visibleMonth, visibileYear, selectedDay, dayCellWidth, dayCellHeight, headerHeight, headerBackgroundColor, bodyBackgroundColor, textHeaderColor, textHeaderHeight, textHeaderFontString, dayDateActiveColor, dayDateActiveTextHeight, dayDateActiveTextFontString, dayDateInactiveTextColor, dayDateInactiveTextHeight, dayDateInactiveTextFontString, selectedDayTextColor, selectedDayTextHeight, selectedDayTextFontString, selectedDayHighLightColor, todayTextColor, todayTextHeight, todayTextFontString, todayHighLightColor, mouseoverHightlightColor, ondayClickFunction, dayLabelTextColor, dayLabelTextHeight, dayLabelTextFontString, tag) </pre>
<p>The month and year is supplied as full month name example July and year number example 2012 through the visibleMonth and visibleYear parameters. The <code>selectedDay</code> parameter when supplied will highlight that day on the calender as being selected which changes as the user clicks on a day. The width and height of a day cell is supplied through <code>dayCellWidth</code> and <code>dayCellHeight</code> parameters. The height of the header where the month name and year with buttons is supplied by the headerHeight parameter. dayDateActive... parameters supply the information to draw the dates for days that are in the visible month. dayDateInactive... parameters for those dates on the calender that are not in the visible month. today... parameters supply how to draw today's date. The <code>ondayClickFunction</code> supplies an ability for you to do custom logic when a day is clicked on the calender. dayLabel... parameters supply how to draw the header names of the days example Mon, Tue, etc.</p>
<p>A screenshot of the calender example follows:</p><p><img align="bottom" src="http://www.codeproject.com/KB/HTML/410856/Screenshot3.png" border="0" vspace="0" hspace="0" />&nbsp;</p><p>Small calender example javascript:&nbsp;&nbsp;</p><pre lang="jscript">createCalendar(elemId, 'cal2', 10, 500, 148, 168, highestDepth, 'July', '2012', '3 July 2012', 20, 20, 20, '#7979AE', '#bbbbc8', '#202020', 8, '8pt Ariel', '#000000', 8, '8pt Ariel', '#D0D0D0', 8, '8pt Ariel', '#d2d2fd', 8, '8pt Ariel', '#9898b7', '#FFFFFF', 8, '8pt Ariel', '#b4b4ff', '#d3d3fb', function (canvasid, windowid, selectedDay) { alert('You selected the date ' + selectedDay.toString()); }, '#6f7791', 8, '8pt Ariel');  </pre><p>A screenshot of the small calender example follows:&nbsp;</p><p><img src="http://www.codeproject.com/KB/HTML/410856/Screenshot4.png" /></p>
<p><strong><a name="DatePickerControl">DatePicker Control :</a></strong>&nbsp;</p><p>To add a DatePicker&nbsp;to your canvas you would make the following JavaScript call from your web page after the canvas element on which you mean to draw the DatePicker as follows:&nbsp;</p><pre lang="jscript">createDatePicker(elemId, 'cdp1', 10, 700, 148, 20, highestDepth, 'July', '2012', '3 July 2012', 20, 20, 20, '#7979AE', '#bbbbc8', '#202020', 8, '8pt Ariel', '#000000', 8, '8pt Ariel', '#D0D0D0', 8, '8pt Ariel', '#d2d2fd', 8, '8pt Ariel', '#9898b7', '#FFFFFF', 8, '8pt Ariel', '#b4b4ff', '#d3d3fb', null, '#6f7791', 8, '8pt Ariel', '#000000', 12, '12pt Ariel', 168);  </pre>
<p>The basic function call for create Calender is:&nbsp;</p><pre lang="jscript">createDatePicker(canvasid, controlNameId, x, y, width, height, depth, visibleMonth, visibileYear, selectedDay, dayCellWidth, dayCellHeight, headerHeight, headerBackgroundColor, bodyBackgroundColor, textHeaderColor, textHeaderHeight, textHeaderFontString, dayDateActiveColor, dayDateActiveTextHeight, dayDateActiveTextFontString, dayDateInactiveTextColor, dayDateInactiveTextHeight, dayDateInactiveTextFontString, selectedDayTextColor, selectedDayTextHeight, selectedDayTextFontString, selectedDayHighLightColor, todayTextColor, todayTextHeight, todayTextFontString, todayHighLightColor, mouseoverHightlightColor, ondayClickFunction, dayLabelTextColor, dayLabelTextHeight, dayLabelTextFontString, textboxAreaTextColor, textboxAreaTextHeight, textboxAreaTextFontString, calenderHeight, tag) </pre>
<p>All the parameters are pretty much same as calender control. The difference is the calenderHeight and not height determines the dropdown calender height. The height defines the height of the textbox area and corresponding size of the button which is square. Three new parameters textboxAreaTextColor, textboxAreaTextHeight and textboxAreaTextFontString all define how the text which is the selected date in dd/mm/yyyy format will be drawn.</p>
<p>A screenshot of the datepicker control with the dropdown calender showing is provided below:</p>
<p><img src="http://www.codeproject.com/KB/HTML/410856/Screenshot5.png" /></p><p><strong><a name="AnimatedBarGraphControl">Animated Bar Graph Control :</a></strong>&nbsp;</p><p>To add an animated bar graph control to your canvas you would make the following JavaScript call from your web page after the canvas element on which you mean to draw the bar graph as follows:&nbsp;&nbsp;</p><pre lang="jscript">createBarGraph(elemId, 'bg1', 500, 500, 400, 300, highestDepth, [['GM', 50, '#FF0000'], ['Ford', 30, '#00FF00'], ['Chrysler', 20, '#0000FF']], 100, 5, &quot;Auto Industry %'s&quot;, '#000000', 12, '12pt Ariel', 50, '#000000', 10, '10pt Ariel', 50, 20, function (canvasid, windowid, i) { var barGraphProps = getBarGraphProps(canvasid, windowid); alert('You clicked on the bar labeled:: ' + barGraphProps.Data[i][0]); }, 1, 100); </pre>
<p>The basic function call for creating a bar graph is:&nbsp;</p><pre lang="jscript">createBarGraph(canvasid, controlNameId, x, y, width, height, depth, data, maxvalue, nummarksy, title, titletextcolor, titletextheigth, titletextfontstring, barwidth, axisLabelsTextColor, axisLabelsTextHeight, axisLabelsTextFontString, marginleft, gapbetweenbars, barClickFunction, haslegend, marginright, tag) </pre>
<p>The data parameters is an array of arrays. Each bar is defined by a label, a number and the color of the bar. The maxvalue is the parameter for the maxvalue of the y-axis. The nummarksy is the number of marks on the y-axis. Title parameters supply how to draw the title. The barwidth is the width of each bar drawn per label supplied in the data array.&nbsp;The axislabel... parameters supply how to draw the axis labels and the label inside each bar. The marginleft parameter is how much space to leave to the left of the y-axis. The gapbetweenbars parameter defines the gap between each bar. The <code>barClickFunction</code> allows you to do some custom action when a bar is clicked. In the example it pops up an alert which gives the label text for the bar clicked.</p>
<p>A screenshot of the bar graph example follows:&nbsp;</p><p><img align="bottom" src="http://www.codeproject.com/KB/HTML/410856/Screenshot7.png" border="0" vspace="0" hspace="0" />&nbsp;</p>
<p><strong><a name="AnimatedPieChartControl">Animated Pie Chart Control :</a></strong>&nbsp;</p><p>To add an animated pie chart control to your canvas you would make the following JavaScript call from your web page after the canvas element on which you mean to draw the pie chart as follows:&nbsp;&nbsp;&nbsp;</p><pre lang="jscript">createPieChart(elemId, 'pc1', 10, 10, 500, 336, highestDepth, [['GM', 50, '#FF0000'], ['Ford', 30, '#00FF00'], ['Chrysler', 20, '#0000FF']], &quot;Auto Industry %'s&quot;, '#000000', 10, '10pt Ariel', '#000000', 10, '10pt Ariel', function (c, w, i) { var p = getPieChartProps(c, w); alert(&quot;You clicked on slice for &quot; + p.Data[i][0]); }); </pre>
<p>The basic function call for creating a bar graph is:&nbsp;</p><pre lang="jscript">createPieChart(canvasid, controlNameId, x, y, width, height, depth, data, title, titletextcolor, titletextheight, titletextfontstring, labeltextcolor, labeltextheight, labeltextfontstring, sliceClickFunction, tag) </pre>
<p>The data parameters is an array of arrays. Each pie slice is defined by a label, a number and the color of the pie slice. The actual size radius of the pie is calculated as the height of the control minus the title text height minus two times the label text height minus 24 which is basically a height spacing of four pixels around title and bottom and top possible labels. So if you want a smaller or bigger circle just adjust the height of the window. &nbsp;The slice click function is what is called when the user clicks on a pie slice and you are provided with the canvas id, window id and the index into the data array for which data elements slice was clicked. &nbsp;In the example it pops an alert saying you clicked GM, Ford or Chrysler's pie slice.&nbsp;</p>
<p>A screenshot of the example pie chart follows with no slice selected i.e. clicked on by the user:&nbsp;&nbsp;&nbsp;</p><p><img align="bottom" style="font-size: 13px;" src="http://www.codeproject.com/KB/HTML/410856/Screenshot8.png" border="0" vspace="0" hspace="0" />&nbsp;</p><p>A screenshot follows for the Chrysler pie slice clicked on by the user for the example:</p><p><img align="bottom" src="http://www.codeproject.com/KB/HTML/410856/Screenshot15.png" border="0" vspace="0" hspace="0" />&nbsp;</p>
<p><strong><a name="AnimatedMultiLineGraphControl">Animated Multi Line Graph Control :</a></strong>&nbsp;</p><p>To add an animated multi line graph control to your canvas you would make the following JavaScript call from your web page after the canvas element on which you mean to draw the multi line graph as follows:&nbsp;&nbsp;&nbsp;&nbsp;</p><pre lang="jscript">createLineGraph(elemId, 'lg1', 10, 550, 400, 336, highestDepth, [[[[10, 80], [20, 50], [30, 75], [40, 34], [50, 20], [60, 80], [70, 68], [80, 90], [90, 45]], '#00FF00'], [[[10, 45], [20, 70], [30, 35], [40, 64], [50, 50], [60, 30], [70, 40], [80, 70], [90, 90]], '#FF0000']], 100, 5, 100, 5, 'Automotive Sales', '#000000', 10, '10pt Ariel', '#000000', 10, '10pt Ariel', function (canvasid1, windowid1, i) { alert(i.toString()); }, 50);  </pre><pre lang="jscript">createLineGraph(elemId, 'lg2', 550, 10, 400, 336, highestDepth, [[[['A1', 80], ['A2', 50], ['A3', 75], ['A4', 34], ['A5', 20], ['A6', 80], ['A7', 68], ['A8', 90], ['A9', 45], ['A10', 68]], '#00FF00'], [[['A1', 45], ['A2', 70], ['A3', 35], ['A4', 64], ['A5', 50], ['A6', 30], ['A7', 40], ['A8', 70], ['A9', 90], ['A10', 28]], '#FF0000']], 100, 5, 100, 5, 'Automotive Sales', '#000000', 10, '10pt Ariel', '#000000', 10, '10pt Ariel', function (canvasid1, windowid1, i) { alert(i.toString()); }, 50, 1); </pre>
<p>The basic function call for creating a multi line graph is:&nbsp;&nbsp;&nbsp;</p><pre lang="jscript">createLineGraph(canvasid, controlNameId, x, y, width, height, depth, data, xmaxvalue, nummarksx, ymaxvalue, nummarksy, title, titletextcolor, titletextheight, titletextfontstring, axislabelstextcolor, axislabelstextheight, axislabelstextfontstring, clickFunction, marginleft, islabeledxvalues, tag) </pre>
<p>The data parameters is an array of arrays. Each line is defined by an array of x, y values and a color of the line. You can provide multiple such sets for multiple lines or just one set for one line. The click function gets a value i which is the index of the line set that was clicked on. So you can execute custom logic depending on which line the user clicks on which is a different data set.</p>
<p>A screenshot for the multi line graph example with last optional parameter missing as this uses numbers and not labels on the xaxis follows:&nbsp;</p><p><img align="bottom" style="font-size: 13px;" src="http://www.codeproject.com/KB/HTML/410856/Screenshot9.png" border="0" vspace="0" hspace="0" />&nbsp;</p><p>The screenshot for the second example which uses labels on the xaxis so it sets the last optional parameter to 1:</p><p><img align="bottom" src="http://www.codeproject.com/KB/HTML/410856/Screenshot10.png" border="0" vspace="0" hspace="0" />&nbsp;</p><p><strong><a name="AnimatedGaugeChartControl">Animated Gauge Chart Control :</a></strong>&nbsp;</p>
<p>To add an animated gauge chart control to your canvas you would make the following JavaScript call from your web page after the canvas element on which you mean to draw the gauge chart as follows:&nbsp;&nbsp;&nbsp;</p><pre lang="jscript">createGauge(elemId, 'g1', 10, 950, 350, 350, highestDepth, [0, 100, [0, 30, '#FF0000'], [30, 60, '#FFF000'], [60, 100, '#00FF00'], 10, 5, 80], 'Automotive Efficiency %', '#000000', 16, '16pt Ariel', 150, '#FFFFFF', 10, '10pt Ariel');
</pre>The basic function call for creating a gauge chart is:&nbsp;<pre lang="jscript">createGauge(canvasid, controlNameId, x, y, width, height, depth, data, title, titletextcolor, titletextheight, titletextfontstring, gaugeradius, gaugelabeltextcolor, gaugelabeltextheight, gaugelabeltextfontstring, tag) </pre>
<p>The data parameter is an array of arrays. The first element in the main array which is 0 in the example is the minimum value and the second which is 100 in the example is maximum value. &nbsp;The second element in the main array is an array which defines the first arc from left which in the case of the example goes from value 0 to 30 and is of color red fill. &nbsp;The third element is an array which defines the second arc on the gauge which is from value 30 to 60 range and is yellow. &nbsp;The next element is again an array defining the last arc which in the example is from value 60 to 100 and is green. &nbsp;The next element in the main array is 10 which is the number of major marks and the next one 5 which draws marks between each major mark. &nbsp;Finally the last element is the value to point at which in the case of the example is 80.</p>
<p>A screenshot of the gauge chart example follows:</p><p><img align="bottom" src="http://www.codeproject.com/KB/HTML/410856/Screenshot11.png" border="0" vspace="0" hspace="0" />&nbsp;</p>
<p><strong><a name="AnimatedRadarGraphControl">Animated Radar Graph Control :</a></strong>&nbsp;</p>
<p>To add an animated radar graph control to your canvas you would make the following JavaScript call from your web page after the canvas element on which you mean to draw the radar graph as follows:&nbsp;&nbsp;&nbsp;&nbsp;</p><pre lang="jscript">createRadarGraph(elemId, 'rg1', 400, 950, 350, 400, highestDepth, [10, 20, 30, 40, 50, 60], 60, '#5f69b3', 6, 'Test Radar Graph', '#000000', 16, '16pt Ariel', '#000000', 10, '10pt Ariel');
</pre>The basic function call for creating a gauge chart is:&nbsp;<pre lang="jscript">createRadarGraph(canvasid, controlNameId, x, y, width, height, depth, data, maxvalue, colorstr, nummarks, title, titletextcolor, titletextheight, titletextfontstring, marklabeltextcolor, marklabeltextheight, marklabeltextfontstring, tag) </pre>
<p>The data parameter is a simple list of numbers which will be drawn out one on each axis per number. &nbsp;The maxvalue parameter should be the maximum value for one axis. &nbsp;The colorstr is the color you want to paint for the radar region.</p>
<p><img align="bottom" style="font-size: 13.33px;" src="http://www.codeproject.com/KB/HTML/410856/Screenshot12.png" border="0" vspace="0" hspace="0" />&nbsp;</p>
<p><strong><a name="AnimatedLineAreaGraphControl">Animated Line Area Graph Control :</a></strong>&nbsp;</p>
<p>To add an animated line area graph control to your canvas you would make the following JavaScript call from your web page after the canvas element on which you mean to draw the line area graph as follows:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</p><pre lang="jscript">createLineAreaGraph(elemId, 'lag1', 1000, 10, 400, 400, highestDepth, [[[10, [20, 30, 10]], [20, [50, 30, 20]], [30, [20, 40, 30]], [40, [10, 20, 40]], [50, [20, 20, 10]], [60, [40, 40, 20]], [70, [50, 10, 10]], [80, [10, 20, 10]], [90, [20, 30, 10]], [100, [40, 20, 10]]], ['#FF0000', '#00FF00', '#0000FF']], 100, 100, 5, 5, 'Regional Sales', '#000000', 16, &quot;normal 16px 'Trebuchet MS', Verdana, Arial, Helvetica, sans-serif&quot;, '#000000', 10, '10pt Ariel', 50); </pre><pre lang="jscript">createLineAreaGraph(elemId, 'lag2', 1450, 10, 400, 400, highestDepth, [[['A1', [20, 30, 10]], ['A2', [50, 30, 20]], ['A3', [20, 40, 30]], ['A4', [10, 20, 40]], ['A5', [20, 20, 10]], ['A6', [40, 40, 20]], ['A7', [50, 10, 10]], ['A8', [10, 20, 10]], ['A9', [20, 30, 10]], ['A10', [40, 20, 10]]], ['#FF0000', '#00FF00', '#0000FF']], 100, 100, 5, 5, 'Regional Sales', '#000000', 16, &quot;normal 16px 'Trebuchet MS', Verdana, Arial, Helvetica, sans-serif&quot;, '#000000', 10, '10pt Ariel', 50, 1);
</pre>The basic function call for creating a line area graph is:&nbsp;&nbsp;&nbsp;<pre lang="jscript">createLineAreaGraph(canvasid, controlNameId, x, y, width, height, depth, data, xmaxvalue, ymaxvalue, nummarksx, nummarksy, title, titletextcolor, titletextheight, titletextfontstring, axislabelscolor, axislabelsheight, axislabelsfontstring, marginleft, islabeledonxaxis, tag)  </pre>
<p>The data parameter is an array of arrays which start with the x value and the set of y values for that x value in an array. &nbsp;The limitation that each x must have consistent number of y values. &nbsp;The second element of the main array is a array of colors to be used for the regions and must be the same number of colors as the number of y values per x value. &nbsp;If you want to have labels i.e. text on the x-axis as in the second example then just provide islabeledonxaxis as 1 and if you are providing numbers then don't supply it as all as in the first example which uses numbers on the x-axis.&nbsp;</p>
<p>A screenshot of the example follows for the first example with numbers:&nbsp;</p>
<p><img align="bottom" style="font-size: 13.33px;" src="http://www.codeproject.com/KB/HTML/410856/Screenshot13.png" border="0" vspace="0" hspace="0" />&nbsp;</p>
<p>A screenshot follows for the second examples which uses text on the x-axis values:</p>
<p><img align="bottom" src="http://www.codeproject.com/KB/HTML/410856/Screenshot18.png" border="0" vspace="0" hspace="0" />&nbsp;</p>
<p>Notice the only difference between the two charts is the labels on the x-axis because the x values are different between the two charts.&nbsp;</p>
<p><strong><a name="CandlesticksGraphControl">Candlesticks Graph Control :</a></strong>&nbsp;</p>
<p>To add a candlesticks graph control to your canvas you would make the following JavaScript call from your web page after the canvas element on which you mean to draw the candlesticks graph as follows:&nbsp;&nbsp;&nbsp;&nbsp;</p><pre lang="jscript">createCandlesticksGraph(elemId, 'cg1', 1000, 500, 350, 400, highestDepth, [[30, 70, 20, 80], [10, 30, 5, 35], [50, 30, 23, 80]], [[0, 'GM'], [1, 'Ford'], [2, 'Chrysler']], 75, 100, 5, 'Automotive Stocks', '#000000', 16, '16pt Ariel', 20, '#586d8c', '#305791', 50, '#000000', 10, '10pt Ariel');
</pre>The basic function call for creating a candlesticks graph is:&nbsp;&nbsp;<pre lang="jscript">createCandlesticksGraph(canvasid, controlNameId, x, y, width, height, depth, data, xmarkslabeldata, xmarkswidth, ymaxvalue, nummarksy, title, titlecolor, titleheight, titlefontstring, candlebodywidth, candelbodycolorstr, candellinecolorstr, marginleft, axislabelscolor, axislabelsheight, axislabelsfontstring, tag)  </pre>
<p>The data parameter is an array of arrays in which each array has an open, close, low, high values. &nbsp;If the open value is less than the close value then the candlestick will be filled if not it will be outlined. &nbsp;You can provide a color for the candlesticks.</p>
<p>A screenshot of the example follows:</p><p><img align="bottom" style="font-size: 13.33px;" src="http://www.codeproject.com/KB/HTML/410856/Screenshot14.png" border="0" vspace="0" hspace="0" /></p>
<p><strong><a name="DoughnutChartControl">Doughnut Chart Control :</a></strong>&nbsp;</p>
<p>To add a doughnut chart control to your canvas you would make the following JavaScript call from your web page after the canvas element on which you mean to draw the doughnut chart as follows:&nbsp;&nbsp;&nbsp;&nbsp;</p><pre lang="jscript">createDoughnutChart(elemId, 'dgc1', 1000, 950, 450, 450, highestDepth, [['GM', 50, '#FF0000'], ['Ford', 30, '#00FF00'], ['Chrysler', 20, '#0000FF']], &quot;Auto Industry %'s&quot;, '#000000', 16, '16pt Ariel', 80, 25, '#000000', 10, '10pt Ariel', 100, 10, '10pt Ariel', function (c, w, i) { var p = getDoughnutChartProps(c, w); alert(&quot;You clicked on slice for &quot; + p.Data[i][0]); });
</pre>The basic function call for creating a doughnut chart is:&nbsp;&nbsp;<pre lang="jscript">createDoughnutChart(canvasid, controlNameId, x, y, width, height, depth, data, title, titlecolor, titletextheight, titlefontstring, innerradius, marginsides, labelcolor, labelheight, labelfontstring, legendwidth, legendheight, legendfontstring, sliceClickFunction, tag) </pre>
<p>The data parameter is the same format as it was for pie charts so please reference that. &nbsp;The innerradius parameter defines the inside radius of the hole in the middle. &nbsp;As doughnut chart is essentially a pie chart with a hole in the middle of it. &nbsp;Marginsides is how much space to leave to the right and left of the doughtnut drawing. &nbsp;The legendwidth parameter is how much space on the right side to use for the legend. &nbsp;The sliceClickFunction is raised when the user clicks a slice and the parameters are the same as pie chart.</p>
<p>A screenshot of the example with no slice clicked is shown below:</p><p><img align="bottom" style="font-size: 13.33px;" src="http://www.codeproject.com/KB/HTML/410856/Screenshot17.png" border="0" vspace="0" hspace="0" /></p>
<p>A screenshot of the example with the Chrysler slice clicked is shown below:</p>
<p><img align="bottom" style="font-size: 13.33px;" src="http://www.codeproject.com/KB/HTML/410856/Screenshot16.png" border="0" vspace="0" hspace="0" />&nbsp;</p><p><strong><a name="StackedBarChartControl">Stacked Bar Chart Control :</a>&nbsp;</strong>&nbsp;</p>
<p>To add a stacked bar chart control to your canvas you would make the following JavaScript call from your web page after the canvas element on which you mean to draw the stacked bar chart as follows:&nbsp;&nbsp;&nbsp;&nbsp;</p><pre lang="jscript" style="font-size: 13.33px;">createStackedBarGraph(elemId, 'sbg1', 1450, 800, 400, 400, highestDepth, [['GM', [10, '#FF0000'], [20, '#0000FF'], [10, '#00FF00']], ['Ford', [20, '#FF0000'], [10, '#0000FF'], [30, '#00FF00']], ['Chrysler', [32, '#FF0000'], [25, '#0000FF'], [35, '#00FF00']]], 100, 5, 'Stacked Bar Graph', '#000000', 16, '16pt Ariel', 100, 40, '#000000', 10, '10pt Ariel', function (c, w, i) { var p = getstackedBarGraphProps(c, w); alert(&quot;You clicked on the &quot; + p.Data[i][0] + &quot; stacked bar!&quot;); }, 50);
</pre>The basic function call for creating a stacked bar chart is:&nbsp;&nbsp;&nbsp;<pre lang="jscript">createStackedBarGraph(canvasid, controlNameId, x, y, width, height, depth, data, maxvalue, nummarksy, title, titlecolor, titleheight, titlefontstring, barwidth, gapbetweenbarssets, axislabelscolor, axislabelsheight, axislabelsfontstring, barClickFunction, marginleft, tag)  </pre>
<p>The data parameter is an array of arrays one per stacked bar starting with the label for that bar and then an array of values which determined the length of the bar versus the maximum value supplied by maxvalue parameter and the color of that bar segment. &nbsp;It is a bit tricky to adjust the width of the bars so what you want to do is if you want a wider bar increase both barwidth and gapbetweenbars parameters whoever always gapbetweenbars should be less than barwidth. &nbsp;In this example the barClickFunction supplied simply gives a message displaying the bar label for the bar that was clicked.</p>
<p>A screenshot of the example follows below:</p><p><img align="bottom" src="http://www.codeproject.com/KB/HTML/410856/Screenshot19.png" border="0" vspace="0" hspace="0" />&nbsp;</p><p style="font-size: 13.33px;"><strong><a name="BarsMixedWithLabeledLine">Bars mixed with Labeled Line Chart Control :</a>&nbsp;</strong>&nbsp;</p><p style="font-size: 13.33px;">To add a bars mixed with labeled line chart control to your canvas you would make the following JavaScript call from your web page after the canvas element on which you mean to draw the&nbsp;bars mixed with labeled line&nbsp;chart as follows: &nbsp; &nbsp;&nbsp;</p><pre lang="jscript" style="font-size: 13.33px;">createBarsMixedWithLabledLineGraph(elemId, 'mbwllg1', 1450, 450, 400, 300, highestDepth, [['GM', 50, '#FF0000'], ['Ford', 30, '#00FF00'], ['Chrysler', 20, '#0000FF']], 100, 5, &quot;Auto Industry %'s&quot;, '#000000', 12, '12pt Ariel', 50, '#000000', 10, '10pt Ariel', 50, 20, function (canvasid, windowid, i) { var barGraphProps = getBarGraphProps(canvasid, windowid); alert('You clicked on the bar labeled:: ' + barGraphProps.Data[i][0]); }, 1, 100, [[[['GM', 80], ['Ford', 50], ['Chrysler', 75]], '#00FF00'], [[['GM', 45], ['Ford', 70], ['Chrysler', 35]], '#FF0000']], function (c, w, i) { alert(&quot;You clicked on the line &quot; + i); });
</pre>The basic function call for creating a stacked bar chart is:&nbsp;&nbsp;&nbsp;<pre lang="jscript">createBarsMixedWithLabledLineGraph(canvasid, controlNameId, x, y, width, height, depth, data, maxvalue, nummarksy, title, titletextcolor, titletextheigth, titletextfontstring, barwidth, axisLabelsTextColor, axisLabelsTextHeight, axisLabelsTextFontString, marginleft, gapbetweenbars, barClickFunction, haslegend, marginright, linesData, lineClickFunction, tag)  </pre><p>The data parameter is the bar values and the linesData parameters holds the points from which the lines are drawn.&nbsp;</p><p>A screenshot of the example follows:</p><p><img src="http://www.codeproject.com/KB/HTML/410856/Screenshot36.png" /></p><p><strong><a name="TabControl">Tab Control :</a></strong>&nbsp;</p><p>To add a tab control to your canvas you would make the following JavaScript call from your web page after the canvas element on which you mean to draw the tab control as follows:&nbsp;&nbsp;&nbsp;&nbsp;</p><pre lang="jscript">var tabwindowid = createTabControl(elemId, 'tab1', 200, 60, 250, 100, highestDepth, ['Tab 1', 'Tab 2', 'Tab 3'], '#000000', 10, '10pt Ariel', '#C0C0C0', '#D0D0D0', 1, '#6c6cde', 1, '#C0C0C0', '#D0D0D0', 0, 3, '#6c6cde', 1);
var tabp = getTabProps(elemId, tabwindowid);
registerChildWindow(elemId, createImage(elemId, 'i1', 250, 90, 50, 50, highestDepth, 'Madras.png', function () { alert('You clicked Madras.png'); }), tabp.PanelWindowIDs[0]);
registerChildWindow(elemId, createImage(elemId, 'i2', 250, 90, 50, 50, highestDepth, 'Bombay.png', function () { alert('You clicked Bombay.png'); }), tabp.PanelWindowIDs[1]);
registerChildWindow(elemId, createImage(elemId, 'i3', 250, 90, 50, 50, highestDepth, 'Pune.png', function () { alert('You clicked Pune.png'); }), tabp.PanelWindowIDs[2]);
</pre><div>The basic function call for creating a tab control is: &nbsp;&nbsp;</div><pre lang="jscript" style="font-size: 13.33px;">createTabControl(canvasid, controlNameId, x, y, width, height, depth, tablabels, tablabelcolor, tablabelheight, tablabelfontstring, tablabelgradientstartcolor, tablabelgradientendcolor, panelHasBorder, panelBorderColor, panelHasBackgroundGradient, panelBackgroundStartColor, panelBackgroundEndColor, selectedTabID, gapbetweentabs, selectedtabbordercolor, selectedtabborderlinewidth, tag) </pre>
<p>The tablabels is an array of strings as each tab must have a name. &nbsp;The number of tabs is the length of the tablabels array in the order specified in the string list. &nbsp;The selectedTabID is the index into the tablabels array for the starting tab.</p>
<p>In the example the first thing you do is save the Window ID of the tab control in the example in a variable called tabwindowid. &nbsp;You then get all the properties of the tab by using getTabProps. &nbsp;Then for each control you want to add to a particular tab you call registerChildWindow. &nbsp;This function takes the canvas id name as first parameter, the second parameter is the Window ID of the child controls window which in the case of the example is a direct call to create an image control and the last parameter is the tablabels array tab index into the PanelWindowIDs property of the tab properties you received. &nbsp;Because each tabs control area is a panel which the tab maintains by changing its hidden status on clicking the tab label header. &nbsp;In the case of the example you can check that only the image for that particular tab is shown plus when clicked it gives the correct alert for the image clicked on the tab control.</p>
<p>A screenshot of the example follows below:</p><p><img align="bottom" src="http://www.codeproject.com/KB/HTML/410856/Screenshot20.png" border="0" vspace="0" hspace="0" />&nbsp;</p>
<p><strong><a name="ImageMapControl">Image Map Control :</a></strong>&nbsp;</p>
<p>To add a image map control to your canvas you would make the following JavaScript call from your web page after the canvas element on which you mean to draw the image map control as follows:&nbsp;</p><pre lang="jscript">createImageMapControl(elemId, 'im1', 250, 200, 200, 150, highestDepth, 'indiamap.gif', [[134, 261, 10, '#00FF00'], [219, 291, 7, '#FF0000'], [248, 361, 10, '#0000FF']], function (c, w, i) { alert(&quot;You clicked on &quot; + (i == 0 ? &quot;Mumbai&quot; : (i == 1 ? &quot;Hyderabad&quot; : &quot;Chennai&quot;))); }, 1, 90, 240, 1, 0.1); </pre>
<p>

The basic function call for creating a image map control is:&nbsp;&nbsp;&nbsp;</p><pre lang="jscript" style="font-size: 13.33px;">createImageMapControl(canvasid, controlNameId, x, y, width, height, depth, imgurl, pinxys, pinClickFunction, hasZoom, imagetopleftxoffset, imagetopleftyoffset, scale, scaleincrementfactor, tag) </pre>
<p>The first thing of course is to supply a url to load the image from. &nbsp;In this case I use an India map since I am from that country however you can use any image does not have to be a map that you need to put pins or pan and zoom. &nbsp;The pinxys is an array in which each element of the array is [x, y, radius, color]. &nbsp;The x and y is relative to the top left corner of the image being 0, 0. You can use Gimp or any image manipulation software to find the x, y pixel co-ordinates within the image to supply for each point you want a pin. &nbsp;The radius is of course the radius of the pin to be drawn at that x, y co-ordinate on the image. &nbsp;The pinClickFunction is invoked when the user clicks a pin and you are supplied with the standard canvas id and window id and an index i into the pinxys array. &nbsp;In the case of the example I make it simple by just saying the name of the city whose pin you clicked on. &nbsp;If hasZoom is 1 then you will be able to zoom in and out with the mouse wheel. &nbsp;This will work with any browser such as google chrome which supports onmousewheel event which is what I use. &nbsp;The imagetopleftxoffset and imagetopleftyoffset is the point on the image to start showing the portion of the image in the window at startup. &nbsp;Again it follows the rules of pinxys co-ordinates. &nbsp;Scale is whatever scale you want to startup with if the scale is too small or your starting window into the image is off image you will not see an image at all so be careful and pick meaningful values i.e. ones which will crop a portion on the image without going off it. &nbsp;The scaleincrementfactor is by how much per mouse wheel move do you want to zoom in and out so in the example I choose 0.1 so it scales slowly on mousewheel as my image for the example is not very large.</p>
<p>A screenshot of the example follows below:</p>
<p><img style="font-size: 13.33px;" src="http://www.codeproject.com/KB/HTML/410856/Screenshot21.png" />&nbsp;</p>
<p><strong><a name="MenuBarControl">Menu Bar Control :</a></strong>&nbsp;</p><p>To add a menu bar control to your canvas you would make the following JavaScript call from your web page after the canvas element on which you mean to draw the menu bar control as follows:&nbsp;</p><pre lang="jscript">createMenuBarControl(elemId, 'mb1', 0, 0, 800, 20, highestDepth, [['File', '#000000', 10, '10pt Ariel', 0, null, [['Save', '#000000', 10, '10pt Ariel', 0, function () { alert('You choose Save from the menu.'); }, null], ['Save As', '#000000', 10, '10pt Ariel', 0, function () { alert('You choose Sava As from the menu'); }, null], ['Options', '#000000', 10, '10pt Ariel', 0, null, [['Advanced', '#000000', 10, '10pt Ariel', 0, function () { alert('You choose Advanced from the menu'); }, null], ['Configuration', '#000000', 10, '10pt Ariel', 0, function () { alert('You choose Configuration from the menu'); }, null]]]]], ['Help', '#000000', 10, '10pt Ariel', 0, function () { alert('You choose Help from the menu'); }, null]], '#bec7ff', '#848ec9', '#515eac', '#e3e7ff', '#c5cdff', 0); </pre>
<p>

The basic function call for creating a menu bar control is:&nbsp;&nbsp;&nbsp;</p><pre lang="jscript" style="font-size: 13.33px;">createMenuBarControl(canvasid, controlNameId, x, y, width, height, depth, data, barcolorstart, barcolormiddle, barcolorend, dropdowncolorstart, dropdowncolorend, orientation, tag) </pre>
<p>The data format is complex because each item in the menu's text can be configured to any font and size specification. &nbsp;Basically each menu item is defined as an array whose first element is the text label to display in the menu. &nbsp;The second element is the color of the text. &nbsp;The third element is the height of the text. &nbsp;The fourth element is the font specification. &nbsp;The fifth element always set it to 0 as it is used internally by the code to determine if the menu items sub menu if any is to be displayed. The fifth element is the function to invoke when the user clicks the menu item. &nbsp;The sixth and final element is an array of the same menu item element arrays as defined here. &nbsp;If the item has no sub menu with child menu items then set this sixth parameter to null. &nbsp;The orientation parameter is not implemented as yet but that allows for menu bars on the bottom and sides when implemented.</p>
<p>A screenshot of the example menu bar with a sub menu item clicked on is shown below:</p>
<p><img align="bottom" src="http://www.codeproject.com/KB/HTML/410856/Screenshot22.png" border="0" vspace="0" hspace="0" />&nbsp;</p>
<p><strong><a name="TextBoxControl">TextBox Control :</a></strong>&nbsp;</p>
<p>To add a textbox control to your canvas you would make the following JavaScript call from your web page after the canvas element on which you mean to draw the textbox control as follows:&nbsp;</p><pre lang="jscript">createTextBox(elemId, 'textbox1', 400, 10, 300, 60, highestDepth, 'Type your name here', '#F0F0F0', 18, '18pt Ariel', '#051329', 18, '18pt Ariel', 50, '[a-Z]+', 0, null, 1, '#2e3642', 1, 0, '#000000', 3, 3, 20, 1, 10, 1, '#9bacc6', '#d6e4f9', 0, null, 0, null, 0, 0, 0, null, '', '#0d2952', '#0000F0', 1);  </pre>
<p>

The basic function call for creating a&nbsp;
textbox&nbsp;&nbsp;control is:&nbsp;&nbsp;&nbsp;</p><pre lang="jscript" style="font-size: 13.33px;">createTextBox(canvasid, controlNameId, x, y, width, height, depth, waterMarkText, waterMarkTextColor, waterMarkTextHeight, waterMarkTextFontString, textColor, textHeight, textFontString, maxChars, allowedCharsRegEx, isPassword, passwordChar, hasBorder, borderColor, borderLineWidth, hasShadow, shadowColor, shadowOffsetX, shadowOffsetY, shadowBlurValue, hasRoundedEdges, edgeRadius, hasBgGradient, bgGradientStartColor, bgGradientEndColor, hasBgImage, bgImageUrl, hasAutoComplete, listPossibles, dropDownPossiblesListIfThereIsInputText, limitToListPossibles, listPossiblesTextHeight, listPossiblesTextFontString, initialText, caretColor, textSelectionBgColor, hasFocusInitially)  </pre>
<p>The Watermark properties define what the textbox will look like when it is empty which will display the watermark message. &nbsp;The Text properties are information on how to draw the text the user types into the textbox. &nbsp;The maxChars limits how many chars you can type in. &nbsp;The allowedCharsRegEx is a regular expression against which whatever the user types will be checked character by character. &nbsp;If its an invalid character it wont effect the value of the text. &nbsp;The Password properties are if the text should be hidden and what letter to use. &nbsp;The border properties are used to draw a border around the textbox. &nbsp;The Shadow doesnt work right now but is meant to put a dropdown shadow for the control. The Edge properties define if the textbox will have rounded corners. &nbsp;The gradient properties define if you want a gradient for the background of the textbox. &nbsp;You can use the image properties to insert an image into the background of the textbox. &nbsp;The auto completion parameters limit the user optionally to only type values of text from the given array of strings. &nbsp;&nbsp;The initialText can be supplied with some text to initially display as though the user typed it. &nbsp;The caretColor is the color used to paint the caret. &nbsp;The selectionColor is used to paint the background of the selection. &nbsp;If you want this text box to have focus on the form initially set the hasFocusInitially to 1.</p>
<p>Screen shot of the example text with no user input:</p><p><img align="bottom" style="font-size: 13.33px;" src="http://www.codeproject.com/KB/HTML/410856/Screenshot24.png" border="0" vspace="0" hspace="0" />&nbsp;</p>
<p>Screen shot of the example with my name typed into the textbox:</p><p><img align="bottom" style="font-size: 13.33px;" src="http://www.codeproject.com/KB/HTML/410856/Screenshot25.png" border="0" vspace="0" hspace="0" />&nbsp;</p>
<p><strong><a name="ImageFaderControl">Image Fader Control :</a></strong>&nbsp;</p>
<p>To add a image fader control to your canvas you would make the following JavaScript call from your web page after the canvas element on which you mean to draw the image fader control as follows:&nbsp;</p><pre lang="jscript">createImageFader(elemId, 'MoviePosters', 500, 200, 135, 200, highestDepth, ['fantastic_four.jpg', 'IncredibleHulk.jpg', 'Thor.jpg', 'xmen_first_class.jpg'], 0, 1, 0.01, 100, function (canvasid, windowid, e, i) { var imageFaderProps = getImageFaderProps(canvasid, windowid); alert(imageFaderProps.ImageURLs[i]); }, 1); </pre>
<p>

The basic function call for creating a &nbsp;image fader &nbsp;control is:&nbsp;&nbsp;&nbsp;&nbsp;</p><pre lang="jscript" style="font-size: 13.33px;">createImageFader(canvasid, controlNameId, x, y, width, height, depth, imageURLs, fadeStartValue, fadeEndValue, fadeStepValue, holdForTicks, clickFunction, overlayimages) </pre>
<p>The imageURLs is an array of URL's to the images to display. &nbsp;The fadeStart value is an alpha number which is between 0 and 1 and determines the extent to which the image is faded out before the next image is displayed. &nbsp;The fadeEndValue is again between 0 and 1 and this is the maximum or final alpha value the image will be displayed at. &nbsp;The fadeStepValue is how to increment which basically determines the fade rate of the image i.e. how fast or slow it will fade. The holdForTicks is the number of ticks draw calls the picture will display at maximum alpha which in my example is completely opaque 1. &nbsp;The clickFunction is your custom code to do when the current image is clicked in the example I alert the URL of the image that was clicked on basically given access to the properties and the index of the image which is current which was clicked you can do anything including a server side postback. &nbsp;The overlayimages is 1 if you want the previous image to fade smoothly out into the current or next image.&nbsp;</p>
<p><strong><a name="ImageSliderControl">Image Slider Control :</a></strong>&nbsp;</p>
<p>To add a image slider control to your canvas you would make the following JavaScript call from your web page after the canvas element on which you mean to draw the image slider control as follows:&nbsp;&nbsp;</p><pre lang="jscript">createImageSlider(elemId, 'MoviePosters2', 500, 500, 135, 200, highestDepth, ['fantastic_four.jpg', 'IncredibleHulk.jpg', 'Thor.jpg', 'xmen_first_class.jpg'], 1, -1, 100, function (canvasid, windowid, e, idx) { alert(idx.toString()); }); </pre>
<p>

The basic function call for creating a &nbsp;image fader &nbsp;control is:&nbsp;&nbsp;&nbsp;&nbsp;</p><pre lang="jscript" style="font-size: 13.33px;">createImageSlider(canvasid, controlNameId, x, y, width, height, depth, imageURLs, direction, stepIncrement, holdForTicks, clickFunction) </pre>
<p>The imageURLs is an array of URL's to the images to display. &nbsp;The direction is either 1 or 0. &nbsp;If it is 1 then it will slide the images sideways if it is 0 it will slide the images vertically. If stepIncrement is positive and direction is 1 then it will slide rightways if it is negative then will slide leftways. &nbsp;If stepIncrement is positive and direction is 0 then it will slide it bottom to top and if negative top to bottom. &nbsp;The holdForTicks is the number of ticks to hold the image before it begins to slide again. &nbsp;In the example clickFunction an alert message is displayed with the index of the image which is index into imageURLs array.</p>
<p><strong><a name="BoundaryFillableMapControl">Boundary Fillable Map Control :</a></strong>&nbsp;</p><p>To add a boundary fillable map control to your canvas you would make the following JavaScript call from your web page after the canvas element on which you mean to draw the boundary fillable map control as follows:&nbsp;&nbsp;</p><pre lang="jscript">createBoundaryFillableMap(elemId, 'bfm1', 10, 420, 500, 389, highestDepth, [[95, 155, 40, 130, 160, 185, 255, 255, 255, 255, 0, 0, 255, 255], [338, 180, 320, 160, 360, 205, 255, 255, 255, 255, 0, 255, 0, 255]], 'WorldMap.png', 500, 389);  </pre><p>The basic function call for creating a &nbsp;image fader &nbsp;control is:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</p><pre lang="jscript" style="font-size: 13.33px;">createBoundaryFillableMap(canvasid, controlNameId, x, y, width, height, depth, fillpoints, imgurl, imgwidth, imgheight) </pre><p>The fillpoints is an array of arrays. &nbsp;Each array has the format of the first 2 elements being the x, y co-ordinates on the map to start filling at. &nbsp;The next 2 elements are the x, y co-ordinates top left corner of the bounding box within which to do the filling and of course the next 2 elements are the x, y co-ordinates of the bottom right hand corner of the bounding box. The next 4 elements is the RGBA in 0 to 255 values of the original color and of course the next 4 elements are the RGBA color to replace it with. &nbsp;The image WorldMap.png is an outline drawing with countries borders lined out and my image was otherwise white background. &nbsp;Of course the filling algorithm is available in a seperate function should you want to combine this with any control if you so choose to. &nbsp;Since there is already a map control which is scalable, zoomable and with pins and labels I did not make this map control do all that as it can be easily combined if you read the code.&nbsp;</p><p><img align="baseline" src="http://www.codeproject.com/KB/HTML/410856/BoundaryFillableMapControl.png" border="0" vspace="0" hspace="0" />&nbsp;</p><p><strong><a name="MultiLineLabelControl">Multi Line Label Control :</a></strong>&nbsp;</p>
<p>To add a multi line label control to your canvas you would make the following JavaScript call from your web page after the canvas element on which you mean to draw the multi line label control as follows:&nbsp;&nbsp;&nbsp;</p><pre lang="jscript">createMultiLineLabel(elemId, 'mll1', 250, 400, 200, highestDepth, 0, 'This is a very long sentance to test word wrap.  My name is \nAkshay Srinivasan\n and this is a multi line label control demo.  It is a control that is one of the many controls in Canvas Control Library which is a system of building web pages that has been made possible by the new HTML5 element called canvas.', '#000000', 12, '12pt Ariel', 5, 1);
</pre><pre lang="jscript">createMultiLineLabel(elemId, 'mll1', 250, 800, 200, highestDepth, 1, '&lt;NT&gt;This is a &lt;/NT&gt;&lt;N&gt;&lt;C&gt;#FF0000&lt;/C&gt;&lt;F&gt;16pt Ariel&lt;/F&gt;&lt;T&gt;very long&lt;/T&gt;&lt;/N&gt;&lt;NT&gt; sentance to test word wrap.  My name is &lt;/NT&gt;&lt;N&gt;&lt;C&gt;#00FF00&lt;/C&gt;&lt;F&gt;bold italic 14pt Tahoma&lt;/F&gt;&lt;T&gt;\nAkshay Srinivasan\n&lt;/T&gt;&lt;/N&gt;&lt;NT&gt; and this is a multi line label control demo.  It is a control that is one of the many controls in Canvas Control Library which is a system of building web pages that has been made possible by the new &lt;/NT&gt;&lt;N&gt;&lt;C&gt;#0000FF&lt;/C&gt;&lt;F&gt;10pt Ariel&lt;/F&gt;&lt;T&gt;HTML5&lt;/T&gt;&lt;/N&gt;&lt;NT&gt; element called canvas.&lt;/NT&gt;', '#000000', 16, '12pt Ariel', 5, 1);  </pre>
<p>

The basic function call for creating a multi line label control is:&nbsp;&nbsp;&nbsp;&nbsp;</p><pre lang="jscript" style="font-size: 13.33px;">createMultiLineLabel(canvasid, controlNameId, x, y, width, depth, hasMarkup, text, textColor, textHeight, textFontString, lineSpacingInPixels, wordSensitive) </pre>
<p>This control auto determines the height so this is one of the few controls where you don't specify the height. &nbsp;The hasMarkup if set to 0 will then render the text parameter as is. &nbsp;If it is set to 1 then it will assume you have markup in the text parameter which is a bunch of tags which you can see in the second example:</p>
<ul><li>&lt;NT&gt; - This is normal text which means it will use the text color, height and font from the parameters supplied to the function call.</li><li>&lt;N&gt; This means this is specially formatted text which has a bunch of tags with which to specify the text formatting:</li><ul><li>&lt;C&gt; - This is the color of the text</li><li>&lt;F&gt; - This is the font string</li><li>&lt;T&gt; - This is the actual text string</li></ul><li>Also to specify a line break you can use \n in the text string.&nbsp;&nbsp;</li></ul>The lineSpacingInPixels is the gap between the lines to add. &nbsp;The wordSensitive parameter if set to 1 will take a word which is too long to fit at the end of the line and look for the space before it and break it at that point onto a new line. &nbsp;If this is set to 0 then words will break in the middle on a new line with no dash.<p>This control allows you to now be able to make regular paragraph like text without resorting to regular HTML5 text so that you can stay within the system.</p><p>Screenshot of simplex text (not marked up) follows:</p><p><img align="bottom" src="http://www.codeproject.com/KB/HTML/410856/Screenshot30.png" border="0" vspace="0" hspace="0" />&nbsp;</p><p>Screenshot of marked up text that is text with different font metrics and colors:</p><p><img align="bottom" src="http://www.codeproject.com/KB/HTML/410856/Screenshot31.png" border="0" vspace="0" hspace="0" />&nbsp;</p><p style="font-size: 13.33px;"><strong><a name="WordProcessor">Word Processor Control :</a>&nbsp;</strong>&nbsp;</p><p style="font-size: 13.33px;">To add a word processor control to your canvas you would make the following JavaScript call from your web page after the canvas element on which you mean to draw the word processor control as follows:&nbsp;&nbsp;&nbsp;</p><pre lang="jscript">createWordProcessor(elemId, 'Wp1', 800, 400, 400, 224, highestDepth, 0, '', '#051329', 12, '12pt Ariel', 5, 1, 'Type a paragraph here.', '#F0F0F0', 14, '14pt Ariel', 2000, 0, '#000000', 1, 1, 1, 10, 1, '#9bacc6', '#d6e4f9', 0, null, 10, 1, '#2e3642', 1, '.+', '#0d2952'); </pre><p style="font-size: 13.33px;">The basic function call for creating a word processor control is:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</p><pre lang="jscript" style="font-size: 13.33px;">createWordProcessor(canvasid, controlNameId, x, y, width, height, depth, hasMarkup, text, textColor, textHeight, textFontString, lineSpacingInPixels, wordSensitive, waterMarkText, waterMarkTextColor, waterMarkTextHeight, waterMarkTextFontString, maxChars, hasShadow, shadowColor, shadowOffsetX, shadowOffsetY, hasRoundedEdges, edgeRadius, hasBgGradient, bgGradientStartColor, bgGradientEndColor, hasBgImage, bgImageUrl, margin, hasBorder, borderColor, borderLineWidth, allowedCharsRegEx, caretColor) </pre><p>The word processor control is essentially a multi line text box. &nbsp;As of now marked up text is not available so hasMarkup has to be 0 until the markup code is functioning. &nbsp;So it is plain text as defined by the textColor, textFontString metrics supplied. &nbsp;Works much like textbox control but is multi line instead of just single line.&nbsp; In the example I allow any characters by setting allowedCharsRegEx to .+. &nbsp;One of the limitations is that the height of the word processor/multi line textbox has to be for optimal presentation results a multiple of double the margin plus number of lines multipled by the sum of text height plus the line spacing in pixels.</p><p>Screenshot of the word processor control blank (no user input) with watermark text displayed:</p><p><img src="http://www.codeproject.com/KB/HTML/410856/Screenshot28.png" /></p><p>Screenshot of the word processor with a paragraph of user inputted text:&nbsp;</p><p><img align="bottom" src="http://www.codeproject.com/KB/HTML/410856/Screenshot29.png" border="0" vspace="0" hspace="0" />&nbsp;</p><p>
</p><p style="font-size: 13.33px;"><strong><a name="VirtualKeyboard">Virtual Keyboard Control :</a>&nbsp;</strong>&nbsp;</p><p style="font-size: 13.33px;">To add a virtual keyboard control to your canvas you would make the following JavaScript call from your web page after the canvas element on which you mean to draw the virtual keyboard control as follows:&nbsp;&nbsp;&nbsp;&nbsp;</p><pre lang="jscript">createVirtualKeyboard(elemId, 'vkb1', 500, 600, 360, 180, highestDepth, null, function (c, w, l) { alert(l); }, 5, 5, 1, 12, '12pt Ariel'); </pre><p style="font-size: 13.33px;">The basic function call for creating a virtual keyboard control is:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</p><pre lang="jscript" style="font-size: 13.33px;">createVirtualKeyboard(canvasid, controlNameId, x, y, width, height, depth, keys, keypressFunc, gapbetweenbuttons, gapbetweenrows, hasgloss, textheight, textfontstring, customDrawLetterFunc) </pre><p style="font-size: 13.33px;">The virtual keyboard control has an array keys which defines the keys the keyboard will layout for you. &nbsp;A key is defined as an array in which the letter is first element, then width of the key, height of the key and optionally an index to another keyboard. &nbsp;A keyboard array is an array of rows which holds arrays of keys as defined previously. &nbsp;The keys array is finally an array of keyboard arrays. &nbsp;So this way you can index into your keyboard array to have special keys that switch keyboards. &nbsp;I recommend as in the example you pass in null for keys which will get you the default keyboard. &nbsp;The example defines a simple keypress function which alerts the letter of the key pressed on the virtual keyboard.</p><p style="font-size: 13.33px;">A screenshot of the virtual keyboard is shown below:</p><p style="font-size: 13.33px;"><img align="bottom" src="http://www.codeproject.com/KB/HTML/410856/Screenshot34.png" border="0" vspace="0" hspace="0" /></p><p style="font-size: 13.33px;">Screenshot of virtual keyboard after '12#' button is pressed which indexes off to another layout for the virtual keyboard is shown below:</p><p style="font-size: 13.33px;"><img align="bottom" src="http://www.codeproject.com/KB/HTML/410856/Screenshot35.png" border="0" vspace="0" hspace="0" />&nbsp;</p><p style="font-size: 13.33px;">Additionally checking goes on for textbox and word processor control if the browser is on a Android or iPhone/iPad/iPod and will display accordingly. &nbsp;However caution is to be taken when using this as response on old devices such as iPad2 and even an HTC Sensation XL Android phone is bad. &nbsp;Maybe on more powerful devices such as Samsung Galaxy S3 and iPhone 5 it might be usable. &nbsp;But I do not have access or the means to purchase these platforms so some feedback from the lucky ones to own the more powerful smartphones and tablets would be nice. The problem I think is that the Javascript engine in these mobile devices browsers is not fast enough or just that processor cannot handle crunching another layer of abstraction Javascript in the mobile browser.&nbsp;</p><p style="font-size: 13.33px;">The new window drawing system has much improved response on my iPad2 and HTC Sensation XL Android phone is now acceptable usability wise though it is not as fast and responsive as the native browser HTML5 elements or the native keyboard.&nbsp;</p><p><strong><a name="SplitterControl">Splitter Control</a> :</strong>&nbsp;</p><p><span style="font-size: 13px;">To add a splitter control to your canvas you would make the following JavaScript call from your web page after the canvas element on which you mean to draw the splitter control as follows</span>:&nbsp;</p><pre lang="jscript">var panelwindowid = createPanel(elemId, 'p1', 0, 0, 200, 200, highestDepth, 1, '#c8c8c8', 1, '#d1ddff', '#a7afc6');
registerChildWindow(elemId, createProgressBar(elemId, 'pg1', 10, 100, 200, 20, highestDepth, '#33ec25', 100, 0, 60), panelwindowid);
registerChildWindow(elemId, createSlider(elemId, 's1', 10, 150, 200, 20, highestDepth, 10, 100, 0, 50), panelwindowid);
var panelwindowid2 = createPanel(elemId, 'p2', 204, 0, 200, 200, highestDepth, 1, '#c8c8c8', 1, '#d1ddff', '#a7afc6',
    1, 150, 0, 'Test Panel', '#000000', 12, '12pt Ariel', '#cfcfcf', '#ababab', 20, '#495be5', 1, 7);
registerChildWindow(elemId, createProgressBar(elemId, 'pg2', 210, 10, 200, 20, highestDepth, '#33ec25', 100, 0, 60), panelwindowid2);
registerChildWindow(elemId, createSlider(elemId, 's2', 210, 100, 200, 20, highestDepth, 10, 100, 0, 50), panelwindowid2);
createSplitter(elemId, 'spl1', 201, 0, 3, 200, highestDepth, '#D0D0D0');
</pre><div>The basic function call for&nbsp; creating a splitter is:&nbsp;</div><pre lang="jscript">function createSplitter(canvasid, controlNameId, x, y, width, height, depth, linecolor) </pre><p>The splitter is a line that sits between some windows horizontally or vertically. &nbsp;If width is greater than height it means its a horizontally aligned splitter. &nbsp;What the splitter will do is it will figure out what windows are within 2 pixels of its line and adjust their width or origin as the splitter is dragged.&nbsp;</p><p style="font-size: 13.33px;"><strong style="font-size: 14px;"><a name="WindowDrawSystem">Window Draw system changed for performance on mobile devices :</a>&nbsp;</strong><span style="font-size: 14px;">&nbsp;</span></p><p style="font-size: 13.33px;">
</p><p style="font-size: 13.33px;">The new system of drawing out the windows is not to draw all the windows on the canvas over but to use the function invalidateRect to invalidate an area. &nbsp;All windows then falling in that area are the only ones redrawn. &nbsp;This change is reflected in the new animation system as well as only the animated window will be redrawn to this effect you have to supply a windowid now to the registerAnimatedWindow function call. &nbsp;This makes though your code more complex as can be seen in the FormsBases.aspx example which is now has more complex code logic to redraw effected windows which the system would not know got changed.&nbsp;</p><p>
</p><p>
</p><p><strong><a name="CustomComboBoxEx"></a></strong></p><p><strong><a name="CustomComboBoxEx">Example of a customized ComboBox Control with Pictures in the dropdown :</a></strong>&nbsp;</p><p>The following HTML creates an example of a ComboBox control with pictures in the 
dropdown area:&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</p>
<pre lang="jscript">&lt;canvas id=&quot;canvas1&quot; width=&quot;500&quot; height=&quot;500&quot; tabindex=&quot;0&quot;&gt;&lt;/canvas&gt;
&lt;script type=&quot;text/javascript&quot;&gt;
registerCanvasElementId('canvas1');
createComboBox('canvas1', 'cb1', 10, 10, 150, 20, highestDepth, ['Bombay', 'Pune', 'Madras', 'Delhi'], null, null, drawListAreaCustom, null,
    listAreaCustomClickFunction, '#364635', 10, '10pt Ariel', '#1b213b', 10, '10pt Ariel');
invalidateRect(elemId, null, 0, 0, 500, 500);
function drawListAreaCustom(canvasid, windowid) {
    var comboboxProps = getComboboxPropsByListAreaWindowId(canvasid, windowid);
    var vscrollBarProps = getScrollBarProps(canvasid, comboboxProps.VScrollBarWindowID);
    var ctx = getCtx(canvasid);
    ctx.fillStyle = '#FFFFFF';
    ctx.beginPath();
    ctx.rect(comboboxProps.X, comboboxProps.Y + comboboxProps.Height, comboboxProps.Width - 15, 100);
    ctx.fill();
    ctx.fillStyle = comboboxProps.ListAreaTextColor;
    ctx.font = comboboxProps.ListAreaFontString;
    for (var i = vscrollBarProps.SelectedID; i &lt; comboboxProps.Data.length &amp;&amp; ((comboboxProps.ListAreaTextHeight + 10) *
        (i - vscrollBarProps.SelectedID + 1)) + 4 &lt; 100; i++) {
        switch (comboboxProps.Data[i]) {
            case 'Bombay':
                drawCustomImage(ctx, comboboxProps.X, comboboxProps.Y + 4 +
                    ((comboboxProps.ListAreaTextHeight + 10) * (i - vscrollBarProps.SelectedID + 1)), 16, 16, 'Bombay.png');
                break;
            case 'Pune':
                drawCustomImage(ctx, comboboxProps.X, comboboxProps.Y + 4 +
                    ((comboboxProps.ListAreaTextHeight + 10) * (i - vscrollBarProps.SelectedID + 1)), 16, 16, 'Pune.png');
                break;
            case 'Madras':
                drawCustomImage(ctx, comboboxProps.X, comboboxProps.Y + 4 +
                    ((comboboxProps.ListAreaTextHeight + 10) * (i - vscrollBarProps.SelectedID + 1)), 16, 16, 'Madras.png');
                break;
            case 'Delhi':
                drawCustomImage(ctx, comboboxProps.X, comboboxProps.Y + 4 +
                    ((comboboxProps.ListAreaTextHeight + 10) * (i - vscrollBarProps.SelectedID + 1)), 16, 16, 'Delhi.png');
                break;
        }
        ctx.fillText(comboboxProps.Data[i], comboboxProps.X + 20, comboboxProps.Y + 17 +
                    ((comboboxProps.ListAreaTextHeight + 10) * (i - vscrollBarProps.SelectedID + 1)));
    }
    ctx.strokeStyle = '#b7bfc8';
    ctx.beginPath();
    ctx.rect(comboboxProps.X, comboboxProps.Y + comboboxProps.Height, comboboxProps.Width - 15, 100);
    ctx.stroke();
}
var preloadedImages = new Array();
function drawCustomImage(ctx, x, y, width, height, src) {
    for (var i = 0; i &lt; preloadedImages.length; i++) {
        if (preloadedImages[i].Src == src) {
            ctx.drawImage(preloadedImages[i].Image, x, y);
            return;
        }
    }
    var image = new Image(width, height);
    image.src = src;
    image.onload = function () {
        preloadedImages.push({ Src: src, Image: image });
        ctx.drawImage(image, x, y);
    };
}
function listAreaCustomClickFunction(canvasid, windowid, e) {
    var comboboxProps = getComboboxPropsByListAreaWindowId(canvasid, windowid);
    var vscrollBarProps = getScrollBarProps(canvasid, comboboxProps.VScrollBarWindowID);
    var canvas = getCanvas(canvasid);
    var x = e.calcX;
    var y = e.calcY;
    for (var i = vscrollBarProps.SelectedID; i &lt; comboboxProps.Data.length &amp;&amp; ((comboboxProps.ListAreaTextHeight + 10) * (i - vscrollBarProps.SelectedID + 1)) &lt; 100; i++) {
        if (x &gt; comboboxProps.X &amp;&amp; y &gt; comboboxProps.Y + 4 + comboboxProps.Height + ((comboboxProps.ListAreaTextHeight + 10) * (i - vscrollBarProps.SelectedID)) &amp;&amp;
            x &lt; comboboxProps.X + comboboxProps.Width - 15 &amp;&amp; y &lt; comboboxProps.Y + comboboxProps.Height + 4 + ((comboboxProps.ListAreaTextHeight + 10) *
            (i - vscrollBarProps.SelectedID + 1))) {
            comboboxProps.SelectedID = i;
            setHiddenWindowStatus(canvasid, comboboxProps.VScrollBarWindowID, 1);
            setHiddenWindowStatus(canvasid, comboboxProps.ListAreaWindowID, 1);
            draw(canvasid);
            return;
        }
    }
}
&lt;/script&gt;
</pre><div></div>
<p>The above JavaScript uses 4 images by the name of <em>Bombay.png</em>, <em>Pune.png</em>, 
<em>Madras.png</em>, <em>Delhi.png</em>. You can use any images with different file names 
long as you change the image URLs in the <code>switch case</code> statement in function
<code>drawListAreaCustom</code>.</p>
<p>A screenshot of the above example follows:</p>
<p><img src="http://www.codeproject.com/KB/HTML/410856/Screenshot2.png" /></p><p><strong><a name="HowToForms">How to use the new Forms Based System :</a></strong>&nbsp;</p>
<p>The current concept on how forms work with web pages is that when you click for example a button that requires a post back to do something on the server side what will happen with regular web page technology is that all the controls values will be sent to the server plus in the case of ASP.NET viewstate the state of the controls as well. &nbsp;The control values will be unwrapped by the PHP or ASP.NET module and a php or aspx server side page and function will be invoked in which your code will make some changes. &nbsp;Then a whole new web page is sent back to the client web browser.</p>
<p>In this new system I have invented what happens is that when you do something with a control for example a button that requires some code to be executed on the server side all the controls state and values are wrapped up and sent across to the server side in an AJAX call which goes to an ASP.NET web page which has included the CanvasControlLibrary.cs file that has all the support. &nbsp;Your C# function whose name you provide is invoked you make all the changes to the control values and states in the example change the text of a label. &nbsp;Then all the controls state and values are wrapped up in XML and sent back to the same page the client browser is on since its an AJAX call and then unwrapped replacing all the old values of the control states and values with the new ones you changed server side. &nbsp;The UI is redrawn and the changes you made to the controls reflected on the same web page. &nbsp;The client never leaves the web page on a post back to the server side to go to another web page which is the normal practice.</p>
<p>So here is the client side code which is a button that invokes a server side C# function on an aspx page:&nbsp;&nbsp;</p><pre lang="jscript">createLabel(elemId, 'l1', 150, 10, 100, 20, 'Label 1', '#000000', 12, '12pt Ariel', null, highestDepth);  </pre><pre lang="jscript">createButton(elemId, 'b3', 30, 74, 250, 40, 'Custom Click Function', '#0000FF', 12, '12pt Ariel', 2, highestDepth + 1, function (canvasid, windowid) { invokeServerSideFunction('AjaxEx1.aspx', 'ClickMe', elemId, windowid, function () { alert('Did Postback'); }); }, null, '#bee6fd', '#a7d9f5', '#eaf6fd', '#d9f0fc', '#3c7fb1');
</pre>The code on the server side is pretty simple and follows below:&nbsp;<pre lang="jscript">public partial class Default2 : System.Web.UI.Page
{
    CanvasControlLibrary ccl;

    protected void Page_Load(object sender, EventArgs e)
    {
        ccl = new CanvasControlLibrary(Request.InputStream);
        ccl.InvokeServerSideFunction(this.Page);
        ccl.SendVars(Response.OutputStream);
    }

    protected override void Render(HtmlTextWriter writer)
    {
    }

    public void ClickMe(string canvasid, int windowid)
    {
        CanvasControlLibrary.CCLLabelProps lp = ccl.getControlPropsByControlNameID(&quot;l1&quot;) as CanvasControlLibrary.CCLLabelProps;
        lp.Text = &quot;Did Postback&quot;;
    }
}  </pre><p><strong></strong></p><p><strong></strong></p><p><strong></strong></p><p><strong></strong></p><p><strong></strong></p><p><strong></strong></p><p><strong></strong></p><p><strong></strong></p><p><strong></strong></p><p><strong></strong></p><p><strong></strong></p><p><strong></strong></p><p><strong></strong></p>
<p>The label declaration in javascript function call is normal. &nbsp;The button on the other hand when it is clicked calls a javascript function called invokeServerSideFunction in which all the magic of a post back happens. &nbsp;The function first parameter is the name of web page on which your server side code is at. &nbsp;The next is the name of the function on the aspx page to invoke server side.&nbsp; The third and fourth parameters are just the canvas id and the window id to identify on the server side which control raised the event on the client side. &nbsp;The fifth is a javascript function which you code that will be invoked after the post back is completed so you can make further changes on the client side if you wish.</p>
<p>On the server side aspx page in your page load event you have call the server side class and then after it is instantiated invoke the server side function which is the ClickMe C# function on the page. &nbsp;In this example a simple call to get the label control and change its text value to Did Postback. &nbsp;Then you invoke the canvas control library server side class to send all your changes back to the client.</p>
<p>When you download and run the example on clicking the button the label is changed server side from showing text Label 1 to Did Postback. &nbsp;I have kept the example very simple but with this system you can create fully functional pages. &nbsp;In the case of wanting forms all you do is have a startup panel with your controls on it. &nbsp;When you click the button and submit all the information gathered you keep a second panel with all the controls on it which is the form you show and hide the first form. &nbsp;With this ability you can build fully functional web pages with server side post back custom code and build any current form based web pages in the new Canvas Control Library.</p>
<p>A diagram of the basic concept of the system follows below:&nbsp;</p><p><img src="http://www.codeproject.com/KB/HTML/410856/Screenshot23a.png" /></p>
<p><strong><a name="PHPExample">PHP Example:</a></strong>&nbsp;</p><p>This example has been tested on Apache and IIS. &nbsp;This is the same as the simple ClickMe example but in PHP instead of C# ASPX page handling the server side postback:&nbsp;</p><pre lang="jscript">&lt;?php
include 'CanvasControlLibrary.class.php';

$parameters = array();
$ccl = new CanvasControlLibrary();
$ccl-&gt;InvokeServerSideFunction();
$ccl-&gt;SendVars($parameters);

function ClickMe($obj, $canvasid, $windowid)
{
    $lp = $obj-&gt;getControlPropsByControlNameID(&quot;l1&quot;);
    $lp-&gt;Text = &quot;Did Postback&quot;;
}

?&gt;  </pre>
<p>It uses pretty much the same page <em>Default.php</em> as <em>Default.aspx</em> as there is no PHP or C# code in either. &nbsp;When you click the button the postback happens to code listed above. &nbsp;Here all the stuff is done in PHP class file so you have to include it. You instantiate the library as a class object and do pretty much the same as in the server side ASPX page. Again only a label is changed for the demo. &nbsp; &nbsp;</p>
<p><strong><a name="WorkingForm">An example of a working form with postback:</a></strong>&nbsp;</p>
<p>This example is a web page which uses the Canvas Control Library and its forms based system to create a simple web page for a fictional Cinemas called Fake Cinemas. &nbsp;There is a title image logo of the cinema theater company on the top of the page. &nbsp;There is a menu bar which has links to various other pages which at this point is not implemented to do anything. &nbsp;It has movie theaters in&nbsp;four cities in India which are Mumbai, Delhi, Bangalore, and Chennai. The purpose of the starting page is for the customer to select the city which then populates the names of the theaters in that city in then the customer selects the theaters. &nbsp;When the customer selects the multiplex images showing the posters of all the movies playing at the theater and show times is displayed. &nbsp;If you click on a show time label it gets highlighted and a textbox control and button for payment is added. &nbsp;The textbox control is for the number of tickets and only accepts numbers to be typed in it. &nbsp;When you fill it out and click the payment button it does a server side postback and a message is displayed telling you which theater, how many tickets, what movie name and showtime you have booked tickets for. &nbsp;Without further ado here is the client side code:&nbsp;&nbsp;</p><pre lang="jscript">&lt;script type=&quot;text/javascript&quot;&gt;
var elemId = 'canvas';
var selecteCinemaWindowID;
registerCanvasElementId(elemId);
function cityChanged(canvasid, windowid, index) {
    invokeServerSideFunction('AjaxEx1.aspx', 'onSelectCityChanged', canvasid, windowid, function () { 
        var wprops = getWindowProps(elemId, selecteCinemaWindowID);
        invalidateRect(elemId, null, wprops.X, wprops.Y, wprops.Width, wprops.Height);
    });
}
function onSelectCinema(canvasid, windowid, index) {
    invokeServerSideFunction('AjaxEx1.aspx', 'onSelectCinemaChanged', canvasid, windowid, showMoviesForCinema);
}
function selectMovieTime(canvasid, windowid) {
    var labelProps = getLabelProps(canvasid, windowid);
    var labelWindowProps = getWindowProps(canvasid, windowid);
    labelProps.BackGroundColor = '#899b0d';
    var labelWindowIDS = new Array();
    labelWindowIDS.push(createLabel(elemId, 'numTicketsLabel', 630, 220, 160, 30, 'Number of Tickets:', '#131aa3', 16, '16pt Ariel', null, highestDepth));
    labelWindowIDS.push(createTextBox(elemId, 'numTicketsTextBox', 800, 220, 50, 30, highestDepth, 'No.', '#F0F0F0', 12, '12pt Ariel', '#051329', 12, '12pt Ariel', 2, '[0-9]', 0, null, 1, '#2e3642',
        1, 0, '#000000', 3, 3, 20, 1, 10, 1, '#9bacc6', '#d6e4f9', 0, null, 0, null, 0, 0, '#D0D000', 12, '12pt Ariel', '', '#0d2952', 'rgba(0, 0, 240, 0.2)', 1));
    labelWindowIDS.push(createButton(elemId, 'PaymentButton', 875, 220, 100, 30, 'Book Tickets', '#0000FF', 12, '12pt Ariel', 2, highestDepth + 1, 1, 1,
        function (canvasid, windowid) {
            invokeServerSideFunction('AjaxEx1.aspx', 'DoPaymentForTickets', elemId, windowid, afterPayment);
        }, null, '#bee6fd', '#a7d9f5', '#eaf6fd', '#d9f0fc', '#3c7fb1', labelWindowProps.ControlNameID));
    for (var i = 0; i &lt; controlNameIDs.length; i++) {
        var window = getWindowByControlNameID(controlNameIDs[i]);
        if (window.ControlType == 'Label' &amp;&amp; window.WindowCount != windowid) {
            var labelProps2 = getLabelProps(canvasid, window.WindowCount);
            labelProps2.BackGroundColor = null;
            labelWindowIDS.push(window.WindowCount);
        }
    }
    for (var i = 0; i &lt; labelWindowIDS.length; i++) {
        var wprops = getWindowProps(elemId, labelWindowIDS[i]);
        invalidateRect(elemId, null, wprops.X, wprops.Y, wprops.Width, wprops.Height);
    }
}
function afterPayment(params) {
    suspendDraw = 1;
    for (var i = 0; i &lt; controlNameIDs.length; i++) {
        destroyControlByNameID(controlNameIDs[i]);
    }
    controlNameIDs = new Array();
    destroyControlByNameID('numTicketsLabel');
    destroyControlByNameID('numTicketsTextBox');
    destroyControlByNameID('PaymentButton');
    destroyControlByNameID('label1');
    destroyControlByNameID('label2');
    destroyControlByNameID('selectCityComboBoxComboBoxTextArea');
    destroyControlByNameID('selectCinemaComboBoxComboBoxTextArea');
    suspendDraw = 0;
    createLabel(elemId, 'PaymentMessageLabel', 10, 220, 1024, 30, params[0], '#131aa3', 16, '16pt Ariel', null, highestDepth);
    invalidateRect(elemId, null, 0, 0, 1024, 768);
}
var controlNameIDs = new Array();
function showMoviesForCinema(params) {
    suspendDraw = 1;
    for (var i = 0; i &lt; controlNameIDs.length; i++) {
        destroyControlByNameID(controlNameIDs[i]);
    }
    controlNameIDs = new Array();
    suspendDraw = 0;
    var xoffset = 0;
    var labelWindowIDS = new Array();
    for (var i = 0; i &lt; params.length; i++) {
        var windowid = createImage(elemId, 'Poster' + i.toString(), 10 + xoffset, 300, 266, 200, highestDepth, params[i][0]);
        controlNameIDs.push('Poster' + i.toString());
        var timesoffset = 0;
        for (var j = 1; j &lt; params[i].length; j++) {
            labelWindowIDS.push(createLabel(elemId, 'MovieTimeLabel' + j.toString() + 'Poster' + i.toString(), 10 + xoffset + timesoffset, 510, 50, 20, params[i][j], '#cdc833', 
                12, '12pt Ariel', null, highestDepth, null, selectMovieTime, null, 1));
            controlNameIDs.push('MovieTimeLabel' + j.toString() + 'Poster' + i.toString());
            timesoffset += 70;
        }
        xoffset += 296;
    }
    for (var i = 0; i &lt; labelWindowIDS.length; i++) {
        var wprops = getWindowProps(elemId, labelWindowIDS[i]);
        invalidateRect(elemId, null, wprops.X, wprops.Y, wprops.Width, wprops.Height);
    }
}
function form1() {
    createImage(elemId, 'imgTitle', 312, 10, 400, 100, highestDepth + 1, 'Title.png');
    createMenuBarControl(elemId, 'menuBar1', 0, 120, 1024, 60, highestDepth, [['HOME', '#000000', 20, '20pt Ariel', 0, null, null], ['TICKETS', '#000000', 20, '20pt Ariel', 0, null, null],
        ['MOVIES', '#000000', 20, '20pt Ariel', 0, null, null], ['CINEMAS', '#000000', 20, '20pt Ariel', 0, null, null], ['TRAILERS', '#000000', 20, '20pt Ariel', 0, null, null],
        ['CONTACT US', '#000000', 20, '20pt Ariel', 0, null, null]], '#fdf2c0', '#f0cc75', '#d99839', '#e3e7ff', '#c5cdff', 0);
    createLabel(elemId, 'label1', 10, 220, 50, 30, 'City', '#131aa3', 16, '16pt Ariel', null, highestDepth);
    createComboBox(elemId, 'selectCityComboBox', 75, 220, 200, 30, highestDepth, ['Cities'], null, null, null, null, null, '#131aa3', 16, '16pt Ariel', '#131aa3', 16, '16pt Ariel', cityChanged);
    createLabel(elemId, 'label2', 300, 220, 120, 30, 'Multiplex', '#131aa3', 16, '16pt Ariel', null, highestDepth);
    selecteCinemaWindowID = createComboBox(elemId, 'selectCinemaComboBox', 400, 220, 200, 30, highestDepth, ['Select a city first'], null, null, null, null, null, '#131aa3', 16, '16pt Ariel', '#131aa3', 16, '16pt Ariel', onSelectCinema);
    return selecteCinemaWindowID;
}
var windowid = form1();
invokeServerSideFunction('AjaxEx1.aspx', 'InitializeForm1', elemId, windowid, null);
invalidateRect(elemId, null, 0, 0, 1024, 768);
&lt;/script&gt;
</pre><div>What is going on in here is the first thing the canvas element is declared. &nbsp;Then the registerCanvasElementId function call javascript is invoked client side to initialize the Canvas Control Library system. &nbsp;The next thing a handy form creation function form1 is declared which creates an Image, MenuBar and 2 ComboBox controls one for the city and one for the theaters in the selected city. &nbsp;The function returns any valid windowid of one of the controls on it. &nbsp;The form1 is invoked and all the controls are instantiated. &nbsp;Then invokeServerSideFunction javascript function is called which called the server side AjaxEx1.aspx page via of course AJAX call and invokes on the ASP.NET page the C# function InitializeForm1. &nbsp;The next thing a javascript function cityChanged is declared which invokes another server side function on page AjaxEx1.aspx called onSelectCityChanged. &nbsp;When the user selects the multiplex then a server side call is made to&nbsp;onSelectCinemaChanged this sends back information in an array of the image urls of the posters along with show time information. &nbsp;This array is then passed to client side javascript function&nbsp;showMoviesForCinema. &nbsp;In here the first thing is we destroy any old controls displaying movie posters and show times for the last selection if any. &nbsp;We then proceed to create image control to display the first movie poster and then labels for each show time and iterate through the params array. &nbsp;We finally make a call to draw to show the new controls.</div><p>Now follows the code on the server side page AjaxEx1.aspx:&nbsp;&nbsp;</p><pre lang="jscript">/*
    Canvas Control Library Copyright 2012
    Created by Akshay Srinivasan [akshay.srin@gmail.com]
    This javascript code is provided as is with no warranty implied.
    Akshay Srinivasan are not liable or responsible for any consequence of 
    using this code in your applications.
    You are free to use it and/or change it for both commercial and non-commercial
    applications as long as you give credit to Akshay Srinivasan the creator 
    of this code.
*/

using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;
using System.Text;
using System.IO.Compression;
using System.IO;
using System.Text.RegularExpressions;
using System.Xml;
using System.Reflection;
using System.Collections;

public partial class Default2 : System.Web.UI.Page
{
    CanvasControlLibrary ccl;
    ArrayList parameters = new ArrayList();
    ArrayList movieIndexes = new ArrayList();

    protected void Page_Load(object sender, EventArgs e)
    {
        movieIndexes = new ArrayList { new ArrayList { &quot;Phoenix Mills&quot;, new ArrayList { &quot;Fantastic Four&quot;, &quot;Ferris Bueller's Day Off&quot;, &quot;Incredible Hulk&quot; } }, new ArrayList { &quot;Juhu&quot;, new ArrayList { &quot;Iron Man&quot;, &quot;Point Break&quot;, &quot;Spider Man 2&quot; } }, new ArrayList {&quot;Nariman Point&quot;, new ArrayList{&quot;Spider Man 4&quot;, &quot;Spider Man 3&quot;, &quot;The Avengers&quot;}}, new ArrayList{&quot;Chitrapur&quot;, new  ArrayList{&quot;Thor&quot;, &quot;Wolverine&quot;, &quot;X-Men First Class&quot;}}, new ArrayList{&quot;Khari Baoli&quot;, new ArrayList{&quot;GI Joe Rise of Cobra&quot;, &quot;The Avengers&quot;, &quot;Wolverine&quot;}}, new ArrayList{&quot;Lakshmi Garden&quot;, new ArrayList{&quot;Thor&quot;, &quot;Point Break&quot;, &quot;Iron Man&quot;}}, new ArrayList{&quot;Gandhi Nagar&quot;, new ArrayList{&quot;Spider Man 2&quot;, &quot;Incredible Hulk&quot;, &quot;GI Joe Rise of Cobra&quot;}}, new ArrayList{&quot;Lake City&quot;, new ArrayList{&quot;The Avengers&quot;, &quot;X-Men First Class&quot;, &quot;Iron Man&quot;}}, new ArrayList{&quot;Rajaji Nagar&quot;, new ArrayList{&quot;Fantastic Four&quot;, &quot;Wolverine&quot;, &quot;Thor&quot;}}, new ArrayList{&quot;Harrington Road&quot;, new ArrayList{&quot;The Avengers&quot;, &quot;X-Men First Class&quot;, &quot;Iron Man&quot;}}, new ArrayList{&quot;Boat Club&quot;, new ArrayList{&quot;GI Joe Rise of Cobra&quot;, &quot;Spider Man 3&quot;, &quot;Incredible Hulk&quot;}}, new ArrayList{&quot;Chetpet&quot;, new ArrayList{&quot;Thor&quot;, &quot;Fantastic Four&quot;, &quot;The Avengers&quot;}}};
        ccl = new CanvasControlLibrary(Request.InputStream);
        ccl.InvokeServerSideFunction(this.Page);
        ccl.SendVars(Response.OutputStream, parameters);
    }

    protected override void Render(HtmlTextWriter writer)
    {
    }

    public void ClickMe(string canvasid, int windowid)
    {
        CanvasControlLibrary.CCLLabelProps lp = ccl.getControlPropsByControlNameID(&quot;l1&quot;) as CanvasControlLibrary.CCLLabelProps;
        lp.Text = &quot;Did Postback&quot;;
    }

    public void InitializeForm1(string canvasid, int windowid)
    {
        CanvasControlLibrary.CCLComboBoxProps selectCityComboBox = ccl.getControlPropsByControlNameID(&quot;selectCityComboBoxComboBoxTextArea&quot;) as CanvasControlLibrary.CCLComboBoxProps;
        selectCityComboBox.Data = new System.Collections.ArrayList();
        selectCityComboBox.Data.Add(&quot;Select a city&quot;);
        selectCityComboBox.Data.Add(&quot;Mumbai&quot;);
        selectCityComboBox.Data.Add(&quot;Delhi&quot;);
        selectCityComboBox.Data.Add(&quot;Bangalore&quot;);
        selectCityComboBox.Data.Add(&quot;Chennai&quot;);
        ((CanvasControlLibrary.CCLScrollBarProps)ccl.getControlPropsByWindowID(canvasid, selectCityComboBox.VScrollBarWindowID)).MaxItems = selectCityComboBox.Data.Count.ToString();
    }

    public void onSelectCityChanged(string canvasid, int windowid)
    {
        CanvasControlLibrary.CCLComboBoxProps selectCityComboBox = ccl.getControlPropsByControlNameID(&quot;selectCityComboBoxComboBoxTextArea&quot;) as CanvasControlLibrary.CCLComboBoxProps;
        CanvasControlLibrary.CCLComboBoxProps selectCinemaComboBox = ccl.getControlPropsByControlNameID(&quot;selectCinemaComboBoxComboBoxTextArea&quot;) as CanvasControlLibrary.CCLComboBoxProps;
        selectCinemaComboBox.Data = new System.Collections.ArrayList();
        switch (selectCityComboBox.Data[Convert.ToInt32(selectCityComboBox.SelectedID)].ToString())
        {
            case &quot;Mumbai&quot;:
                selectCinemaComboBox.Data.Add(&quot;Select a Theater&quot;);
                selectCinemaComboBox.Data.Add(&quot;Juhu&quot;);
                selectCinemaComboBox.Data.Add(&quot;Phoenix Mills&quot;);
                selectCinemaComboBox.Data.Add(&quot;Nariman Point&quot;);
                break;
            case &quot;Delhi&quot;:
                selectCinemaComboBox.Data.Add(&quot;Select a Theater&quot;);
                selectCinemaComboBox.Data.Add(&quot;Chitrapur&quot;);
                selectCinemaComboBox.Data.Add(&quot;Khari Baoli&quot;);
                selectCinemaComboBox.Data.Add(&quot;Lakshmi Garden&quot;);
                break;
            case &quot;Bangalore&quot;:
                selectCinemaComboBox.Data.Add(&quot;Select a Theater&quot;);
                selectCinemaComboBox.Data.Add(&quot;Gandhi Nagar&quot;);
                selectCinemaComboBox.Data.Add(&quot;Lake City&quot;);
                selectCinemaComboBox.Data.Add(&quot;Rajaji Nagar&quot;);
                break;
            case &quot;Chennai&quot;:
                selectCinemaComboBox.Data.Add(&quot;Select a Theater&quot;);
                selectCinemaComboBox.Data.Add(&quot;Harrington Road&quot;);
                selectCinemaComboBox.Data.Add(&quot;Boat Club&quot;);
                selectCinemaComboBox.Data.Add(&quot;Chetpet&quot;);
                break;
            default:
                selectCinemaComboBox.Data.Add(&quot;Select a city&quot;);
                break;
        }
        ((CanvasControlLibrary.CCLScrollBarProps)ccl.getControlPropsByWindowID(canvasid, selectCinemaComboBox.VScrollBarWindowID)).MaxItems = selectCinemaComboBox.Data.Count.ToString();
    }

    public void DoPaymentForTickets(string canvasid, int windowid)
    {
        CanvasControlLibrary.CCLButtonProps buttonProps = ccl.getControlPropsByWindowID(canvasid, windowid.ToString()) as CanvasControlLibrary.CCLButtonProps;
        CanvasControlLibrary.CCLLabelProps lp = ccl.getControlPropsByControlNameID((string)buttonProps.Tag) as CanvasControlLibrary.CCLLabelProps;
        CanvasControlLibrary.CCLTextBoxProps textbox = ccl.getControlPropsByControlNameID(&quot;numTicketsTextBox&quot;) as CanvasControlLibrary.CCLTextBoxProps;
        CanvasControlLibrary.CCLComboBoxProps selectCinemaComboBox = ccl.getControlPropsByControlNameID(&quot;selectCinemaComboBoxComboBoxTextArea&quot;) as CanvasControlLibrary.CCLComboBoxProps;
        Regex regex = new System.Text.RegularExpressions.Regex(&quot;MovieTimeLabel[0-9]+Poster(?&lt;PosterIndex&gt;[0-9]+)&quot;);
        Match m = regex.Match((string)buttonProps.Tag);
        int movieIndex = Convert.ToInt32(m.Groups[&quot;PosterIndex&quot;].Value);
        string movieName = &quot;&quot;;
        for (int i = 0; i &lt; movieIndexes.Count; i++)
        {
            if (((ArrayList)movieIndexes[i])[0].ToString() == selectCinemaComboBox.Data[Convert.ToInt32(selectCinemaComboBox.SelectedID)].ToString())
            {
                movieName = ((ArrayList)((ArrayList)movieIndexes[i])[1])[movieIndex].ToString();
            }
        }
        parameters.Add(&quot;The payment was successful.  You have &quot; + textbox.UserInputText + &quot; tickets to see &quot; + movieName + &quot; at &quot; + selectCinemaComboBox.Data[Convert.ToInt32(selectCinemaComboBox.SelectedID)].ToString() +
            &quot; showing at time &quot; + lp.Text + &quot;.&quot;);
    }

    public void onSelectCinemaChanged(string canvasid, int windowid)
    {
        CanvasControlLibrary.CCLComboBoxProps selectCinemaComboBox = ccl.getControlPropsByControlNameID(&quot;selectCinemaComboBoxComboBoxTextArea&quot;) as CanvasControlLibrary.CCLComboBoxProps;
        switch (selectCinemaComboBox.Data[Convert.ToInt32(selectCinemaComboBox.SelectedID)].ToString())
        {
            case &quot;Phoenix Mills&quot;:
                parameters = new ArrayList{new ArrayList { &quot;fantastic_four.jpg&quot;, &quot;1:30 pm&quot;, &quot;5:45 pm&quot; }, new ArrayList { &quot;ferrisbuellersdayoff.jpg&quot;, &quot;9:00 pm&quot;, &quot;11:30 pm&quot; }, new ArrayList { &quot;IncredibleHulk.jpg&quot;, &quot;6:00 pm&quot;, &quot;8:30 pm&quot; }};
                break;
            case &quot;Juhu&quot;:
                parameters = new ArrayList { new ArrayList { &quot;ironman.jpg&quot;, &quot;4:30 pm&quot;, &quot;9:45 pm&quot; }, new ArrayList { &quot;pointbreak.jpg&quot;, &quot;6:00 pm&quot;, &quot;7:30 pm&quot; }, new ArrayList { &quot;Spider-Man-2.jpg&quot;, &quot;5:00 pm&quot;, &quot;10:30 pm&quot; } };
                break;
            case &quot;Nariman Point&quot;:
                parameters = new ArrayList { new ArrayList { &quot;spider-man4.jpg&quot;, &quot;7:30 pm&quot;, &quot;8:45 pm&quot; }, new ArrayList { &quot;spider_man3.jpg&quot;, &quot;2:00 pm&quot;, &quot;5:30 pm&quot; }, new ArrayList { &quot;The-Avengers.jpg&quot;, &quot;9:00 pm&quot;, &quot;9:30 pm&quot;, &quot;10:30 pm&quot;, &quot;11:30 pm&quot; } };
                break;
            case &quot;Chitrapur&quot;:
                parameters = new ArrayList { new ArrayList { &quot;thor.jpg&quot;, &quot;8:30 pm&quot;, &quot;10:45 pm&quot; }, new ArrayList { &quot;wolverine.jpg&quot;, &quot;2:00 pm&quot;, &quot;5:30 pm&quot; }, new ArrayList { &quot;xmen_first_class.jpg&quot;, &quot;9:00 pm&quot;, &quot;11:30 pm&quot; } };
                break;
            case &quot;Khari Baoli&quot;:
                parameters = new ArrayList { new ArrayList { &quot;gijoeriseofcobra.jpg&quot;, &quot;2:30 pm&quot;, &quot;5:45 pm&quot; }, new ArrayList { &quot;The-Avengers.jpg&quot;, &quot;8:00 pm&quot;, &quot;9:15 pm&quot; }, new ArrayList { &quot;wolverine.jpg&quot;, &quot;7:30 pm&quot;, &quot;10:15 pm&quot; } };
                break;
            case &quot;Lakshmi Garden&quot;:
                parameters = new ArrayList { new ArrayList { &quot;Thor.jpg&quot;, &quot;8:30 pm&quot;, &quot;10:45 pm&quot; }, new ArrayList { &quot;pointbreak.jpg&quot;, &quot;3:00 pm&quot;, &quot;4:15 pm&quot; }, new ArrayList { &quot;ironman.jpg&quot;, &quot;8:45 pm&quot;, &quot;9:15 pm&quot; } };
                break;
            case &quot;Gandhi Nagar&quot;:
                parameters = new ArrayList { new ArrayList { &quot;Spider-Man-2.jpg&quot;, &quot;4:30 pm&quot;, &quot;6:45 pm&quot; }, new ArrayList { &quot;IncredibleHulk.jpg&quot;, &quot;7:00 pm&quot;, &quot;9:15 pm&quot; }, new ArrayList { &quot;gijoeriseofcobra.jpg&quot;, &quot;3:45 pm&quot;, &quot;4:15 pm&quot; } };
                break;
            case &quot;Lake City&quot;:
                parameters = new ArrayList { new ArrayList { &quot;The-Avengers.jpg&quot;, &quot;9:30 pm&quot;, &quot;9:45 pm&quot; }, new ArrayList { &quot;xmen_first_class.jpg&quot;, &quot;6:00 pm&quot;, &quot;8:15 pm&quot; }, new ArrayList { &quot;ironman.jpg&quot;, &quot;8:45 pm&quot;, &quot;10:15 pm&quot; } };
                break;
            case &quot;Rajaji Nagar&quot;:
                parameters = new ArrayList { new ArrayList { &quot;fantastic_four.jpg&quot;, &quot;9:30 pm&quot;, &quot;11:45 pm&quot; }, new ArrayList { &quot;wolverine.jpg&quot;, &quot;8:00 pm&quot;, &quot;9:15 pm&quot; }, new ArrayList { &quot;Thor.jpg&quot;, &quot;6:45 pm&quot;, &quot;10:15 pm&quot; } };
                break;
            case &quot;Harrington Road&quot;:
                parameters = new ArrayList { new ArrayList { &quot;The-Avengers.jpg&quot;, &quot;10:30 pm&quot;, &quot;10:45 pm&quot; }, new ArrayList { &quot;xmen_first_class.jpg&quot;, &quot;9:00 pm&quot;, &quot;10:15 pm&quot; }, new ArrayList { &quot;ironman.jpg&quot;, &quot;8:45 pm&quot;, &quot;11:15 pm&quot; } };
                break;
            case &quot;Boat Club&quot;:
                parameters = new ArrayList { new ArrayList { &quot;gijoeriseofcobra.jpg&quot;, &quot;8:30 pm&quot;, &quot;8:45 pm&quot; }, new ArrayList { &quot;spider_man3.jpg&quot;, &quot;10:00 pm&quot;, &quot;11:15 pm&quot; }, new ArrayList { &quot;IncredibleHulk.jpg&quot;, &quot;8:45 pm&quot;, &quot;9:15 pm&quot; } };
                break;
            case &quot;Chetpet&quot;:
                parameters = new ArrayList { new ArrayList { &quot;Thor.jpg&quot;, &quot;7:30 pm&quot;, &quot;8:45 pm&quot; }, new ArrayList { &quot;fantastic_four.jpg&quot;, &quot;5:00 pm&quot;, &quot;6:15 pm&quot; }, new ArrayList { &quot;The-Avengers.jpg&quot;, &quot;10:45 pm&quot;, &quot;11:15 pm&quot; } };
                break;
        }
        ((CanvasControlLibrary.CCLScrollBarProps)ccl.getControlPropsByWindowID(canvasid, selectCinemaComboBox.VScrollBarWindowID)).MaxItems = selectCinemaComboBox.Data.Count.ToString();
    }
}
</pre><p>In page load the server side class as defined by CanvasControlLibrary.cs is instantiated. &nbsp;The C# function InitializeForm1 all it does is fill the Select City combo box with the name of the cities. &nbsp;The onSelectCityChanged function gets a reference to the select city combo box to find out which city was selected and a reference to the select cinema combo box which it then fills in depending on which city was selected. &nbsp;Now what will actually happen is instead of hardcoding the names of the cities and cinemas you could do a call to a RDBMS for the values and fill from there or a web service from a remote system like SAP. &nbsp;In&nbsp;onSelectCinemaChanged all we are doing is passing an array back to the client side containing the image URL's of the movie posters to display along with show times. &nbsp;When you click on a time label under the movie it gets highlighted and 2 new controls are added to the page a textbox to hold the number of seats and a button to purchase tickets with by doing a server side postback. &nbsp;The server side code simply gets the information passed from the client browser to it about which city, theater, movie, show time and number of seats builds a simply builds a message string and passes it back to the client browser which displays a success message. &nbsp;In a real world site you would of course go through payment gateway logic etc.&nbsp;</p>
<p>A screenshot of the page follows which will keep changing as I work on the example:</p>
<p><img align="bottom" src="http://www.codeproject.com/KB/HTML/410856/Screenshot26a.png" border="0" vspace="0" hspace="0" />&nbsp;</p>
<p>After you have selected Delhi and Delhi Nagar 1 the movies with their posters and show times are shown. &nbsp;Example screenshot follow below:</p>
<p><img align="bottom" src="http://www.codeproject.com/KB/HTML/410856/Screenshot27.png" border="0" vspace="0" hspace="0" /></p><p><strong><a name="Sessions">How to work with Sessions in the New Forms Based System:</a></strong>&nbsp;</p><p>The following is a guide in how to do it in ASP.NET. &nbsp;Essentially in the web page which has your HTML and Javascript you override the render method and make a call to the static method <code>CanvasControlLibrary.StartSession</code> passing in the&nbsp;<code>HtmlTextWriter</code>. &nbsp;What this will do is hook you up with a session object. &nbsp;Then your ajax callback ASPX page for example I am going to use the simple ClickMe function and change it to simply check if the <code>CurrentSessionObj.Data</code> object has any data if not add a key and a value which is a simple counter. &nbsp;If it exists increment and set the labels value to it. &nbsp;Now as a test you can pull up the page and hit the button and the number in the label will count up by the clicks. &nbsp;Pull up another page or browser and do the same and you will have different number since they are different sessions and the values are different and it will display correctly. &nbsp;So the following is the code for the HTML/JavaScript page in the code-behind file:&nbsp;</p><pre lang="jscript" style="font-size: 13px;">using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;

public partial class _Default : System.Web.UI.Page
{
    protected void Page_Load(object sender, EventArgs e)
    {
    }

    protected override void Render(HtmlTextWriter writer)
    {
        base.Render(writer);
        CanvasControlLibrary.StartSession(writer);
    }
} </pre>
<p>The next code is the AJAX callback <code>ClickMe</code> function in the&nbsp;ASPX file:&nbsp;&nbsp;</p><pre lang="jscript">public void ClickMe(string canvasid, int windowid)
{
    CanvasControlLibrary.CCLLabelProps lp = ccl.getControlPropsByControlNameID(&quot;l1&quot;) as CanvasControlLibrary.CCLLabelProps;
    if (ccl.CurrentSessionObj.Data.Count == 0)
    {
        ccl.CurrentSessionObj.Data.Add(&quot;Counter&quot;, 1);
    }
    else
    {
        ccl.CurrentSessionObj.Data[&quot;Counter&quot;] = (int)ccl.CurrentSessionObj.Data[&quot;Counter&quot;] + 1;
    }
    lp.Text = ccl.CurrentSessionObj.Data[&quot;Counter&quot;].ToString();
} </pre><p>This technique is a substitute if you want to use it for the normal ASP.NET sessions as it is lighter and much faster. &nbsp;For PHP just use regular PHP sessions which supports AJAX calls as PHP does not support global vars which will stick due to the nature of design of PHP which makes a separate process for each request.&nbsp;</p><p><strong><a name="Browsers">Supports the following Browsers:</a></strong>&nbsp;</p>
<p>Latest version as of 12 August 2012 of Google Chrome, Safari, Opera, Firefox, SeaMonkey, Maxthon, and IE9/IE10 are supported which basically means all major browsers are supported now. &nbsp;For a easy visual summary the icons of the supported browsers is shown below:&nbsp;&nbsp;</p>
<p><img src="http://www.codeproject.com/KB/HTML/410856/SupportedBrowserIcons3.png" /></p><p>There is support for iPad, iPhone and iPod now.&nbsp;</p>
<p>For IE9 to work you have to include the following meta tag in your web page HTML:</p><pre lang="jscript">&lt;meta http-equiv=&quot;X-UA-Compatible&quot; content=&quot;chrome=1, IE=edge&quot; /&gt;
</pre><p><strong><a name="Note">Note to Readers:</a></strong>&nbsp;</p><p>I am continuously working on this so please keep checking up on the article or subscribe to it. &nbsp;There is going to be a lot more. &nbsp;Also as it is very hard work I would appreciate positive comments if you like and it and use it as it is free to use without any warranty or liability on my behalf. &nbsp;If you have any questions regarding how to do something custom which is not provided please email me at akshay.srin@gmail.com and I will answer as soon as I read it. &nbsp;Hope you enjoy the work and build better looking and fancier web pages with it and make bring a better web browsing experience to you and me and all the world.</p>
<p><strong><a name="Next">Coming Next:</a></strong>&nbsp;</p><ul><li>Themes there are for 2 for button&nbsp;ATM will expand same theme to other controls.&nbsp;</li></ul>
