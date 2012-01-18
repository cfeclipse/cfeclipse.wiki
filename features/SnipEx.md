
SnipEx is an XML-based service that allows CFEclipse users to
subscribe to snippet servers as well as submitting their own snippets to
SnipEx servers. You can install a SnipEx
server on your local network for easy sharing of Snippets.

## Setting Up A SnipEx Server

  * Instructions for [[Setting Up A SnipEx Server]]

## Public SnipEx Servers

  * CFSnippets: [http://cfsnippets.org/](http://cfsnippets.org/) (registration req'd to upload) 
  * CFLib: [http://www.cflib.org/snipex/snipex.cfc](http://www.cflib.org/snipex/snipex.cfc)
  * Todd Sharp's CFSnippets SnipEx Server: [http://www.cfsnippets.org/model/snippets/snipEx/snipEx.cfc](http://www.cfsnippets.org/model/snippets/snipEx/snipEx.cfc)

## Adding A New SnipEx Server In CFEclipse

  * Available in: CFEclipse 1.3.1.5+ 
  * Open the Snip Tree View (Window > Show View > Snip Tree View) 
  * Select the dropdown menu and select "Edit SnipEx Servers" 
![SnipEx](images/snipex1.gif)

  * Enter the URL(s) of the servers you would like to add 
![SnipEx](images/snipex2.gif)

  * Restart CFEclipse 
![SnipEx](images/snipex3.gif)

  * You should now be able to browse your server(s) within the Snip Tree View 

## Troubleshooting

### Clearing your SnipEx Cache

(From Ray Camden [blog
post](http://www.coldfusionjedi.com/index.cfm/2007/7/16/Clearing-your-SnipEx-
Cache--and-CFLib-SnipEx-Update))

  1. Change to your Eclipse workspace. Mine was at /Users/ray/Documents/workspace 
  2. Change to .metadata/.plugins/org.cfeclipse.cfml/snipex 
  3. Delete all XML files 
  4. Restart Eclipse 

