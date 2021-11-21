<html>

<head>
<meta http-equiv=Content-Type content="text/html; charset=windows-1252">
<meta name=Generator content="Microsoft Word 15 (filtered)">
<style>
<!--
 /* Font Definitions */
 @font-face
	{font-family:Wingdings;
	panose-1:5 0 0 0 0 0 0 0 0 0;}
@font-face
	{font-family:"Cambria Math";
	panose-1:2 4 5 3 5 4 6 3 2 4;}
@font-face
	{font-family:Calibri;
	panose-1:2 15 5 2 2 2 4 3 2 4;}
@font-face
	{font-family:Consolas;
	panose-1:2 11 6 9 2 2 4 3 2 4;}
 /* Style Definitions */
 p.MsoNormal, li.MsoNormal, div.MsoNormal
	{margin-top:0in;
	margin-right:0in;
	margin-bottom:8.0pt;
	margin-left:0in;
	line-height:107%;
	font-size:11.0pt;
	font-family:"Calibri",sans-serif;}
a:link, span.MsoHyperlink
	{color:#0563C1;
	text-decoration:underline;}
p.MsoListParagraph, li.MsoListParagraph, div.MsoListParagraph
	{margin-top:0in;
	margin-right:0in;
	margin-bottom:8.0pt;
	margin-left:.5in;
	line-height:107%;
	font-size:11.0pt;
	font-family:"Calibri",sans-serif;}
p.MsoListParagraphCxSpFirst, li.MsoListParagraphCxSpFirst, div.MsoListParagraphCxSpFirst
	{margin-top:0in;
	margin-right:0in;
	margin-bottom:0in;
	margin-left:.5in;
	line-height:107%;
	font-size:11.0pt;
	font-family:"Calibri",sans-serif;}
p.MsoListParagraphCxSpMiddle, li.MsoListParagraphCxSpMiddle, div.MsoListParagraphCxSpMiddle
	{margin-top:0in;
	margin-right:0in;
	margin-bottom:0in;
	margin-left:.5in;
	line-height:107%;
	font-size:11.0pt;
	font-family:"Calibri",sans-serif;}
p.MsoListParagraphCxSpLast, li.MsoListParagraphCxSpLast, div.MsoListParagraphCxSpLast
	{margin-top:0in;
	margin-right:0in;
	margin-bottom:8.0pt;
	margin-left:.5in;
	line-height:107%;
	font-size:11.0pt;
	font-family:"Calibri",sans-serif;}
.MsoChpDefault
	{font-family:"Calibri",sans-serif;}
.MsoPapDefault
	{margin-bottom:8.0pt;
	line-height:107%;}
@page WordSection1
	{size:8.5in 11.0in;
	margin:.5in .5in .5in .5in;}
div.WordSection1
	{page:WordSection1;}
 /* List Definitions */
 ol
	{margin-bottom:0in;}
ul
	{margin-bottom:0in;}
-->
</style>

</head>

<body lang=EN-US link="#0563C1" vlink="#954F72" style='word-wrap:break-word'>

<div class=WordSection1>

<p class=MsoNormal style='margin-bottom:0in'><b><span style='font-size:20.0pt;
line-height:107%'>WowTable Users Guide  </span></b><b><span style='font-size:
10.0pt;line-height:107%'>v.1.3  (11/21/2021)</span></b></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>The WowTable is a Vue.js wrapper for Tabulator table that
adds a lot of functionality such as Advanced Search UI, in table single row
editing or multi-row, deleting, xlsx spreadsheet file importing, modal message
dialogs, etc. The WowTable supports several ways to load table data and setup
columns which are all configurable via the table options. The following will
describe how to use the WowTable and what functionality it provides.</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>The WowTable is a Vue.js component and consists of the
following files: </span></p>

<p class=MsoListParagraphCxSpFirst style='margin-bottom:0in;text-indent:-.25in'><span
style='font-size:10.0pt;line-height:107%;font-family:Symbol'>·<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span style='font-size:10.0pt;line-height:107%'>WowTable.vue</span></p>

<p class=MsoListParagraphCxSpMiddle style='margin-bottom:0in;text-indent:-.25in'><span
style='font-size:10.0pt;line-height:107%;font-family:Symbol'>·<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span style='font-size:10.0pt;line-height:107%'>AdvancedFilters.vue</span></p>

<p class=MsoListParagraphCxSpMiddle style='margin-bottom:0in;text-indent:-.25in'><span
style='font-size:10.0pt;line-height:107%;font-family:Symbol'>·<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span style='font-size:10.0pt;line-height:107%'>AdvancedFilterBar.vue
</span></p>

