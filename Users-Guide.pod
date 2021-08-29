<font size="5" style="font-size: 20pt"><h1>WowTable Users Guide  </h1></font><font size="2" style="font-size: 10pt"><b>v.1.2</b></font></p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><font size="2" style="font-size: 10pt">The
following will describe how to use the WowTable (wrapper for
Tabulator grid). The WowTable adds a lot of functionality to the
Tabulator grid such as Advanced Search UI, in grid single row editing
or multi-row, deleting, Excel file importing, modal message dialogs,
etc.. The WowTable supports several ways to load table data and setup
columns which are all configurable via the table options.</font></p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><font size="2" style="font-size: 10pt">The
WowTable is a Vue.js component and consists of the following files:
WowTable.vue, AdvancedFilters.vue, and AdvancedFilterBar.vue. To use
the WowTable you just need to reference in the Vue page by including
it at the top of your script section (e.g. </font><font color="#0000ff"><font face="Consolas, serif"><font size="2" style="font-size: 9pt">import</font></font></font><font color="#000000"><font face="Consolas, serif"><font size="2" style="font-size: 9pt">
WowTable </font></font></font><font color="#0000ff"><font face="Consolas, serif"><font size="2" style="font-size: 9pt">from</font></font></font><font color="#000000"><font face="Consolas, serif"><font size="2" style="font-size: 9pt">
</font></font></font><font color="#a31515"><font face="Consolas, serif"><font size="2" style="font-size: 9pt">&quot;components/wowtable/WowTable.vue&quot;</font></font></font><font color="#000000"><font face="Consolas, serif"><font size="2" style="font-size: 9pt">;</font></font></font><font size="2" style="font-size: 10pt">
) and then adding it to the components section. Then you just need to
put it into you Vue template and pass in a table options object (e.g.
</font><font color="#0000ff"><font face="Consolas, serif"><font size="2" style="font-size: 9pt">&lt;</font></font></font><font color="#800000"><font face="Consolas, serif"><font size="2" style="font-size: 9pt">WowTable</font></font></font><font color="#000000"><font face="Consolas, serif"><font size="2" style="font-size: 9pt">
</font></font></font><font color="#ff0000"><font face="Consolas, serif"><font size="2" style="font-size: 9pt">:tableOptions</font></font></font><font color="#0000ff"><font face="Consolas, serif"><font size="2" style="font-size: 9pt">=&quot;tableSettings&quot;</font></font></font><font color="#000000"><font face="Consolas, serif"><font size="2" style="font-size: 9pt">
</font></font></font><font color="#ff0000"><font face="Consolas, serif"><font size="2" style="font-size: 9pt">ref</font></font></font><font color="#0000ff"><font face="Consolas, serif"><font size="2" style="font-size: 9pt">=&quot;wowTable&quot;/&gt;</font></font></font><font size="2" style="font-size: 10pt">
 ). You&rsquo;ll want a reference to the table if you plan to
