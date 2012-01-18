CFEclipse has dictionaries for:

  * Adobe ColdFusion versions 5, MX 6.1, MX 7.01, 8 & 9 
  * Railo 1 and 3 
  * BlueDragon 6.2.1 and 7.0 
  * HTML
  * Javascript 
  * SQL Keywords (in sqlkeywords.txt) 

The dictionary project is currently hosted at [http://github.com/denuno/cfml.
dictionary](http://github.com/denuno/cfml.dictionary)

Take a look at at [http://github.com/denuno/cfml.parsing](http://github.com/denuno/cfml.parsing),
in the cfml.parsing.cfmentat.tag.CFMLTags class for an example of it's current
use.

To select a specific language dictionary for your project:

  * Add the CFEclipse nature to the project by right clicking on the project name and selecting "Add/Remove CFE Nature" 
  * Bring up the properties for the project by right clicking on the project name and select "CFEclipse Properties" from the left hand list of properties. 
  * Select your ColdFusion Language Version from the list and then click on OK or Apply. 

The HTML, Javascript and SQL Keywords dictionaries are automatically applied
to your project.

You can also create your own user defined dictionaries.

**NOTE**
    
    The ColdFusion 9 dictionary may currently only be available in the preview and dev versions of cfeclipse (1.4.x)
    