<p class=MsoListParagraphCxSpLast style='margin-bottom:0in;text-indent:-.25in'><span
style='font-size:10.0pt;line-height:107%;font-family:Symbol'>·<span
style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span><span style='font-size:10.0pt;line-height:107%'>ToggleColumns.vue</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>To use the WowTable you just need to reference in the Vue
page by including it at the top of your script section (e.g. </span><span
style='font-size:9.5pt;line-height:107%;font-family:Consolas;color:blue'>import</span><span
style='font-size:9.5pt;line-height:107%;font-family:Consolas;color:black'>
WowTable </span><span style='font-size:9.5pt;line-height:107%;font-family:Consolas;
color:blue'>from</span><span style='font-size:9.5pt;line-height:107%;
font-family:Consolas;color:black'> </span><span style='font-size:9.5pt;
line-height:107%;font-family:Consolas;color:#A31515'>&quot;components/wowtable/WowTable.vue&quot;</span><span
style='font-size:9.5pt;line-height:107%;font-family:Consolas;color:black'>;</span><span
style='font-size:10.0pt;line-height:107%'> ) and then adding it to the
components section. Then you just need to put it into you Vue template and pass
in a table options object (e.g. </span><span style='font-size:9.5pt;line-height:
107%;font-family:Consolas;color:blue'>&lt;</span><span style='font-size:9.5pt;
line-height:107%;font-family:Consolas;color:maroon'>WowTable</span><span
style='font-size:9.5pt;line-height:107%;font-family:Consolas;color:black'> </span><span
style='font-size:9.5pt;line-height:107%;font-family:Consolas;color:red'>:tableOptions</span><span
style='font-size:9.5pt;line-height:107%;font-family:Consolas;color:blue'>=&quot;tableSettings&quot;</span><span
style='font-size:9.5pt;line-height:107%;font-family:Consolas;color:black'> </span><span
style='font-size:9.5pt;line-height:107%;font-family:Consolas;color:red'>ref</span><span
style='font-size:9.5pt;line-height:107%;font-family:Consolas;color:blue'>=&quot;wowTable&quot;/&gt;</span><span
style='font-size:10.0pt;line-height:107%'>  ). You’ll want a reference to the
table if you plan to directly access any of the functions or properties on the
WowTable.</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><b><u><span style='font-size:14.0pt;
line-height:107%'>WowTable Dependencies</span></u></b></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<table class=MsoTableGrid border=1 cellspacing=0 cellpadding=0
 style='border-collapse:collapse;border:none'>
 <tr>
  <td width=132 valign=top style='width:98.75pt;border:solid windowtext 1.0pt;
  background:#D9D9D9;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Name</span></p>
  </td>
  <td width=240 valign=top style='width:2.5in;border:solid windowtext 1.0pt;
  border-left:none;background:#D9D9D9;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt;color:black'>Description</span></p>
  </td>
  <td width=348 valign=top style='width:260.75pt;border:solid windowtext 1.0pt;
  border-left:none;background:#D9D9D9;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt;color:black'>Details</span></p>
  </td>
 </tr>
 <tr>
  <td width=132 valign=top style='width:98.75pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Tabulator</span></p>
  </td>
  <td width=240 valign=top style='width:2.5in;border-top:none;border-left:none;
  border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Tabulator 4.9 is used as the core table for the
  WowTable. Details about it can be found at the following link: </span><a
  href="http://tabulator.info/docs/4.9"><span style='font-size:10.0pt'>http://tabulator.info/docs/4.9</span></a><span
  style='font-size:10.0pt'> </span></p>
  </td>
  <td width=348 valign=top style='width:260.75pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Install using:</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt;background:lightgrey'>npm install tabulator-tables
  –save</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>&nbsp;</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Add the following to the &lt;head&gt; of the html
  document (if you plan to export xlsx spreadsheets):</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt;background:lightgrey'>&lt;script
  type=&quot;text/javascript&quot;
  src=&quot;https://oss.sheetjs.com/sheetjs/xlsx.full.min.js&quot;&gt;&lt;/script&gt;</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>&nbsp;</span></p>
  </td>
 </tr>
 <tr>
  <td width=132 valign=top style='width:98.75pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Axios</span></p>
  </td>
  <td width=240 valign=top style='width:2.5in;border-top:none;border-left:none;
  border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Axios is used for communication with API’s. Details
  about it can be found at the following link: </span><a
  href="https://github.com/axios/axios"><span style='font-size:10.0pt'>https://github.com/axios/axios</span></a><span
  style='font-size:10.0pt'> </span></p>
  </td>
  <td width=348 valign=top style='width:260.75pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Install using:</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>npm install axios</span></p>
  </td>
 </tr>
 <tr>
  <td width=132 valign=top style='width:98.75pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>SheetJS</span></p>
  </td>
  <td width=240 valign=top style='width:2.5in;border-top:none;border-left:none;
  border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>SheetJS is used for the importing and exporting of
  Excel xlsx files. Details about it can be found at the following link: </span><a
  href="https://github.com/sheetjs/sheetjs"><span style='font-size:10.0pt'>https://github.com/sheetjs/sheetjs</span></a><span
  style='font-size:10.0pt'> </span></p>
  </td>
  <td width=348 valign=top style='width:260.75pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Install using (needed if you plan to import xlsx
  spreadsheets):</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt;background:lightgrey'>npm install xlsx</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>&nbsp;</span></p>
  </td>
 </tr>
 <tr>
  <td width=132 valign=top style='width:98.75pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>BootstrapVue</span></p>
  </td>
  <td width=240 valign=top style='width:2.5in;border-top:none;border-left:none;
  border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>BootstrapVue is used for the buttons, dialogs, and
  other UI elements. Details about it can be found at the following link: </span><a
  href="https://bootstrap-vue.org/"><span style='font-size:10.0pt'>https://bootstrap-vue.org/</span></a><span
  style='font-size:10.0pt'> . Note, this may be replaced later in favor of a
  different framework.</span></p>
  </td>
  <td width=348 valign=top style='width:260.75pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Install using:</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt;background:lightgrey'>npm install bootstrap
  bootstrap-vue</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>&nbsp;</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Add the following to the app entry point (app.js or
  main.js):</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt;background:lightgrey'>import { BootstrapVue } from
  'bootstrap-vue';</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt;background:lightgrey'>// Import Bootstrap an
  BootstrapVue CSS files (order is important)</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt;background:lightgrey'>import
  'bootstrap/dist/css/bootstrap.css';</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt;background:lightgrey'>import
  'bootstrap-vue/dist/bootstrap-vue.css';</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt;background:lightgrey'>Vue.use(BootstrapVue);</span></p>
  </td>
 </tr>
 <tr>
  <td width=132 valign=top style='width:98.75pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Font Awesome</span></p>
  </td>
  <td width=240 valign=top style='width:2.5in;border-top:none;border-left:none;
  border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Font Awesome is used for some of the icons shown in
  the WowTable. Details about it can be found at the following link: </span><a
  href="https://fontawesome.com/"><span style='font-size:10.0pt'>https://fontawesome.com/</span></a><span
  style='font-size:10.0pt'> </span></p>
  </td>
  <td width=348 valign=top style='width:260.75pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Install using:</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt;background:lightgrey'>npm install font-awesome</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>&nbsp;</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Add the following to the &lt;head&gt; of the html
  document:</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt;background:lightgrey'>&lt;link
  rel=&quot;stylesheet&quot;
  href=&quot;https://use.fontawesome.com/releases/v5.8.1/css/all.css&quot;
  crossorigin=&quot;anonymous&quot;&gt;</span></p>
  </td>
 </tr>