directly access any of the functions or properties on the WowTable.</font></p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><font size="4" style="font-size: 14pt"><h2>WowTable
Dependencies</h2></font></p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<table cellpadding="7" cellspacing="0">
	<tr valign="top">
		<td width="160" bgcolor="#b3b3b3" style="background: #b3b3b3" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt"><h3><u>Name</u></h3></font></font></p>
		</td>
		<td width="218" bgcolor="#d9d9d9" style="background: #d9d9d9" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt"><h3><u>Description</u></h3></font></font></p>
		</td>
		<td width="351" bgcolor="#d9d9d9" style="background: #d9d9d9" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt"><h3><u>Details</u></h3></font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="107" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">Tabulator</font></font></p>
		</td>
		<td width="218" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt"><span lang="en-US">Tabulator
			4.9 is used as the core grid for the WowTable. Details about it
			can be found at the following link: </span></font></font><font color="#0563c1"><u><a href="http://tabulator.info/docs/4.9"><font face="Calibri, serif"><font size="2" style="font-size: 10pt"><span lang="en-US">http://tabulator.info/docs/4.9</span></font></font></a></u></font><font face="Calibri, serif"><font size="2" style="font-size: 10pt"><span lang="en-US">
			</span></font></font>
			</p>
		</td>
		<td width="351" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">Install
			using:</font></font></p>
			<p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in"><font face="Calibri, serif"><font size="2" style="font-size: 10pt">npm
			install tabulator-tables &ndash;save</font></font></p>
			<p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in"><br/>

			</p>
			<p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in"><font face="Calibri, serif"><font size="2" style="font-size: 10pt">Add
			the following to the &lt;head&gt; of the html document:</font></font></p>
			<p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in"><font face="Calibri, serif"><font size="2" style="font-size: 10pt">&lt;script
			type=&quot;text/javascript&quot;
			src=&quot;https://oss.sheetjs.com/sheetjs/xlsx.full.min.js&quot;&gt;&lt;/script&gt;</font></font></p>
			<p align="left" style="orphans: 2; widows: 2"><br/>

			</p>
		</td>
	</tr>
	<tr valign="top">
		<td width="107" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">Axios</font></font></p>
		</td>
		<td width="218" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt"><span lang="en-US">Axios
			is used for communication with API&rsquo;s. Details about it can
			be found at the following link: </span></font></font><font color="#0563c1"><u><a href="https://github.com/axios/axios"><font face="Calibri, serif"><font size="2" style="font-size: 10pt"><span lang="en-US">https://github.com/axios/axios</span></font></font></a></u></font><font face="Calibri, serif"><font size="2" style="font-size: 10pt"><span lang="en-US">
			</span></font></font>
			</p>
		</td>
		<td width="351" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">Install
			using:</font></font></p>
			<p align="left" style="orphans: 2; widows: 2"><font face="Calibri, serif"><font size="2" style="font-size: 10pt">npm
			install axios</font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="107" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">SheetJS</font></font></p>
		</td>
		<td width="218" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt"><span lang="en-US">SheetJS
			is used for the importing and exporting of Excel xlsx files.
			Details about it can be found at the following link:
			</span></font></font><font color="#0563c1"><u><a href="https://github.com/sheetjs/sheetjs"><font face="Calibri, serif"><font size="2" style="font-size: 10pt"><span lang="en-US">https://github.com/sheetjs/sheetjs</span></font></font></a></u></font><font face="Calibri, serif"><font size="2" style="font-size: 10pt"><span lang="en-US">
			</span></font></font>
			</p>
		</td>
		<td width="351" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">Install
			using:</font></font></p>
			<p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in"><font face="Calibri, serif"><font size="2" style="font-size: 10pt">npm
			install xlsx</font></font></p>
			<p align="left" style="orphans: 2; widows: 2"><br/>

			</p>
		</td>
	</tr>
	<tr valign="top">
		<td width="107" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">BootstrapVue</font></font></p>
		</td>
		<td width="218" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt"><span lang="en-US">BootstrapVue
			is used for the buttons, dialogs, and other UI elements. Details
			about it can be found at the following link:
			</span></font></font><font color="#0563c1"><u><a href="https://bootstrap-vue.org/"><font face="Calibri, serif"><font size="2" style="font-size: 10pt"><span lang="en-US">https://bootstrap-vue.org/</span></font></font></a></u></font><font face="Calibri, serif"><font size="2" style="font-size: 10pt"><span lang="en-US">
			. Note, this may be replaced later in favor of a different
			framework.</span></font></font></p>
		</td>
		<td width="351" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">Install
			using:</font></font></p>
			<p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in"><font face="Calibri, serif"><font size="2" style="font-size: 10pt">npm
			install bootstrap bootstrap-vue</font></font></p>
			<p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in"><br/>

			</p>
			<p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in"><font face="Calibri, serif"><font size="2" style="font-size: 10pt">Add
			the following to the app entry point (app.js or main.js):</font></font></p>
			<p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in"><font face="Calibri, serif"><font size="2" style="font-size: 10pt">import
			{ BootstrapVue } from 'bootstrap-vue';</font></font></p>
			<p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in"><font face="Calibri, serif"><font size="2" style="font-size: 10pt">//
			Import Bootstrap an BootstrapVue CSS files (order is important)</font></font></p>
			<p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in"><font face="Calibri, serif"><font size="2" style="font-size: 10pt">import
			'bootstrap/dist/css/bootstrap.css';</font></font></p>
			<p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in"><font face="Calibri, serif"><font size="2" style="font-size: 10pt">import
			'bootstrap-vue/dist/bootstrap-vue.css';</font></font></p>
			<p align="left" style="orphans: 2; widows: 2"><font face="Calibri, serif"><font size="2" style="font-size: 10pt">Vue.use(BootstrapVue);</font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="107" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">Font
			Awesome</font></font></p>
		</td>
		<td width="218" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt"><span lang="en-US">Font
			Awesome is used for some of the icons shown in the WowTable.
			Details about it can be found at the following link:
			</span></font></font><font color="#0563c1"><u><a href="https://fontawesome.com/"><font face="Calibri, serif"><font size="2" style="font-size: 10pt"><span lang="en-US">https://fontawesome.com/</span></font></font></a></u></font><font face="Calibri, serif"><font size="2" style="font-size: 10pt"><span lang="en-US">
			</span></font></font>
			</p>
		</td>
		<td width="351" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">Install
			using:</font></font></p>
			<p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in"><font face="Calibri, serif"><font size="2" style="font-size: 10pt">npm
			install font-awesome</font></font></p>
			<p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in"><br/>

			</p>
			<p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in"><font face="Calibri, serif"><font size="2" style="font-size: 10pt">Add
			the following to the &lt;head&gt; of the html document:</font></font></p>
			<p align="left" style="orphans: 2; widows: 2"><font face="Calibri, serif"><font size="2" style="font-size: 10pt">&lt;link
			rel=&quot;stylesheet&quot;
			href=&quot;https://use.fontawesome.com/releases/v5.8.1/css/all.css&quot;
			crossorigin=&quot;anonymous&quot;&gt;</font></font></p>
		</td>
	</tr>
