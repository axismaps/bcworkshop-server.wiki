There are 3 steps to creating a functional API endpoint on the server:
1. Write ExpressJS call
2. Write function with SQL query
3. Set the output

**NOTE:** This process requires knowledge of Javascript. Particulary, [nodeJS](https://nodejs.org/) and [jQuery](https://jquery.com/).

### 1. ExpressJS  
[ExpressJS](http://expressjs.com/) is a web framework for NodeJS. It creates the scaffolding that is required to setup working API endpoints.  
In the `server.js` file, towards the end, you'll find a series of `app.get` function calls. The first step is adding another function call that is descriptive of what you want the endpoint to accomplish.

`app` - the function call needs to start with this  
`get` vs `post` - if you are adding to the database, use `post`. Otherwise use `get`.  
`[url]` - the next section is the url that doubles as the endpoint. It needs to be preceded by a `/` and needs to have at least one level (e.g. `/download` only has one level - download). The first level can be any word that you wish but you should make it descriptive of what that API endpoint does.  
Colons (`:`) in the url are used to denote a field that is user-specified. So, for example, in the `services/:neighborhood` endpoint, the neighborhood parameter needs to be specified by the user for the endpoint to work. It would be specified like this: `bcworkshop.org/services/128`.  
Question marks (`?`) are used to denote fields that are optional for the user to use. If the request does not have that level in the url, then *all* is assumed.  
`last parameter` - the last parameter is the location of the actual function that forms the SQL query and handles the request to the server as well as handling the server reply. The first part is the name of the file (e.g. either `collect.js` or `retrieve.js`) and the second part is the name of the actual function.

### 2. Write function with query  
Depending on whether you used `retrieve` or `collect` in the last parameter, open up the `retrieve.js` or `collect.js` file.  

    exports.services = function( req, res ) {
	var client = new pg.Client( db.conn );
	client.connect();
	
	var services = [];
	
	var query = client.query( "SELECT organizations.* FROM neighborhoods INNER JOIN organization_lookup ON neighborhoods.id = neighborhood INNER JOIN organizations ON organizations.id = organization WHERE neighborhoods.id = '" + req.params.neighborhood + "'" );
	
	query.on( 'row', function( result ) {
		services.push( result );
	});
	
	query.on( 'end', function() {
		res.send( services );
		client.end();
	})
    }


3. Set output