</table>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><b><u><span style='font-size:14.0pt;
line-height:107%'>WowTable Properties</span></u></b></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>The following is a list of all the properties that can be set
on the WowTable. </span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<table class=MsoTableGrid border=1 cellspacing=0 cellpadding=0
 style='border-collapse:collapse;border:none'>
 <tr>
  <td width=134 valign=top style='width:100.45pt;border:solid windowtext 1.0pt;
  background:#D9D9D9;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Name</span></p>
  </td>
  <td width=418 valign=top style='width:313.7pt;border:solid windowtext 1.0pt;
  border-left:none;background:#D9D9D9;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt;color:black'>Description</span></p>
  </td>
  <td width=167 valign=top style='width:125.35pt;border:solid windowtext 1.0pt;
  border-left:none;background:#D9D9D9;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt;color:black'>Property Type</span></p>
  </td>
 </tr>
 <tr>
  <td width=134 valign=top style='width:100.45pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>tableOptions</span></p>
  </td>
  <td width=418 valign=top style='width:313.7pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>This property is set to a JSON object containing all
  of the setup options for the table (e.g. {option1: “value1”, option2: “value2”,…}).
  For a complete list of options see the <b>WowTable Options</b> section below.</span></p>
  </td>
  <td width=167 valign=top style='width:125.35pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Object</span></p>
  </td>
 </tr>
 <tr>
  <td width=134 valign=top style='width:100.45pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>dataValidation</span></p>
  </td>
  <td width=418 valign=top style='width:313.7pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>This property is set to a function that will be used
  to validate new or updated data. For a complete description on using this
  property see the <b>WowTable Data Validation</b> section below.</span></p>
  </td>
  <td width=167 valign=top style='width:125.35pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Function</span></p>
  </td>
 </tr>