</table>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><font size="4" style="font-size: 14pt"><h2>WowTable
Properties</h2></font></p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><font size="2" style="font-size: 10pt">The
following is a list of all the properties that can be set on the
WowTable. </font>
</p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<table width="800" cellpadding="7" cellspacing="0">
       <tr valign="top">
		<td width="119" bgcolor="#d9d9d9" style="background: #d9d9d9" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt"><h3><u>Name</u></h3></font></font></p>
		</td>
		<td width="404" bgcolor="#d9d9d9" style="background: #d9d9d9" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt"><h3><u>Description</u></h3></font></font></p>
		</td>
		<td width="180" bgcolor="#d9d9d9" style="background: #d9d9d9" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt"><h3><u>Property
			Type</u></h3></font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="119" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">tableOptions</font></font></p>
		</td>
		<td width="404" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">This
			property is set to a JSON object containing all of the setup
			options for the table (e.g. {option1: &ldquo;value1&rdquo;,
			option2: &ldquo;value2&rdquo;,&hellip;}). For a complete list of
			options see the <b>WowTable Options</b> section below.</font></font></p>
		</td>
		<td width="152" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">Object</font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="119" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">dataValidation</font></font></p>
		</td>
		<td width="404" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">This
			property is set to a function that will be used to validate new or
			updated data. For a complete description on using this property
			see the <b>WowTable Data Validation</b> section below.</font></font></p>
		</td>
		<td width="152" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">Function</font></font></p>
		</td>
	</tr>
