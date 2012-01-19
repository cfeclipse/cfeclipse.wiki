# CFML Basic Tools Menu

The CFML Basic Tools Menu Tab provides quick access to basic ColdFusion Tasks.

**The following tasks operations tools may be found within this tab:**

![CFEclipse Basic Tab](images/toolbar_cfml-basic.gif)

  * Server Variables Tool
  * CFQuery Tool
  * CFOutput Tool
  * CFInsert Tool
  * CFUpdate Tool
  * CFTable Tool
  * CFInclude Tool
  * CFLocation Tool
  * CFSet Tool
  * CFParam Tool
  * CFDump Tool
  * CFComment Tool
  * Surround with Hash Signs Tool

Each Tool is explained in greater detail below.

<h3 id="server-variables-tool">Server Variables Tool</h3>

TODO: write about Server Variables Tool

### CFQuery Tool

The CFQuery Tool provides a dialogue in which you may construct a query to be
inserted into your document.

![CFQuery Tool](images/toolbar_cfml-basic_query.gif)

The sections listed below provide a basic description of the <cfquery> tag, but 
more in-depth information on the <cfquery> tag may be found at 
[Livedocs](http://livedocs.macromedia.com/coldfusion/7/htmldocs/00000316.htm#1102316) or [CFQuickdocs](http://www.cfquickdocs.com/?getDoc=cfquery).

Once clicked, the CFQuery Tool dialogue opens, providing three tabs for use in 
query development plus a help tab which provides basic dialogue help. 
The available tabs are:

  * General
  * Connecton
  * Persistent Queries
  * Help

#### The General Tab

![General Tab](images/toolbar_cfml-basic_query_general.gif)

The General Tab provides a series of text fields which allow the input of the
following query attributes:

**Name** (required)

> Enter the name of your query.

**Datasource** (required unless dbtype=query)

> Enter the database DSN as configured in the ColdFusion Administrator or DSN
variable.

**Username** (optional)

> Enter the user name needed to access your datasource.

**Password** (optional)

> Enter the password needed to access your datasource.

#### The Connection Tab

![Connection Tab](images/toolbar_cfml-basic_query_connection.gif)

The Connection Tab provides a series of text fields which allow the input of
the following query connection attributes:

**Maxrows** (optional - default=All(-1))

> Enter the maximum number of rows to return.

**Timeout** (optional)

> Enter the duration, in seconds, that the query may execute before returning
and error.

**Blockfactor** (optional - default=(1))

> Enter the maximum number of rows to get for each loop through datasource.

**Debug** (optional)

> Choose True (yes) or False (no) from the select menu to override ColdFusion
Administrator settings.

**Dbtype** (optional)

> Enter a value which specifies a result of a query as input.

#### The Persistent Queries Tab

![Persistent Queries Tab](images/toolbar_cfml-basic_query_persistent.gif)

The Persistent Queries attributs allows query caching options to be defined:

**Cachedafter** (optional)

> Enter a date value (i.e. Month dd, yyyy or m-dd-yy) that the query should be
cached following.

**Cachedwithin** (optional)

> Enter a time value using CreateTimeSpan(d,h,m,s) to specify that the query
should be cached within this time span.

#### The Help Tab

![Help Tab](images/toolbar_cfml-basic_query_help.gif)

The Help Tab provides dialogue-specific help information:



### CFOutput Tool

The CFOutput Tool provides a dialogue in which you may construct a `<cfoutput>`
tag to be inserted into your document.

![CFOutput Tool](images/toolbar_cfml-basic_output.gif)

> The sections listed below provide a basic description of the `<cfoutput>` tag.

In-depth information on the `<cfoutput>` tag may be found in the following
resources:

[Livedocs](http://livedocs.macromedia.com/coldfusion/7/htmldocs/00000309.htm#1101659)

[CFQuickdocs](http://www.cfquickdocs.com/?getDoc=cfoutput)

Once clicked, the CFOutput Tool dialogue opens.

![CFOutput Dialogue](images/toolbar_cfml-basic_output_general.gif)

The CFoutput dialogue provides one tab for use in constructing a `<cfoutput>`
tag plus a help tab which provides basic dialogue help.

The available tabs include the following:

  * General
  * Help

#### The General Tab

![General Tab](images/toolbar_cfml-basic_output_general.gif)

The General Tab provides a series of text fields which allow the input of the
following `<cfoutput>` tag attributes:

**Query** (optional)

> Enter the name of your cfquery.

**Group** (optional)

> Enter the query column for which records should be grouped.

**Startrow** (optional - default=(1))

> Enter the row for which output should begin.

**Maxrows** (optional - default=display all rows)

> Enter the maximum number of rows for display.

**Groupcasesensitive** (optional - default=True(yes))

> Choose True (yes) or False (no) from the select menu to control row grouping
by case.

#### The Help Tab

![Help Tab](images/toolbar_cfml-basic_output_help.gif)

The Help Tab provides dialogue-specific help information:

### CFInsert Tool

The CFInsert Tool provides a dialogue in which you may construct a `<cfinsert>`
tag to be inserted into your document.

![CFInsert Tool](images/toolbar_cfml-basic_insert.gif)

> The sections listed below provide a basic description of the `<cfinsert>` tag.

In-depth information on the `<cfinsert>` tag may be found in the following
resources:

[Livedocs](http://livedocs.macromedia.com/coldfusion/7/htmldocs/00000280.htm#1100472)

[CFQuickdocs](http://www.cfquickdocs.com/?getDoc=cfinsert)

Once clicked, the CFInsert Tool dialogue opens.

![CFInsert Dialogue](images/toolbar_cfml-basic_insert_general.gif)

The CFInsert dialogue provides one tab for use in constructing a `<cfinsert>`
tag plus a help tab which provides basic dialogue help.

The available tabs include the following:

  * General
  * Help

#### The General Tab

![General Tab](images/toolbar_cfml-basic_insert_general.gif)

The General Tab provides a series of text fields which allow the input of the
following `<cfinsert>` tag attributes:

**Datasource** (required)

> Enter the database DSN as configured in the ColdFusion Administrator or DSN
variable.

**Username** (optional)

> Enter the user name needed to access your datasource.

**Password** (optional)

> Enter the password needed to access your datasource.

**Tablename** (required)

> Enter the table name to insert data.

**Tableowner** (optional)

> Enter the table owner if datasource supports table ownership.

**Tablequalifier** (optional)

> Enter the table qualifier if datasource supports table qualifier.

#### The Help Tab

![Help Tab](images/toolbar_cfml-basic_insert_help.gif)

The Help Tab provides dialogue-specific help information:

### CFUpdate Tool

The CFUpdate Tool provides a dialogue in which you may construct a `<cfupdate>`
tag to be inserted into your document.

![CFUpdate Tool](images/toolbar_cfml-basic_update.gif)

> The sections listed below provide a basic description of the `<cfupdate>` tag.

In-depth information on the `<cfinsert>` tag may be found in the following
resources:

[Livedocs](http://livedocs.macromedia.com/coldfusion/7/htmldocs/00000350.htm#1104662)

[CFQuickdocs](http://www.cfquickdocs.com/?getDoc=cfupdate)

Once clicked, the CFUpdate Tool dialogue opens.

![CFUpdate Dialogue](images/toolbar_cfml-basic_update_general.gif)

The CFUpdate dialogue provides one tab for use in constructing a `<cfupdate>`
tag plus a help tab which provides basic dialogue help.

The available tabs include the following:

  * General
  * Help

#### The General Tab

![General Tab](images/toolbar_cfml-basic_update_general.gif)

The General Tab provides a series of text fields which allow the input of the
following `<cfupdate>` tag attributes:

**Datasource** (required)

> Enter the database DSN as configured in the ColdFusion Administrator or DSN
variable.

**Username** (optional)

> Enter the user name needed to access your datasource.

**Password** (optional)

> Enter the password needed to access your datasource.

**Tablename** (required)

> Enter the table name to update data.

**Tableowner** (optional)

> Enter the table owner if datasource supports table ownership.

**Tablequalifier** (optional)

> Enter the table qualifier if datasource supports table qualifier.

#### The Help Tab

![Help Tab](images/toolbar_cfml-basic_update_help.gif)

The Help Tab provides dialogue-specific help information:

### CFTable Tool

The CFTable Tool provides a dialogue in which you may construct a `<cftable>`
tag to be inserted into your document.

![CFTable Tool](images/toolbar_cfml-basic_table.gif)

> The sections listed below provide a basic description of the `<cftable>` tag.

In-depth information on the `<cftable>` tag may be found in the following
resources:

[Livedocs](http://livedocs.macromedia.com/coldfusion/7/htmldocs/00000340.htm#11038852)

[CFQuickdocs](http://www.cfquickdocs.com/?getDoc=cftable)

Once clicked, the CFTable Tool dialogue opens.

![CFTable Dialogue](images/toolbar_cfml-basic_table_general.gif)

The CFTable dialogue provides one tab for use in constructing a `<cftable>` tag
plus a help tab which provides basic dialogue help.

The available tabs include the following:

  * General
  * Help

#### The General Tab

![General Tab](images/toolbar_cfml-basic_table_general.gif)

The General Tab provides a series of text fields which allow the input of the
following `<cftable>` tag attributes:

**Query** (required)

> Enter the name of the cfquery.

**Colspacing** (optional default=(2))

> Enter the number of spaces between columns.

**Maxrows** (optional)

> Enter the maximum number of rows to display.

**Startrow** (optional - default=(1))

> Enter the query row to populate first table row.

**Headerlines** (optional - default=(2))

> Enter the number of lines for table header.

**Colheaders** (optional)

> Use to display column heads - requires `<cfcol>` tag header attribute
definition.

**Htmltable** (optional)

> Use to render HTML table.

**Border** (optional)

> Use to display table border - requires HTML table attribute.

#### The Help Tab

![Help Tab](images/toolbar_cfml-basic_table_help.gif)

The Help Tab provides dialogue-specific help information:

### CFInclude Tool

The CFInclude Tool provides a dialogue in which you may construct a
<cfinclude> tag to be inserted into your document.

![CFInclude Tool](images/toolbar_cfml-basic_include.gif)

> The sections listed below provide a basic description of the `<cfinclude>`
tag.

In-depth information on the `<cfinclude>` tag may be found in the following
resources:

[Livedocs](http://livedocs.macromedia.com/coldfusion/7/htmldocs/00000277.htm#1100248)

[CFQuickdocs](http://www.cfquickdocs.com/?getDoc=cfinclude)

Once clicked, the CFInclude Tool dialogue opens.

![CFInclude Dialogue](images/toolbar_cfml-basic_include_general.gif)

The CFInclude dialogue provides one tab for use in constructing a `<cfinclude>`
tag plus a help tab which provides basic dialogue help.

The available tabs include the following:

  * General
  * Help

#### The General Tab

![General Tab](images/toolbar_cfml-basic_include_general.gif)

The General Tab provides a single text field which allows the input of the
following `<cfinclude>` tag attributes:

**Template** (required)

> Enter the logical path to the template to include.

#### The Help Tab

![Help Tab](images/toolbar_cfml-basic_include_help.gif)

The Help Tab provides dialogue-specific help information:

### CFLocation Tool

The CFLocation Tool provides a dialogue in which you may construct a
<cflocation> tag to be inserted into your document.

![CFLocation Tool](images/toolbar_cfml-basic_location.gif)

> The sections listed below provide a basic description of the `<cflocation>`
tag.

In-depth information on the `<cflocation>` tag may be found in the following
resources:

[Livedocs](http://livedocs.macromedia.com/coldfusion/7/htmldocs/00000284.htm#1100753)

[CFQuickdocs](http://www.cfquickdocs.com/?getDoc=cflocation)

Once clicked, the CFLocation Tool dialogue opens.

![CFLocation Dialogue](images/toolbar_cfml-basic_location_general.gif)

The CFLocation dialogue provides one tab for use in constructing a
`<cflocation>` tag plus a help tab which provides basic dialogue help.

The available tabs include the following:

  * General
  * Help

#### The General Tab

![General Tab](images/toolbar_cfml-basic_location_general.gif)

The General Tab provides a series of text field which allow the input of the
following `<cflocation>` tag attributes:

**URL** (required)

> Enter the URL of HTML or CFML template.

**Addtoken** (optional)

> Choose True (yes) or False (no) - true appends client token to URL. Requires
clientManagement to be enabled.

#### The Help Tab

![Help Tab](images/toolbar_cfml-basic_location_help.gif)

The Help Tab provides dialogue-specific help information:

### CFSet Tool

The CFSet Tool automatically creates a `<cfset>` tag to be inserted into your
document.

![CFSet Tool](images/toolbar_cfml-basic_set.gif)

> The sections listed below provide a basic description of the `<cfset>` tag.

In-depth information on the `<cfset>` tag may be found in the following
resources:

[Livedocs](http://livedocs.macromedia.com/coldfusion/6.1/htmldocs/tags-pc5.htm#wp1103445)

[CFQuickdocs](http://www.cfquickdocs.com/?getDoc=cfset)

Once clicked, the CFLocation Tool dialogue opens. The dialogue takes no
attributes and simply inserts the `<cfset>` tag into your document.

The `<cfset>` tag accepts the following attributes (manually entered in editor):

  * Var (optional)
  * Variable_name (required)

The CFSet dialogue provides one help tab which provides basic dialogue help.

The available tabs include the following:

  * Help

#### The Help Tab

![Help Tab](images/toolbar_cfml-basic_set_help.gif)

The Help Tab provides dialogue-specific help information:

### CFParam Tool

The CFParam Tool provides a dialogue in which you may construct a `<cfparam>`
tag to be inserted into your document.

![CFParam Tool](images/toolbar_cfml-basic_param.gif)

> The sections listed below provide a basic description of the `<cfparam>` tag.

In-depth information on the `<cfparam>` tag may be found in the following
resources:

[Livedocs](http://livedocs.macromedia.com/coldfusion/6.1/htmldocs/tags-b13.htm#wp1101730)

[CFQuickdocs](http://www.cfquickdocs.com/?getDoc=cfparam)

Once clicked, the CFParam Tool dialogue opens.

![CFParam Dialogue](images/toolbar_cfml-basic_param_general.gif)

The CFParam dialogue provides one tab for use in constructing a `<cfparam>` tag
plus a help tab which provides basic dialogue help.

The available tabs include the following:

  * General
  * Help

#### The General Tab

![General Tab](images/toolbar_cfml-basic_param_general.gif)

The General Tab provides a series of text field which allow the input of the
following `<cfparam>` tag attributes:

**Name** (required)

> Enter the name or parameter.

**Default** (optional)

> Enter value to set if parameter does not exist.

**Type** (Optional default=(any))

> Choose the appropriate type from the select list.

#### The Help Tab

![Help Tab](images/toolbar_cfml-basic_param_help.gif)

The Help Tab provides dialogue-specific help information:

### CFDump Tool

The CFDump Tool provides a dialogue in which you may construct a `<cfdump>` tag
to be inserted into your document.

![CFDump Tool](images/toolbar_cfml-basic_dump.gif)

> The sections listed below provide a basic description of the `<cfdump>` tag.

In-depth information on the `<cfdump>` tag may be found in the following
resources:

[Livedocs](http://livedocs.macromedia.com/coldfusion/6.1/htmldocs/tags-p21.htm#wp1734655)

[CFQuickdocs](http://www.cfquickdocs.com/?getDoc=cfdump)

Once clicked, the CFDump Tool dialogue opens.

![CFDump Dialogue](images/toolbar_cfml-basic_dump_general.gif)

The CFDump dialogue provides one tab for use in constructing a `<cfdump>` tag
plus a help tab which provides basic dialogue help.

The available tabs include the following:

  * General
  * Help

#### The General Tab

![General Tab](images/toolbar_cfml-basic_dump_general.gif)

The General Tab provides a series of text field which allow the input of the
following `<cfdump>` tag attributes:

**Var** (required)

> Enter the name of variable to dump.

**Label** (optional)

> Enter a string to be displayed as dump header.

**Expand** (optional default=True(yes))

> Choose True (yes) or False (no) from select list. Yes dumps expanded view,
No dumps contracted view.

#### The Help Tab

![Help Tab](images/toolbar_cfml-basic_dump_help.gif)

The Help Tab provides dialogue-specific help information:

### CFComment Tool

The Comment Tool automatically inserts a CFML comment into a domcument.
Selected items will automatically be wrapped in comments.

![CFML Comment Tool](images/toolbar_cfml-basic_comment.gif)

> The sections listed below provide a basic description of CFML comments.

In-depth information on CFML comments may be found in the following resources:

[Livedocs](http://livedocs.macromedia.com/coldfusion/6.1/htmldocs/elemen25.htm#wp2736104)

There is no comment dialogue, the tool simply inserts the comment into your document.

### Surround with Hash Signs Tool

The Surround with Hash Sighns Tool automatically inserts a pair of hash signs
into a domcument. Selected items will automatically be wrapped in hash signs.

![CFML Hash Tool](images/toolbar_cfml-basic_hash.gif)

> The sections listed below provide a basic description of CFML Hash signs.

In-depth information on Hash signs may be found in the following resources:

[Livedocs](http://livedocs.macromedia.com/coldfusion/6.1/htmldocs/elemen26.htm#wp2765417)

There is no Hash sign dialogue, the tool simply inserts the Hash signs into
your document.

Return to [[Toolbar View]].