</table>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><b><u><span style='font-size:14.0pt;
line-height:107%'>WowTable Options</span></u></b></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>The following is a list of option parameters that can be
supplied to the WowTable. The options are set by passing an object containing
the options to the <b>tableOptions</b> property of the WowTable
(:tableOptions=”myOptions”). The table options will be a single object
containing all the options to be set (e.g. {option1: “value1”, optionX:
“valueX”,…}). <b>Note</b>: All options are optional, but failure to provide
some options will prevent certain functionality in the table. Also, all options
are accessible as data properties after table initialization. </span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<table class=MsoTableGrid border=1 cellspacing=0 cellpadding=0
 style='border-collapse:collapse;border:none'>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  background:#D9D9D9;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Name</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border:solid windowtext 1.0pt;
  border-left:none;background:#D9D9D9;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt;color:black'>Description</span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border:solid windowtext 1.0pt;
  border-left:none;background:#D9D9D9;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt;color:black'>Data Type</span></p>
  </td>
 </tr>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>columnData</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>An array of Tabulator column definitions that are
  used to setup the different columns in the table. You will want to create the
  column definitions outside of the WowTable if functionality is needed in the
  columns like dropdown lists, custom functions, etc.. This parameter is
  optional and should not be provided if the <b>columnDataApi</b> parameter is
  supplied.</span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Array of column definitions (column definition
  array)</span></p>
  </td>
 </tr>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>columnDataApi</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>When provided, the WowTable will query this API and
  retrieve an array of column definitions. This parameter overrides the <b>columnData</b>
  parameter.</span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>URL endpoint (string)</span></p>
  </td>
 </tr>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>rowData</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>An array of data to be loaded into the table. This
  parameter is optional and should not be provided if the <b>rowDataApi</b>
  parameter is supplied.</span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Array of data items (row data array)</span></p>
  </td>
 </tr>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>rowDataApi</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>When provided, the WowTable will query this API and
  retrieve an array of data items that will be loaded into the table. This
  parameter overrides the <b>rowData</b> parameter.</span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>URL endpoint (string)</span></p>
  </td>
 </tr>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>rowKey</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>When provided, this will be the field name of the
  column in the table to use as the primary key for rows. This is used by some
  functions when identifying which row is being affected or will be updated
  when a new item is saved. If this value is not provided it will default to “<b>id</b>”.</span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Field name of column (string)</span></p>
  </td>
 </tr>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>updateDataApi</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>This is the API that will be used when saving edited
  data in the table. This is also the API that will be used when importing an
  Excel spreadsheet. This parameter is not needed if items in the table are not
  editable.</span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>URL endpoint (string)</span></p>
  </td>
 </tr>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>addDataApi</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>This is the API that will be used when adding a new
  item to the table. Depending on how you design your API, this could be the
  same endpoint as the update data API. This parameter is not needed if you
  will not be adding new rows to the table.</span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>URL endpoint (string)</span></p>
  </td>
 </tr>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>deleteDataApi</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>This is the API that will be used when deleting
  items in the table. This parameter is not needed if items cannot be deleted.</span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>URL endpoint (string)</span></p>
  </td>
 </tr>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>promptInfoColumn</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>This is the field name of the column that will be
  used to identify which row is being affected when prompting the user. At the
  present this is only used when prompting the user to confirm the deletion of
  a row in the table. This parameter is optional and by not supplying it the
  row being deleted wont be identified (the user will just be asked to confirm
  the data deletion). </span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Field name of column (string)</span></p>
  </td>
 </tr>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>showAdvancedSearch</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>When provided and set to true, this enables the
  advanced search functionality of the WowTable. This will display the Advanced
  Search button in the upper left and an expandable filters dialog.</span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>True or False (boolean)</span></p>
  </td>
 </tr>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>showToggleColumns</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>When provided and set to true, this enables the
  toggle columns functionality of the WowTable which allows the user to hide
  and show columns. An icon will appear in the upper left of the WowTable which
  displays a checkable list of columns that can be shown/hidden.</span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>True or False (boolean)</span></p>
  </td>
 </tr>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>excludedToggleColumns</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>When provided, this array of field names (strings) is
  used to exclude the specified columns from the toggle columns list (based on
  the columns defined field). The primary use for this property is to prevent
  the showing of columns that are meant to be permanently hidden, but it can be
  used to prevent the view state toggling of any column.</span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Array of field names (string array)</span></p>
  </td>
 </tr>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>showAddNew</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>When provided and set to true, an Add New button
  will be displayed in the upper right of the WowTable. If the parameter <b>doAddNewInTable</b>
  is supplied and set to true, a new row will be added to the table when the
  button is clicked. If <b>doAddNewInTable</b> is set to false, then an <b>add-new-item</b>
  event will be emited when the button is clicked and can be handled outside of
  the WowTable.</span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>True or False (boolean)</span></p>
  </td>
 </tr>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>showDelete</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>When provided and set to true, a Delete button will
  be shown in the last column of the table (auto added new column). Clicking on
  the button will delete the row in the table containing the clicked button and
  a call will be made to the <b>deleteDataApi</b> URL passing in data for the
  row to be deleted.</span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>True or False (boolean)</span></p>
  </td>
 </tr>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>doAddNewInTable</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>When provided and set to true, clicking the Add New
  button will cause a new editable row to be added to the table. A Save and
  Cancel button will appear at the end of the new row which allows the user to
  save the newly entered data or cancel the adding of the new item (new row is
  removed from the table). During the editing of a new row, all of the other
  rows in the table are un-editable (regardless if the parameter <b>doSingleRowEditing</b>
  is set). When Save is clicked, a call will be made to the <b>addDataApi</b>
  URL, passing in data for the newly added row.</span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>True or False (boolean)</span></p>
  </td>
 </tr>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>doSingleRowEditing</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>When provided and set to true, an Edit button will
  be shown in the last column of the table (auto added new column that is
  placed just before the Delete button column if it is enabled). All of the
  rows in the table are un-editable until the Edit button is clicked. When Edit
  is clicked, an <b>edit-row</b> event will be emitted which contains the data
  for the row (so any additional processing can be performed if needed). The
  row in which it was clicked will become editable and the Edit button (and
  Delete) are hidden and a Save and Cancel button are shown. When Save is
  clicked, a call will be made to the <b>updateDataApi</b> URL, passing in data
  for the updated row.</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>&nbsp;</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>If the parameter is not provided or set to false,
  the table will be set to free edit mode. What this allows for is any editable
  cell on any row in the table can be freely edited at any time. Once a cell is
  edited a Save and Cancel button will appear in the upper left of the
  WowTable. After the user is done editing they can click the Save button to
  save all the changes they have made, or click the Cancel button which will
  revert all the changes they have made in the table. When Save is clicked, a
  call will be made to the <b>updateDataApi</b> URL, passing in data for all
  the updated rows.</span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>True or False (boolean)</span></p>
  </td>
 </tr>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>showEditOnLeft</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>When provided and set to true, this will cause the
  Edit, Save, Cancel, and Delete row buttons to appear at the beginning of each
  row on the left side rather then at the end of the row on the right.</span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>True or False (boolean)</span></p>
  </td>
 </tr>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>doNoEditing</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>When set to true, this indicates that no editing
  will be performed in the table (no add new or editing). This is used to
  disable and hide functionality in the table related to the editing of data.</span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>True or False (boolean)</span></p>
  </td>
 </tr>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>showImportExcel</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>When provided and set to true, an Import Excel
  button will appear in the bottom right of the WowTable. Clicking on the
  button will prompt the user to select an xls or xlsx file to be imported.
  Once selected, the file will be parsed into a JSON array and the data will be
  sent to the <b>updateDataApi</b> URL endpoint.</span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>True or False (boolean)</span></p>
  </td>
 </tr>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>importExcelValidation</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>When provided, this is an array of field names that
  will be used to validate the Excel file to be imported (e.g. [“id”, “Name”,
  “Address”]). The Excel file will be parsed and checked that the array of data
  items (rows) contains all of the fields that are supplied with this
  parameter. This is basic validation to ensure all the required fields exist
  and were properly parsed before sending the data to the API. More advanced
  validation can be performed using the <b>dataValidation </b>property.</span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Array of field names (string array)</span></p>
  </td>
 </tr>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>showExportExcel</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>When provided and set to true, an Export Excel
  button will appear in the bottom right of the WowTable. Clicking on the
  button will export all of the data in the table as an Excel xlsx file.</span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>True or False (boolean)</span></p>
  </td>
 </tr>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>exportExcelFileName</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>When provided, this is the name that will be given
  to the exported Excel file (this is the file name minus the extension). If
  this parameter is not supplied, the exported excel file name will default to
  “data_20210825104530.xlsx”. A time stamp will always be appended to the file
  name in the format “_yyyyMMDDHHmmss”.</span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>File Name (string)</span></p>
  </td>
 </tr>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>groupRowBy</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>When provided, this is the field name of the column
  that rows should be grouped by. All rows that contain the same value in the
  designated column will be grouped together in a collapsible group.</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>&nbsp;</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>If you want to define a complex group with groups
  nested under groups, you can pass in an array of column field names. Each
  field in the array will be a sub group of the preceding field name.</span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Field name of column(s) (string or array)</span></p>
  </td>
 </tr>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt;color:black'>groupHeaderTitle</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>This is an array of titles to use in group headers. The
  index of the item in the array corresponds to the nested group level relative
  to the parent (the first title would related to the top most group).</span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Array of group titles (string array)</span></p>
  </td>
 </tr>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt;color:black'>groupStartOpenCount</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>When provided, this is the minimum number of rows
  that each group must contain for it to initially be displayed expanded
  (showing all the rows it contains). If the count is less then the provided
  number, the group will initially be displayed in a collapsed state showing no
  rows. If this property is not supplied when the <b>groupRowBy</b> property is
  set, all groups will initially be displayed in an expanded state.</span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Number of rows (integer)</span></p>
  </td>
 </tr>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt;color:black'>disablePagination</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>When set to true, this disables pagination
  functionality in the table. By default the table will use local pagination.</span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>True or False (boolean)</span></p>
  </td>
 </tr>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt;color:black'>paginationSize</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Sets the initial max number of rows to display on
  each page in the table. This is also the number of rows that will be
  requested if using remote pagination. This value can be overridden by
  selecting a different page size in the pagination size selector (if page size
  selection is enabled). If not set, this will default to 100. This is a pass
  through to the </span><b><span style='font-size:10.0pt;color:black'>paginationSize</span></b><span
  style='font-size:10.0pt;color:black'> option on the Tabulator table.</span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Number of rows (integer)</span></p>
  </td>
 </tr>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt;color:black'>paginationSizeSelector</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>This allows you to define the page size options that
  will appear in the page size selection element of the table. To define the
  list of available size options you will set this to an array of numbers
  representing the available sizes (e.g. [15, 25, 50, 100]). If not set, this
  will default to [50, 100, 250, 500, 1000]. This is a pass through to the </span><b><span
  style='font-size:10.0pt;color:black'>paginationSizeSelector </span></b><span
  style='font-size:10.0pt;color:black'>option on the Tabulator table.</span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Array of page sizes (integer array)</span></p>
  </td>
 </tr>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt;color:black'>doRemotePagination</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>When provided and set to true, this will cause the
  WowTable to function in remote pagination mode. All pagination, filtering,
  and sorting will be performed by the remote server and not by the Tabulator
  table itself. When this is set to true, the </span><b><span style='font-size:
  10.0pt;color:black'>remotePaginationApi</span></b><span style='font-size:
  10.0pt'> option needs to be set to an Ajax URL.</span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>True or False (boolean)</span></p>
  </td>
 </tr>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt;color:black'>remotePaginationApi</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>This is the URL for the API that will be used for
  remote pagination, filtering, and sorting. The Tabulator table will make an
  Ajax request to this API. </span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>&nbsp;</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>When making the request, a query string parameter “<b>params</b>”
  will be passed that contains a URI encoded JSON string of parameters. The
  parameters object will contain the following properties:</span></p>
  <p class=MsoListParagraphCxSpFirst style='margin-top:0in;margin-right:0in;
  margin-bottom:0in;margin-left:20.25pt;text-indent:-.25in;line-height:normal'><span
  style='font-size:10.0pt'>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  </span></span><b><span style='font-size:10.0pt'>page</span></b><span
  style='font-size:10.0pt'> – Number of the page requested.</span></p>
  <p class=MsoListParagraphCxSpMiddle style='margin-top:0in;margin-right:0in;
  margin-bottom:0in;margin-left:20.25pt;text-indent:-.25in;line-height:normal'><span
  style='font-size:10.0pt'>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  </span></span><b><span style='font-size:10.0pt'>size</span></b><span
  style='font-size:10.0pt'> – Max number of rows to return.</span></p>
  <p class=MsoListParagraphCxSpMiddle style='margin-top:0in;margin-right:0in;
  margin-bottom:0in;margin-left:20.25pt;text-indent:-.25in;line-height:normal'><span
  style='font-size:10.0pt'>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  </span></span><b><span style='font-size:10.0pt'>sorters</span></b><span
  style='font-size:10.0pt'> – Array of Tabulator sort definitions (e.g. {
  field: “ABC”, dir: ”asc” } ).</span></p>
  <p class=MsoListParagraphCxSpLast style='margin-top:0in;margin-right:0in;
  margin-bottom:0in;margin-left:20.25pt;text-indent:-.25in;line-height:normal'><span
  style='font-size:10.0pt'>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  </span></span><b><span style='font-size:10.0pt'>filters</span></b><span
  style='font-size:10.0pt'> – Array of Tabulator filter definitions (e.g. {
  field:”ABC”, type: “&gt;=”, value: “100” } ).</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>&nbsp;</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>More details on remote pagination with the Tabulator
  table can be found at </span><a
  href="http://tabulator.info/docs/4.9/page#example-table-pagination"><span
  style='font-size:10.0pt'>http://tabulator.info/docs/4.9/page#example-table-pagination</span></a><span
  style='font-size:10.0pt'>.</span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>URL endpoint (string)</span></p>
  </td>
 </tr>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt;color:black'>tableLayout</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>This sets the column layout mode for the Tabulator
  table (default is <b>fitData</b>). This determines how the table should
  layout its columns. The available options are: </span></p>
  <p class=MsoListParagraphCxSpFirst style='margin-top:0in;margin-right:0in;
  margin-bottom:0in;margin-left:20.25pt;text-indent:-.25in;line-height:normal'><span
  style='font-size:10.0pt'>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  </span></span><b><span style='font-size:10.0pt'>fitData</span></b><span
  style='font-size:10.0pt'> - Will resize the tables columns to fit the data
  held in each column.</span></p>
  <p class=MsoListParagraphCxSpMiddle style='margin-top:0in;margin-right:0in;
  margin-bottom:0in;margin-left:20.25pt;text-indent:-.25in;line-height:normal'><span
  style='font-size:10.0pt'>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  </span></span><b><span style='font-size:10.0pt'>fitDataFill</span></b><span
  style='font-size:10.0pt'> - Functions in the same way as the fitData mode,
  but ensures that rows are always at least the full width of the table.</span></p>
  <p class=MsoListParagraphCxSpMiddle style='margin-top:0in;margin-right:0in;
  margin-bottom:0in;margin-left:20.25pt;text-indent:-.25in;line-height:normal'><span
  style='font-size:10.0pt'>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  </span></span><b><span style='font-size:10.0pt'>fitDataStretch</span></b><span
  style='font-size:10.0pt'> - Functions in the same way as the fitDataFill
  mode, but instead of stretching the empty row to fill the table it stretches
  the last visible column.</span></p>
  <p class=MsoListParagraphCxSpMiddle style='margin-top:0in;margin-right:0in;
  margin-bottom:0in;margin-left:20.25pt;text-indent:-.25in;line-height:normal'><span
  style='font-size:10.0pt'>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  </span></span><b><span style='font-size:10.0pt'>fitDataTable</span></b><span
  style='font-size:10.0pt'> - Will set the column widths in the same way as the
  fitData mode, but it will also then resize the width of the table to match
  the total width of the columns.</span></p>
  <p class=MsoListParagraphCxSpLast style='margin-top:0in;margin-right:0in;
  margin-bottom:0in;margin-left:20.25pt;text-indent:-.25in;line-height:normal'><span
  style='font-size:10.0pt'>-<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  </span></span><b><span style='font-size:10.0pt'>fitColumns</span></b><span
  style='font-size:10.0pt'> - Cause Tabulator to resize columns so they fit
  perfectly in the available table width.</span></p>
  <p class=MsoNormal style='margin-top:0in;margin-right:0in;margin-bottom:0in;
  margin-left:2.25pt;line-height:normal'><span style='font-size:10.0pt'>&nbsp;</span></p>
  <p class=MsoNormal style='margin-top:0in;margin-right:0in;margin-bottom:0in;
  margin-left:2.25pt;line-height:normal'><span style='font-size:10.0pt'>A full
  list of available modes with details can be found at </span><a
  href="http://tabulator.info/docs/4.9/layout"><span style='font-size:10.0pt'>http://tabulator.info/docs/4.9/layout</span></a><span
  style='font-size:10.0pt'> .</span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Layout mode name (string)</span></p>
  </td>
 </tr>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt;color:black'>tableClasses</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>This is an optional array of CSS class names to
  apply to the Tabulator table. This can be any existing valid SCSS class name.
  By default one of the <b>sizing-toprowX</b> class will be added to the table
  which is used to control vertical sizing (which class is determined by which
  options have been set on the table). There are four vertical sizing classes
  that can be used based on the layout of the WowTable, or you can provide your
  own custom CSS classes. No default classes will be added if an array of class
  names is provided.</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>&nbsp;</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>The four predefined classes will all be named with
  the format <b>sizing-toprowX</b> where X is the number of rows that will be
  visible above the table (e.g. sizing-toprow2). For example, if you will be
  showing the Add New button along with the Advanced Filters (each takes up one
  row), you would use the class <b>sizing-toprow2</b>. If you will also be
  showing a row of custom buttons above the grid then you would want to use the
  class <b>sizing-toprow3</b>. The predefined vertical sizing classes are <b>sizing-toprow0</b>
  thru <b>sizing-toprow3</b>. </span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Array of CSS class names (string array)</span></p>
  </td>
 </tr>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt;color:black'>tableTheme</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>This is what indicates which theme the Tabulator
  table should use. The theme is what diticates the general look and feel of
  the table. By default the Tabulator table will use the standard theme. The
  available themes are: <b>standard</b>, <b>simple</b>, <b>midnight</b>, <b>modern</b>,
  <b>bootstrap</b>, <b>semantic</b>, <b>bulma</b>, and <b>materialize</b>. You
  can also set the theme to <b>none</b> which will cause the table to render
  with no theme applied (this can be used if you plan to apply a custom theme).</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>More details on Tabulator table themes can be found
  at </span><a href="http://tabulator.info/examples/4.9#theming"><span
  style='font-size:10.0pt'>http://tabulator.info/examples/4.9#theming</span></a><span
  style='font-size:10.0pt'> .</span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Name of Theme (string)</span></p>
  </td>
 </tr>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt;color:black'>tableFontSize</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>When provided this determines the size of the font
  that will be used by the Tabulator table when rendering its contents. The
  default size is <b>12px</b> and this can be set to any pixel value.</span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Size of font (string)</span></p>
  </td>
 </tr>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt;color:black'>wowTableClasses</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>This is an optional array of CSS class names that
  will be applied to the div that encapsulates all elements of the WowTable
  (Tabulator table, buttons, etc). </span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Array of CSS class names (string array)</span></p>
  </td>
 </tr>
 <tr>
  <td width=146 valign=top style='width:109.55pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt;color:black'>hideRowCount</span></p>
  </td>
  <td width=411 valign=top style='width:308.1pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>When provided and set to true, this will hide the
  row count that is displayed on the screen just below the table.</span></p>
  </td>
  <td width=162 valign=top style='width:121.85pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>True or False (boolean)</span></p>
  </td>
 </tr>