</table>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><font size="4" style="font-size: 14pt"><h2>WowTable
Options</h2></font></p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><font size="2" style="font-size: 10pt">The
following is a list of option parameters that can be supplied to the
WowTable. The options are set by passing an object containing the
options to the </font><font size="2" style="font-size: 10pt"><b>tableOptions</b></font><font size="2" style="font-size: 10pt">
property of the WowTable (:tableOptions=&rdquo;myOptions&rdquo;). The
table options will be a single object containing all the options to
be set (e.g. {option1: &ldquo;value1&rdquo;, optionX: &ldquo;valueX&rdquo;,&hellip;}).
</font><font size="2" style="font-size: 10pt"><b>Note</b></font><font size="2" style="font-size: 10pt">:
All options are optional, but failure to provide some options will
prevent certain functionality in the table. Also, all options are
accessible as data properties after table initialization. </font>
</p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<table cellpadding="7" cellspacing="0">
	<tr valign="top">
		<td width="132" bgcolor="#d9d9d9" style="background: #d9d9d9" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt"><h3><u>Name</u></h3></font></font></p>
		</td>
		<td width="395" bgcolor="#d9d9d9" style="background: #d9d9d9" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt"><h3><u>Description</u></h3></font></font></p>
		</td>
		<td width="160" bgcolor="#d9d9d9" style="background: #d9d9d9" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt"><h3><u>Data
			Type</u></h3></font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="132" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">columnData</font></font></p>
		</td>
		<td width="395" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">An
			array of Tabulator column definitions that are used to setup the
			different columns in the table. You will want to create the column
			definitions outside of the WowTable if functionality is needed in
			the columns like dropdown lists, custom functions, etc.. This
			parameter is optional and should not be provided if the
			<b>columnDataApi</b> parameter is supplied.</font></font></p>
		</td>
		<td width="149" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">Array
			of column definitions</font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="132" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">columnDataApi</font></font></p>
		</td>
		<td width="395" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">When
			provided, the WowTable will query this API and retrieve an array
			of column definitions. This parameter overrides the <b>columnData</b>
			parameter.</font></font></p>
		</td>
		<td width="149" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">URL
			endpoint (string)</font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="132" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">rowData</font></font></p>
		</td>
		<td width="395" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">An
			array of data to be loaded into the table. This parameter is
			optional and should not be provided if the <b>rowDataApi</b>
			parameter is supplied.</font></font></p>
		</td>
		<td width="149" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">Array
			of data items</font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="132" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">rowDataApi</font></font></p>
		</td>
		<td width="395" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">When
			provided, the WowTable will query this API and retrieve an array
			of data items that will be loaded into the table. This parameter
			overrides the <b>rowData</b> parameter.</font></font></p>
		</td>
		<td width="149" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">URL
			endpoint (string)</font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="132" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">rowKey</font></font></p>
		</td>
		<td width="395" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">When
			provided, this will be the field name of the column in the table
			to use as the primary key for rows. This is used by some functions
			when identifying which row is being affected or will be updated
			when a new item is saved. If this value is not provided it will
			default to &ldquo;<b>id</b>&rdquo;.</font></font></p>
		</td>
		<td width="149" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">Field
			name of column (string)</font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="132" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">updateDataApi</font></font></p>
		</td>
		<td width="395" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">This
			is the API that will be used when saving edited data in the table.
			This is also the API that will be used when importing an Excel
			spreadsheet. This parameter is not needed if items in the table
			are not editable.</font></font></p>
		</td>
		<td width="149" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">URL
			endpoint (string)</font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="132" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">addDataApi</font></font></p>
		</td>
		<td width="395" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">This
			is the API that will be used when adding a new item to the table.
			Depending on how you design your API, this could be the same
			endpoint as the update data API. This parameter is not needed if
			you will not be adding new rows to the table.</font></font></p>
		</td>
		<td width="149" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">URL
			endpoint (string)</font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="132" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">deleteDataApi</font></font></p>
		</td>
		<td width="395" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">This
			is the API that will be used when deleting items in the table.
			This parameter is not needed if items cannot be deleted.</font></font></p>
		</td>
		<td width="149" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">URL
			endpoint (string)</font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="132" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">promptInfoColumn</font></font></p>
		</td>
		<td width="395" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">This
			is the field name of the column that will be used to identify
			which row is being affected when prompting the user. At the
			present this is only used when prompting the user to confirm the
			deletion of a row in the table. This parameter is optional and by
			not supplying it the row being deleted wont be identified (the
			user will just be asked to confirm the data deletion). </font></font>
			</p>
		</td>
		<td width="149" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">Field
			name of column (string)</font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="132" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">showAdvancedSearch</font></font></p>
		</td>
		<td width="395" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">When
			provided and set to true, this enables the advanced search
			functionality of the WowTable. This will display the Advanced
			Search button in the upper left and an expandable filters dialog.</font></font></p>
		</td>
		<td width="149" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">True
			or False</font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="132" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">showToggleColumns</font></font></p>
		</td>
		<td width="395" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">When
			provided and set to true, this enables the toggle columns
			functionality of the WowTable which allows the user to hide and
			show columns. An icon will appear in the upper left of the
			WowTable which displays a checkable list of columns that can be
			shown/hidden.</font></font></p>
		</td>
		<td width="149" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">True
			or False</font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="132" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">excludedToggleColumns</font></font></p>
		</td>
		<td width="395" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">When
			provided, this array of field names (strings) is used to exclude
			the specified columns from the toggle columns list (based on the
			columns defined field). The primary use for this property is to
			prevent the showing of columns that are meant to be permanently
			hidden, but it can be used to prevent the view state toggling of
			any column.</font></font></p>
		</td>
		<td width="149" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">Array
			of field names</font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="132" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">showAddNew</font></font></p>
		</td>
		<td width="395" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">When
			provided and set to true, an Add New button will be displayed in
			the upper right of the WowTable. If the parameter <b>doAddNewInTable</b>
			is supplied and set to true, a new row will be added to the table
			when the button is clicked. If <b>doAddNewInTable</b> is set to
			false, then an <b>add-new-item</b> event will be emited when the
			button is clicked and can be handled outside of the WowTable.</font></font></p>
		</td>
		<td width="149" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">True
			or False</font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="132" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">showDelete</font></font></p>
		</td>
		<td width="395" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">When
			provided and set to true, a Delete button will be shown in the
			last column of the table (auto added new column). Clicking on the
			button will delete the row in the table containing the clicked
			button and a call will be made to the <b>deleteDataApi</b> URL
			passing in data for the row to be deleted.</font></font></p>
		</td>
		<td width="149" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">True
			or False</font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="132" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">doAddNewInTable</font></font></p>
		</td>
		<td width="395" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">When
			provided and set to true, clicking the Add New button will cause a
			new editable row to be added to the table. A Save and Cancel
			button will appear at the end of the new row which allows the user
			to save the newly entered data or cancel the adding of the new
			item (new row is removed from the table). During the editing of a
			new row, all of the other rows in the table are un-editable
			(regardless if the parameter <b>doSingleRowEditing</b> is set).
			When Save is clicked, a call will be made to the <b>addDataApi</b>
			URL, passing in data for the newly added row.</font></font></p>
		</td>
		<td width="149" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">True
			or False</font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="132" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">doSingleRowEditing</font></font></p>
		</td>
		<td width="395" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">When
			provided and set to true, an Edit button will be shown in the last
			column of the table (auto added new column that is placed just
			before the Delete button column if it is enabled). All of the rows
			in the table are un-editable until the Edit button is clicked.
			When Edit is clicked, an <b>edit-row</b> event will be emitted
			which contains the data for the row (so any additional processing
			can be performed if needed). The row in which it was clicked will
			become editable and the Edit button (and Delete) are hidden and a
			Save and Cancel button are shown. When Save is clicked, a call
			will be made to the <b>updateDataApi</b> URL, passing in data for
			the updated row.</font></font></p>
			<p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in"><br/>

			</p>
			<p align="left" style="orphans: 2; widows: 2"><font face="Calibri, serif"><font size="2" style="font-size: 10pt">If
			the parameter is not provided or set to false, the table will be
			set to free edit mode. What this allows for is any editable cell
			on any row in the table can be freely edited at any time. Once a
			cell is edited a Save and Cancel button will appear in the upper
			left of the WowTable. After the user is done editing they can
			click the Save button to save all the changes they have made, or
			click the Cancel button which will revert all the changes they
			have made in the table. When Save is clicked, a call will be made
			to the <b>updateDataApi</b> URL, passing in data for all the
			updated rows.</font></font></p>
		</td>
		<td width="149" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">True
			or False</font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="132" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">showImportExcel</font></font></p>
		</td>
		<td width="395" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">When
			provided and set to true, an Import Excel button will appear in
			the bottom right of the WowTable. Clicking on the button will
			prompt the user to select an xls or xlsx file to be imported. Once
			selected, the file will be parsed into a JSON array and the data
			will be sent to the <b>updateDataApi</b> URL endpoint.</font></font></p>
		</td>
		<td width="149" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">True
			or False</font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="132" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">importExcelValidation</font></font></p>
		</td>
		<td width="395" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">When
			provided, this is an array of field names that will be used to
			validate the Excel file to be imported. The Excel file will be
			parsed and checked that the array of data items (rows) contains
			all of the fields that are supplied with this parameter. This is
			basic validation to ensure all the required fields exist and were
			properly parsed before sending the data to the API. More advanced
			validation can be performed using the <b>dataValidation </b>property.</font></font></p>
		</td>
		<td width="149" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">Array
			of field names</font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="132" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">showExportExcel</font></font></p>
		</td>
		<td width="395" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">When
			provided and set to true, an Export Excel button will appear in
			the bottom right of the WowTable. Clicking on the button will
			export all of the data in the table as an Excel xlsx file.</font></font></p>
		</td>
		<td width="149" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">True
			or False</font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="132" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">exportExcelFileName</font></font></p>
		</td>
		<td width="395" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">When
			provided, this is the name that will be given to the exported
			Excel file (this is the file name minus the extension). If this
			parameter is not supplied, the exported excel file name will
			default to &ldquo;data.xlsx&rdquo;.</font></font></p>
		</td>
		<td width="149" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">File
			Name (string)</font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="132" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">groupRowBy</font></font></p>
		</td>
		<td width="395" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">When
			provided, this is the field name of the column that rows should be
			grouped by. All rows that contain the same value in the designated
			column will be grouped together in a collapsible group.</font></font></p>
		</td>
		<td width="149" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">Field
			name of column (string)</font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="132" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font color="#000000"><font face="Consolas, serif"><font size="2" style="font-size: 9pt">groupStartOpenCount</font></font></font></p>
		</td>
		<td width="395" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">When
			provided, this is the minimum number of rows that each group must
			contain for it to initially be displayed expanded (showing all the
			rows it contains). If the count is less then the provided number,
			the group will initially be displayed in a collapsed state showing
			no rows. If this property is not supplied when the <b>groupRowBy</b>
			property is set, all groups will initially be displayed in an
			expanded state.</font></font></p>
		</td>
		<td width="149" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">Number
			of rows (integer)</font></font></p>
		</td>
	</tr>