</table>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><b><u><span style='font-size:14.0pt;
line-height:107%'>WowTable Data Validation</span></u></b></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>The WowTable can do data validation when saving new rows or
updating existing rows. To do this an async function needs to be passed to the <b>dataValidation</b>
property of the WowTable (:dataValidation =”validateFunction”). The function
needs to have one input parameter which will be an array of data to be added or
updated (same format as <b>rowData</b>). The function needs to either return a <b>true</b>
if validation passes, or an error message <b>string</b> if validation fails.
When the type returned is a string it signifies that validation failed and the
string will be displayed to the user in a modal dialog. <b>Note</b>: When
importing an excel spreadsheet, its data will be passed to the dataValidation
function for validation.</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><b><u><span style='font-size:14.0pt;
line-height:107%'>WowTable Functions and Data Properties</span></u></b></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>The following are some of the functions that can be access
and used by referencing the WowTable from withing the Vue page that is using
it. These functions can be used when wanting to work directly with the
Tabulator table or to provide additional functionality that is not currently a
part of the WowTable (the <b>table</b> data property of the WowTable provides
full access to the Tabulator table).</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><b><u><span style='font-size:10.0pt;
line-height:107%'>Functions</span></u></b></p>

<table class=MsoTableGrid border=1 cellspacing=0 cellpadding=0
 style='border-collapse:collapse;border:none'>
 <tr>
  <td width=138 valign=top style='width:103.25pt;border:solid windowtext 1.0pt;
  background:#D9D9D9;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Name</span></p>
  </td>
  <td width=384 valign=top style='width:4.0in;border:solid windowtext 1.0pt;
  border-left:none;background:#D9D9D9;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt;color:black'>Description</span></p>
  </td>
  <td width=198 valign=top style='width:148.25pt;border:solid windowtext 1.0pt;
  border-left:none;background:#D9D9D9;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt;color:black'>Input/Return Values</span></p>
  </td>
 </tr>
 <tr>
  <td width=138 valign=top style='width:103.25pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>setTableColumns</span></p>
  </td>
  <td width=384 valign=top style='width:4.0in;border-top:none;border-left:none;
  border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>This async function is used to setup the columns in
  the table. If the <b>columnDataApi</b> property is set to a URL it will be
  called and the table column info will be retrieved and set in the table. If
  the <b>columnData</b> property is set, the array of column descriptions in
  this property will be loaded into the table.</span></p>
  </td>
  <td width=198 valign=top style='width:148.25pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Input: NA</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>&nbsp;</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Output: NA</span></p>
  </td>
 </tr>
 <tr>
  <td width=138 valign=top style='width:103.25pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>setTableData</span></p>
  </td>
  <td width=384 valign=top style='width:4.0in;border-top:none;border-left:none;
  border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>This async function is used to load data into the
  table. If the <b>rowDataApi</b> is set to a URL it will be called and the row
  data will be retrieved and loaded into the table. If the <b>rowData</b>
  property is set, the array of row data in this property will be loaded into
  the table. </span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>&nbsp;</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>The function contains one optional input parameter, <b>refreshData</b>.
  When this is set to true, the data in the table will be refreshed and not
  reloaded (position, viewed page, etc. will not reset), otherwise the table
  will be fully reloaded and the position set back to row 1 of page 1. This
  value defaults to false.</span></p>
  </td>
  <td width=198 valign=top style='width:148.25pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Input: refreshData (Boolean) </span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>&nbsp;</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Output: NA</span></p>
  </td>
 </tr>
 <tr>
  <td width=138 valign=top style='width:103.25pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>saveUpdatedData</span></p>
  </td>
  <td width=384 valign=top style='width:4.0in;border-top:none;border-left:none;
  border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>This async function is used to save the array of
  updated data stored in the <b>editedData</b> property. When called the URL
  set in the <b>updateDataApi</b> property will be called and passed the array
  of data to be updated. If the saving of the data was successful this function
  will return a true.</span></p>
  </td>
  <td width=198 valign=top style='width:148.25pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Input: NA</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>&nbsp;</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Output: Boolean</span></p>
  </td>
 </tr>
 <tr>
  <td width=138 valign=top style='width:103.25pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>saveNewData</span></p>
  </td>
  <td width=384 valign=top style='width:4.0in;border-top:none;border-left:none;
  border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>This async function is used to save an array of
  table row data. The array of data is passed into the function and the URL set
  in the <b>addDataApi</b> property will be called and passed the data to be
  saved.</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>&nbsp;</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>The function contains two parameters, one required
  and one optional. The required parameter <b>data</b> must be supplied and is
  an array of row data to be saved (same format as data stored in the <b>editedData</b>
  and <b>rowData</b> properties). The second optional parameter <b>reloadTable</b>
  is used to instruct the table to reload its row data upon successfully saving
  the data. This basically instructs the function to call <b>setTableData</b>
  with no parameters. This parameter defaults to false.</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>&nbsp;</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>If the function call is successful this function
  will return the response data from the call made to the API, otherwise it
  will return a null. Normally the response will be an array of object id’s
  assigned to each new item when it is created in the database.</span></p>
  </td>
  <td width=198 valign=top style='width:148.25pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Input: data (array of row data)</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>    reloadTable (Boolean)</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>&nbsp;</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Output: API response data (generally array of object
  Ids)</span></p>
  </td>
 </tr>
 <tr>
  <td width=138 valign=top style='width:103.25pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>deleteData</span></p>
  </td>
  <td width=384 valign=top style='width:4.0in;border-top:none;border-left:none;
  border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>This async function is used to delete an array of
  table row data. The array of data is passed into the function and the URL set
  in the <b>deleteDataApi</b> property will be called and passed the data to be
  deleted.</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>&nbsp;</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>The function contains two parameters, one required
  and one optional. The required parameter <b>data</b> must be supplied and is
  an array of row data to be deleted (same format as data stored in the <b>editedData</b>
  and <b>rowData</b> properties). The second optional parameter <b>reloadTable</b>
  is used to instruct the table to reload its row data upon successfully
  deleting the data. This basically instructs the function to call <b>setTableData</b>
  with no parameters. This parameter defaults to false. If the deleting of the
  data was successful this function will return a true.</span></p>
  </td>
  <td width=198 valign=top style='width:148.25pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Input: data (array of row data)</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>    reloadTable (Boolean)</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>&nbsp;</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Output: Boolean</span></p>
  </td>
 </tr>
 <tr>
  <td width=138 valign=top style='width:103.25pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>exportExcel</span></p>
  </td>
  <td width=384 valign=top style='width:4.0in;border-top:none;border-left:none;
  border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>This function instructs the table to export its data
  as an Excel spreadsheet. The function has one optional parameter <b>filename</b>
  which is used to designate the name of the exported spreadsheet file. The
  file name is the name minus the extension, as all exports will have the
  extension .xlsx. This parameter defaults to “data”.</span></p>
  </td>
  <td width=198 valign=top style='width:148.25pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Input: File Name (string)</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>&nbsp;</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Output: NA</span></p>
  </td>
 </tr>
 <tr>
  <td width=138 valign=top style='width:103.25pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>importExcel</span></p>
  </td>
  <td width=384 valign=top style='width:4.0in;border-top:none;border-left:none;
  border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>This function is used to import, parse, and save the
  data contained within an Excel spreadsheet. This function has one input
  parameter <b>file</b> which is the file name and path of the spreadsheet file
  to be imported. </span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>&nbsp;</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>When importing a spreadsheet it will first be
  validated against the array of field names set in the <b>importExcelValidation</b>
  property. The data imported from the spreadsheet is saved to the <b>editedData</b>
  property and the then the <b>saveUpdatedData</b> function is called along
  with the <b>setTableData</b> function. If the import was successful a message
  stating such will be displayed on the screen, otherwise an error message will
  be displayed.</span></p>
  </td>
  <td width=198 valign=top style='width:148.25pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Input: File (string)</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>&nbsp;</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Output: NA</span></p>
  </td>
 </tr>
 <tr>
  <td width=138 valign=top style='width:103.25pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>setTableFilters</span></p>
  </td>
  <td width=384 valign=top style='width:4.0in;border-top:none;border-left:none;
  border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>This function is used to set the filters on the table.
  The function has one parameter <b>filters</b> which is an array of Tabulator
  filters to be applied to the table.</span></p>
  </td>
  <td width=198 valign=top style='width:148.25pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Input: Filters (array of filters)</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>&nbsp;</span></p>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Output: NA</span></p>
  </td>
 </tr>