</table>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><font size="4" style="font-size: 14pt"><h2>WowTable
Data Validation</h2></font></p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><font size="2" style="font-size: 10pt">The
WowTable can do data validation when saving new rows or updating
existing rows. To do this an async function needs to be passed to the
</font><font size="2" style="font-size: 10pt"><b>dataValidation</b></font><font size="2" style="font-size: 10pt">
property of the WowTable (:dataValidation =&rdquo;validateFunction&rdquo;).
The function needs to have one input parameter which will be an array
of data to be added or updated (same format as </font><font size="2" style="font-size: 10pt"><b>rowData</b></font><font size="2" style="font-size: 10pt">).
The function needs to either return a </font><font size="2" style="font-size: 10pt"><b>true</b></font><font size="2" style="font-size: 10pt">
if validation passes, or an error message </font><font size="2" style="font-size: 10pt"><b>string</b></font><font size="2" style="font-size: 10pt">
if validation fails. When the type returned is a string it signifies
that validation failed and the string will be displayed to the user
in a modal dialog. </font><font size="2" style="font-size: 10pt"><b>Note</b></font><font size="2" style="font-size: 10pt">:
When importing an excel spreadsheet, its data will be passed to the
dataValidation function for validation.</font></p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><font size="4" style="font-size: 14pt"><h2>WowTable
Functions and Data Properties</h2></font></p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><font size="2" style="font-size: 10pt">The
following are some of the functions that can be access and used by
referencing the WowTable from withing the Vue page that is using it.
These functions can be used when wanting to work directly with the
Tabulator grid or to provide additional functionality that is not
currently a part of the WowTable (the </font><font size="2" style="font-size: 10pt"><b>table</b></font><font size="2" style="font-size: 10pt">
data property of the WowTable provides full access to the Tabulator
grid).</font></p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><font size="2" style="font-size: 10pt"><h3><u>Functions</u></h3></font></p>
<table cellpadding="7" cellspacing="0">

	<tr valign="top">
		<td width="123" bgcolor="#d9d9d9" style="background: #d9d9d9" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt"><h3><u>Name</u></h3></font></font></p>
		</td>
		<td width="370" bgcolor="#d9d9d9" style="background: #d9d9d9" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt"><h3><u>Description</u></h3></font></font></p>
		</td>
		<td width="200" bgcolor="#d9d9d9" style="background: #d9d9d9" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt"><h3><u>Input/Return
			Values</u></h3></font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="123" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">setTableColumns</font></font></p>
		</td>
		<td width="370" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">This
			async function is used to setup the columns in the table. If the
			<b>columnDataApi</b> property is set to a URL it will be called
			and the table column info will be retrieved and set in the table.
			If the <b>columnData</b> property is set, the array of column
			descriptions in this property will be loaded into the table.</font></font></p>
		</td>
		<td width="183" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">Input:
			NA</font></font></p>
			<p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in"><br/>

			</p>
			<p align="left" style="orphans: 2; widows: 2"><font face="Calibri, serif"><font size="2" style="font-size: 10pt">Output:
			NA</font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="123" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">setTableData</font></font></p>
		</td>
		<td width="370" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">This
			async function is used to load data into the table. If the
			<b>rowDataApi</b> is set to a URL it will be called and the row
			data will be retrieved and loaded into the table. If the <b>rowData</b>
			property is set, the array of row data in this property will be
			loaded into the table. </font></font>
			</p>
			<p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in"><br/>

			</p>
			<p align="left" style="orphans: 2; widows: 2"><font face="Calibri, serif"><font size="2" style="font-size: 10pt">The
			function contains one optional input parameter, <b>refreshData</b>.
			When this is set to true, the data in the grid will be refreshed
			and not reloaded (position, viewed page, etc. will not reset),
			otherwise the grid will be fully reloaded and the position set
			back to row 1 of page 1. This value defaults to false.</font></font></p>
		</td>
		<td width="183" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">Input:
			refreshData (Boolean) </font></font>
			</p>
			<p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in"><br/>

			</p>
			<p align="left" style="orphans: 2; widows: 2"><font face="Calibri, serif"><font size="2" style="font-size: 10pt">Output:
			NA</font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="123" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">saveUpdatedData</font></font></p>
		</td>
		<td width="370" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">This
			async function is used to save the array of updated data stored in
			the <b>editedData</b> property. When called the URL set in the
			<b>updateDataApi</b> property will be called and passed the array
			of data to be updated. If the saving of the data was successful
			this function will return a true.</font></font></p>
		</td>
		<td width="183" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">Input:
			NA</font></font></p>
			<p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in"><br/>

			</p>
			<p align="left" style="orphans: 2; widows: 2"><font face="Calibri, serif"><font size="2" style="font-size: 10pt">Output:
			Boolean</font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="123" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">saveNewData</font></font></p>
		</td>
		<td width="370" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">This
			async function is used to save an array of table row data. The
			array of data is passed into the function and the URL set in the
			<b>addDataApi</b> property will be called and passed the data to
			be saved.</font></font></p>
			<p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in"><br/>

			</p>
			<p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in"><font face="Calibri, serif"><font size="2" style="font-size: 10pt">The
			function contains two parameters, one required and one optional.
			The required parameter <b>data</b> must be supplied and is an
			array of row data to be saved (same format as data stored in the
			<b>editedData</b> and <b>rowData</b> properties). The second
			optional parameter <b>reloadTable</b> is used to instruct the
			table to reload its row data upon successfully saving the data.
			This basically instructs the function to call <b>setTableData</b>
			with no parameters. This parameter defaults to false.</font></font></p>
			<p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in"><br/>

			</p>
			<p align="left" style="orphans: 2; widows: 2"><font face="Calibri, serif"><font size="2" style="font-size: 10pt">If
			the function call is successful this function will return the
			response data from the call made to the API, otherwise it will
			return a null. Normally the response will be an array of object
			id&rsquo;s assigned to each new item when it is created in the
			database.</font></font></p>
		</td>
		<td width="183" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">Input:
			data (array of row data)</font></font></p>
			<p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in">
			   <font face="Calibri, serif"><font size="2" style="font-size: 10pt">reloadTable
			(Boolean)</font></font></p>
			<p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in"><br/>

			</p>
			<p align="left" style="orphans: 2; widows: 2"><font face="Calibri, serif"><font size="2" style="font-size: 10pt">Output:
			API response data (generally array of object Ids)</font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="123" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">deleteData</font></font></p>
		</td>
		<td width="370" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">This
			async function is used to delete an array of table row data. The
			array of data is passed into the function and the URL set in the
			<b>deleteDataApi</b> property will be called and passed the data
			to be deleted.</font></font></p>
			<p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in"><br/>

			</p>
			<p align="left" style="orphans: 2; widows: 2"><font face="Calibri, serif"><font size="2" style="font-size: 10pt">The
			function contains two parameters, one required and one optional.
			The required parameter <b>data</b> must be supplied and is an
			array of row data to be deleted (same format as data stored in the
			<b>editedData</b> and <b>rowData</b> properties). The second
			optional parameter <b>reloadTable</b> is used to instruct the
			table to reload its row data upon successfully deleting the data.
			This basically instructs the function to call <b>setTableData</b>
			with no parameters. This parameter defaults to false. If the
			deleting of the data was successful this function will return a
			true.</font></font></p>
		</td>
		<td width="183" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">Input:
			data (array of row data)</font></font></p>
			<p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in">
			   <font face="Calibri, serif"><font size="2" style="font-size: 10pt">reloadTable
			(Boolean)</font></font></p>
			<p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in"><br/>

			</p>
			<p align="left" style="orphans: 2; widows: 2"><font face="Calibri, serif"><font size="2" style="font-size: 10pt">Output:
			Boolean</font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="123" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">exportExcel</font></font></p>
		</td>
		<td width="370" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">This
			function instructs the table to export its data as an Excel
			spreadsheet. The function has one optional parameter <b>filename</b>
			which is used to designate the name of the exported spreadsheet
			file. The file name is the name minus the extension, as all
			exports will have the extension .xlsx. This parameter defaults to
			&ldquo;data&rdquo;.</font></font></p>
		</td>
		<td width="183" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">Input:
			File Name (string)</font></font></p>
			<p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in"><br/>

			</p>
			<p align="left" style="orphans: 2; widows: 2"><font face="Calibri, serif"><font size="2" style="font-size: 10pt">Output:
			NA</font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="123" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">importExcel</font></font></p>
		</td>
		<td width="370" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">This
			function is used to import, parse, and save the data contained
			within an Excel spreadsheet. This function has one input parameter
			<b>file</b> which is the file name and path of the spreadsheet
			file to be imported. </font></font>
			</p>
			<p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in"><br/>

			</p>
			<p align="left" style="orphans: 2; widows: 2"><font face="Calibri, serif"><font size="2" style="font-size: 10pt">When
			importing a spreadsheet it will first be validated against the
			array of field names set in the <b>importExcelValidation</b>
			property. The data imported from the spreadsheet is saved to the
			<b>editedData</b> property and the then the <b>saveUpdatedData</b>
			function is called along with the <b>setTableData</b> function. If
			the import was successful a message stating such will be displayed
			on the screen, otherwise an error message will be displayed.</font></font></p>
		</td>
		<td width="183" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">Input:
			File (string)</font></font></p>
			<p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in"><br/>

			</p>
			<p align="left" style="orphans: 2; widows: 2"><font face="Calibri, serif"><font size="2" style="font-size: 10pt">Output:
			NA</font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="123" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">setTableFilters</font></font></p>
		</td>
		<td width="370" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">This
			function is used to set the filters on the table. The function has
			one parameter <b>filters</b> which is an array of Tabulator
			filters to be applied to the table.</font></font></p>
		</td>
		<td width="183" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">Input:
			Filters (array of filters)</font></font></p>
			<p align="left" style="orphans: 2; widows: 2; margin-bottom: 0in"><br/>

			</p>
			<p align="left" style="orphans: 2; widows: 2"><font face="Calibri, serif"><font size="2" style="font-size: 10pt">Output:
			NA</font></font></p>
		</td>
	</tr>