</table>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><b><u><span style='font-size:10.0pt;
line-height:107%'>Data Properties</span></u></b></p>

<table class=MsoTableGrid border=1 cellspacing=0 cellpadding=0
 style='border-collapse:collapse;border:none'>
 <tr>
  <td width=138 valign=top style='width:103.25pt;border:solid windowtext 1.0pt;
  background:#D9D9D9;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Name</span></p>
  </td>
  <td width=384 valign=top style='width:4.0in;border:solid windowtext 1.0pt;
  border-left:none;background:#D9D9D9;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt;color:black'>Description</span></p>
  </td>
  <td width=198 valign=top style='width:148.25pt;border:solid windowtext 1.0pt;
  border-left:none;background:#D9D9D9;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt;color:black'>Data Type</span></p>
  </td>
 </tr>
 <tr>
  <td width=138 valign=top style='width:103.25pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>table</span></p>
  </td>
  <td width=384 valign=top style='width:4.0in;border-top:none;border-left:none;
  border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>This is a reference to the Tabulator table used in
  the WowTable. This provides full access to the table so that any
  functionality of the Tabulator table can be accessed even if the WowTable
  wrapper doesn’t yet provide the needed functionality.</span></p>
  </td>
  <td width=198 valign=top style='width:148.25pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Tabulator table reference</span></p>
  </td>
 </tr>
 <tr>
  <td width=138 valign=top style='width:103.25pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>editedData</span></p>
  </td>
  <td width=384 valign=top style='width:4.0in;border-top:none;border-left:none;
  border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>This is an array that contains the data in the table
  that was edited. This is an array of rows in the same format as the data
  passed into the table and loaded into the table. This data is used by the <b>saveUpdatedData</b>
  function when saving update data as well as it is what is populated when
  importing an Excel spreadsheet. </span></p>
  </td>
  <td width=198 valign=top style='width:148.25pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Array of table row objects</span></p>
  </td>
 </tr>
 <tr>
  <td width=138 valign=top style='width:103.25pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>showOverideWaitSpinner</span></p>
  </td>
  <td width=384 valign=top style='width:4.0in;border-top:none;border-left:none;
  border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>This property is used to show or hide the wait
  spinner that is displayed on the screen. When set to true, the wait spinner
  will be shown. Note that the user will be unable to interact with the page
  when the wait spinner is being shown. This property overrides the normal
  showing of the wait spinner on the table and forces it to remain visible when
  set to true. When set to false, the wait spinner will behave normally and
  show/hide when appropriate. </span></p>
  </td>
  <td width=198 valign=top style='width:148.25pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>True or False</span></p>
  </td>
 </tr>
</table>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><b><u><span style='font-size:14.0pt;
line-height:107%'>WowTable Events</span></u></b></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>The following are the events emitted by the table which can
be subscribed to. These events are subscribed to in the usual manner for Vue
components (e.g. @some-event =”someFunction”).</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<table class=MsoTableGrid border=1 cellspacing=0 cellpadding=0
 style='border-collapse:collapse;border:none'>
 <tr>
  <td width=138 valign=top style='width:103.25pt;border:solid windowtext 1.0pt;
  background:#D9D9D9;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>Name</span></p>
  </td>
  <td width=384 valign=top style='width:4.0in;border:solid windowtext 1.0pt;
  border-left:none;background:#D9D9D9;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt;color:black'>Description</span></p>
  </td>
  <td width=198 valign=top style='width:148.25pt;border:solid windowtext 1.0pt;
  border-left:none;background:#D9D9D9;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt;color:black'>Data Sent</span></p>
  </td>
 </tr>
 <tr>
  <td width=138 valign=top style='width:103.25pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>add-new-item</span></p>
  </td>
  <td width=384 valign=top style='width:4.0in;border-top:none;border-left:none;
  border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>This event is emitted when the <b>Add New</b> button
  is clicked and the  <b>doAddNewInTable</b> option is set to false. The
  purpose of this event is so a custom new item input form/dialog can be shown
  to capture the input of a new item rather then it being directly added in the
  table.</span></p>
  </td>
  <td width=198 valign=top style='width:148.25pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>NA</span></p>
  </td>
 </tr>
 <tr>
  <td width=138 valign=top style='width:103.25pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>edit-row</span></p>
  </td>
  <td width=384 valign=top style='width:4.0in;border-top:none;border-left:none;
  border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>This event is emitted when the <b>Edit</b> button on
  a row is clicked (edit is only shown when the <b>doSingleRowEditing</b>
  option is set to true). The event will return the row data in JSON format for
  the row in which edit was clicked. </span></p>
  </td>
  <td width=198 valign=top style='width:148.25pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>JSON formatted row data</span></p>
  </td>
 </tr>
 <tr>
  <td width=138 valign=top style='width:103.25pt;border:solid windowtext 1.0pt;
  border-top:none;padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>data-updated</span></p>
  </td>
  <td width=384 valign=top style='width:4.0in;border-top:none;border-left:none;
  border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>&nbsp;</span></p>
  </td>
  <td width=198 valign=top style='width:148.25pt;border-top:none;border-left:
  none;border-bottom:solid windowtext 1.0pt;border-right:solid windowtext 1.0pt;
  padding:0in 5.4pt 0in 5.4pt'>
  <p class=MsoNormal style='margin-bottom:0in;line-height:normal'><span
  style='font-size:10.0pt'>&nbsp;</span></p>
  </td>
 </tr>