</table>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><font size="2" style="font-size: 10pt"><h3><u>Data
Properties</u></h3></font></p>
<table cellpadding="7" cellspacing="0">

	<tr valign="top">
		<td width="138" bgcolor="#d9d9d9" style="background: #d9d9d9" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt"><h3><u>Name</u></h3></font></font></p>
		</td>
		<td width="359" bgcolor="#d9d9d9" style="background: #d9d9d9" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt"><h3><u>Description</u></h3></font></font></p>
		</td>
		<td width="160" bgcolor="#d9d9d9" style="background: #d9d9d9" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt"><h3><u>Data
			Type</u></h3></font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="138" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">table</font></font></p>
		</td>
		<td width="359" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">This
			is a reference to the Tabulator grid used in the WowTable. This
			provides full access to the grid so that any functionality of the
			Tabulator grid can be accessed even if the WowTable wrapper
			doesn&rsquo;t yet provide the needed functionality.</font></font></p>
		</td>
		<td width="178" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">Tabulator
			grid reference</font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="138" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">editedData</font></font></p>
		</td>
		<td width="359" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">This
			is an array that contains the data in the table that was edited.
			This is an array of rows in the same format as the data passed
			into the table and loaded into the grid. This data is used by the
			<b>saveUpdatedData</b> function when saving update data as well as
			it is what is populated when importing an Excel spreadsheet. </font></font>
			</p>
		</td>
		<td width="178" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">Array
			of table row objects</font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="138" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">showOverideWaitSpinner</font></font></p>
		</td>
		<td width="359" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">This
			property is used to show or hide the wait spinner that is
			displayed on the screen. When set to true, the wait spinner will
			be shown. Note that the user will be unable to interact with the
			page when the wait spinner is being shown. This property overrides
			the normal showing of the wait spinner on the table and forces it
			to remain visible when set to true. When set to false, the wait
			spinner will behave normally and show/hide when appropriate. </font></font>
			</p>
		</td>
		<td width="178" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">True
			or False</font></font></p>
		</td>
	</tr>