</table>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><b><u><span style='font-size:14.0pt;
line-height:107%'>Notes on API Design</span></u></b></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>When developing API’s that supply data to the table and
accept data from the table, the following describes the expected data formats
(in and out) and what, if any, responses are expected. One thing you will
notice is that all of the API’s are expected to return or accept arrays of
data. The reason for this is that at some point the table may be updated to
support bulk adding or deleting of items so it has been designed with that
thought in mind (spreadsheet imports already support bulk adding and editing).</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><b><span style='font-size:10.0pt;
line-height:107%'>Column Data API</span></b><span style='font-size:10.0pt;
line-height:107%'>: The API should return a JSON array of column definitions
for the table. Column definition format can be found in the Tabulator
documentation. The primary use of this API is for columns that need to be
dynamically generated on the server and cannot be predefined by setting the <b>columnData</b>
option.</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><b><span style='font-size:10.0pt;
line-height:107%'>Row Data API</span></b><span style='font-size:10.0pt;
line-height:107%'>: The API should return a JSON array of row data to be loaded
into the table. Each record in the array should conform to the format of the
columns that have been setup in the table. The table will map the field name of
each item in the record to the column with the same field name.</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><b><span style='font-size:10.0pt;
line-height:107%'>Update Data API</span></b><span style='font-size:10.0pt;
line-height:107%'>: The API should be designed in a way that it takes in an
array of updated items (rows). Regardless if there is one or many items, the
WowTable will always be supplying this as an array. No return data is expected
from this API call. This API is what will be called when importing a
spreadsheet and should support adding and updating items if new items can be
added via the spreadsheet. If an error occurs and a specific error message
should be communicated back to the user, a status code of <b>555</b> should be
returned along with the message as a string (HTML formatting of the string is
supported).</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><b><span style='font-size:10.0pt;
line-height:107%'>Add Data API</span></b><span style='font-size:10.0pt;
line-height:107%'>: This API is called when a new item is added to the table.
Regardless if there is one or many items to be added, it will always be sent as
an array of items. When the API is called by adding a new row to the table, it
will expect a response back from the API which will be an array of IDs (or
whatever is the primary key for the item in the table). When adding a new item
via the table it will always only use the first item returned in the array
(e.g. [“ID1”, “ID2”, …]) as the table only supports adding one item at a time
via the table. If no array is returned from the API call, the table data will
be reloaded so that the new items primary key field (usually a hidden column)
will be populated. If an error occurs and a specific error message should be
communicated back to the user, a status code of <b>555</b> should be returned
along with the message as a string (HTML formatting of the string is
supported).</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><span style='font-size:10.0pt;
line-height:107%'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0in'><b><span style='font-size:10.0pt;
line-height:107%'>Delete Data API</span></b><span style='font-size:10.0pt;
line-height:107%'>: The API should be designed to take in an array of items to
be deleted. If the deletion is successful it should return a status of <b>200</b>
with no data. If an error occurs and a specific error message should be
communicated back to the user, a status code of <b>555</b> should be returned
along with the message as a string (HTML formatting of the string is
supported). At the moment the table is only designed to allow the deletion of
one item at a time. </span></p>

</div>

</body>

</html>