</table>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><font size="4" style="font-size: 14pt"><h2>WowTable
Events</h2></font></p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><font size="2" style="font-size: 10pt">The
following are the events emitted by the table which can be subscribed
to. These events are subscribed to in the usual manner for Vue
components (e.g. @some-event =&rdquo;someFunction&rdquo;).</font></p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<table cellpadding="7" cellspacing="0">

	<tr valign="top">
		<td width="123" bgcolor="#d9d9d9" style="background: #d9d9d9" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt"><h3><u>Name</u></h3></font></font></p>
		</td>
		<td width="370" bgcolor="#d9d9d9" style="background: #d9d9d9" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt"><h3><u>Description</u></h3></font></font></p>
		</td>
		<td width="160" bgcolor="#d9d9d9" style="background: #d9d9d9" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt"><h3><u>Data
			Sent</u></h3></font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="123" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">add-new-item</font></font></p>
		</td>
		<td width="370" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">This
			event is emitted when the <b>Add New</b> button is clicked and the
			 <b>doAddNewInTable</b> option is set to false. The purpose of
			this event is so a custom new item input form/dialog can be shown
			to capture the input of a new item rather then it being directly
			added in the table.</font></font></p>
		</td>
		<td width="183" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">NA</font></font></p>
		</td>
	</tr>
	<tr valign="top">
		<td width="123" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">edit-row</font></font></p>
		</td>
		<td width="370" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">This
			event is emitted when the <b>Edit</b> button on a row is clicked
			(edit is only shown when the <b>doSingleRowEditing</b> option is
			set to true). The event will return the row data in JSON format
			for the row in which edit was clicked. </font></font>
			</p>
		</td>
		<td width="183" style="border: 1px solid #000000; padding: 0in 0.08in"><p align="left" style="orphans: 2; widows: 2">
			<font face="Calibri, serif"><font size="2" style="font-size: 10pt">JSON
			formatted row data</font></font></p>
		</td>
	</tr>
</table>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><font size="4" style="font-size: 14pt"><h2>Notes
on API Design</h2></b></u></font></p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><font size="2" style="font-size: 10pt">When
developing API&rsquo;s that supply data to the table and accept data
from the table, the following describes the expected data formats (in
and out) and what, if any, responses are expected. One thing you will
notice is that all of the API&rsquo;s are expected to return or
accept arrays of data. The reason for this is that at some point the
table may be updated to support bulk adding or deleting of items so
it has been designed with that thought in mind (spreadsheet imports
already support bulk adding and editing).</font></p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><font size="2" style="font-size: 10pt"><b>Column
Data API</b></font><font size="2" style="font-size: 10pt">: The API
should return a JSON array of column definitions for the table.
Column definition format can be found in the Tabulator documentation.
The primary use of this API is for columns that need to be
dynamically generated on the server and cannot be predefined by
setting the </font><font size="2" style="font-size: 10pt"><b>columnData</b></font><font size="2" style="font-size: 10pt">
option.</font></p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><font size="2" style="font-size: 10pt"><b>Row
Data API</b></font><font size="2" style="font-size: 10pt">: The API
should return a JSON array of row data to be loaded into the table.
Each record in the array should conform to the format of the columns
that have been setup in the table. The table will map the field name
of each item in the record to the column with the same field name.</font></p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><font size="2" style="font-size: 10pt"><b>Update
Data API</b></font><font size="2" style="font-size: 10pt">: The API
should be designed in a way that it takes in an array of updated
items (rows). Regardless if there is one or many items, the WowTable
will always be supplying this as an array. No return data is expected
from this API call. This API is what will be called when importing a
spreadsheet and should support adding and updating items if new items
can be added via the spreadsheet. If an error occurs and a specific
error message should be communicated back to the user, a status code
of </font><font size="2" style="font-size: 10pt"><b>555</b></font><font size="2" style="font-size: 10pt">
should be returned along with the message as a string (HTML
formatting of the string is supported).</font></p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><font size="2" style="font-size: 10pt"><b>Add
Data API</b></font><font size="2" style="font-size: 10pt">: This API
is called when a new item is added to the table. Regardless if there
is one or many items to be added, it will always be sent as an array
of items. When the API is called by adding a new row to the table, it
will expect a response back from the API which will be an array of
IDs (or whatever is the primary key for the item in the table). When
adding a new item via the table it will always only use the first
item returned in the array (e.g. [&ldquo;ID1&rdquo;, &ldquo;ID2&rdquo;,
&hellip;]) as the table only supports adding one item at a time via
the table. If no array is returned from the API call, the table data
will be reloaded so that the new items primary key field (usually a
hidden column) will be populated. If an error occurs and a specific
error message should be communicated back to the user, a status code
of </font><font size="2" style="font-size: 10pt"><b>555</b></font><font size="2" style="font-size: 10pt">
should be returned along with the message as a string (HTML
formatting of the string is supported).</font></p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><br/>

</p>
<p style="line-height: 108%; margin-bottom: 0in"><font size="2" style="font-size: 10pt"><b>Delete
Data API</b></font><font size="2" style="font-size: 10pt">: The API
should be designed to take in an array of items to be deleted. If the
deletion is successful it should return a status of </font><font size="2" style="font-size: 10pt"><b>200</b></font><font size="2" style="font-size: 10pt">
with no data. If an error occurs and a specific error message should
be communicated back to the user, a status code of </font><font size="2" style="font-size: 10pt"><b>555</b></font><font size="2" style="font-size: 10pt">
should be returned along with the message as a string (HTML
formatting of the string is supported). At the moment the table is
only designed to allow the deletion of one item at a time. </font>
</p>