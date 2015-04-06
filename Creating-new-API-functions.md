There are 3 steps to creating a functional API endpoint on the server:  
1. Write ExpressJS call  
2. Write function with SQL query  
3. Set the output  

**NOTE:** This process requires knowledge of Javascript. Particulary [nodeJS](https://nodejs.org/). [jQuery](https://jquery.com/) knowledge is helpful though not required.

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

This is an example of a function with a SQL query:  
*Note:* all user specified variables are stored in `req.params` under the respective name. So in this case, the endpoint is called with `/services/:neighborhood` and whatever is provided in the neighborhood slot is stored under `req.params.neighborhood`.

    exports.services = function( req, res ) {
	var client = new pg.Client( db.conn ); //create a new variable with the connection details
	client.connect(); //open the connection to the server
	
	var services = [];  //create a new object for the result
	
        //SQL query
	var query = client.query( "SELECT organizations.* FROM neighborhoods INNER JOIN organization_lookup ON neighborhoods.id = neighborhood INNER JOIN organizations ON organizations.id = organization WHERE neighborhoods.id = '" + req.params.neighborhood + "'" );
	
	query.on( 'row', function( result ) { //start to loop through each line of the result (basically through each row of the database table
		services.push( result ); //add the results to the result object created above
	});
	
	query.on( 'end', function() { //once the query is finished...
		res.send( services ); //send the result to the user
		client.end(); //close the database connection
	})
    }

The next example illustrates the process of asking for geographic data and getting the result in a usable form:  
*Note:* `dbgeo` is an [external library](https://github.com/jczaplew/dbgeo) that parses geojson and can return it in several formats.  

    exports.process = function( req, res ) {
	var client = new pg.Client( db.conn );
	client.connect();
	
	var queryString = "SELECT process, ST_AsGeoJSON( geom ) AS geom FROM neighborhoods_collection WHERE process = '" + req.params.neighborhood + "'"; //ST_AsGeoJSON( geom ) is a PostGIS specific SQL query for getting geographic data in a GeoJSON format
	
	client.query( queryString, function( error, result ) {
		dbgeo.parse({ 
		    "data": result.rows,
			"geometryColumn": "geom",
			"outputFormat": "topojson", //outputs as topojson (good for Leaflet), you can specify either geojson or topojson
			"callback": function( error, result ) { //functions to run if either successful or there is an error
				if( error ) {
		    		    console.log( " --- error --- ", error);
				} else {
					res.send( result );
					client.end();
				}
		    }
		});
	});
    }


### 3. Set output  
All the above examples return the data as a string to the user. If it is called through the browser url bar, it is simply output to the screen. If it is called with an AJAX call in Javascript than it can be manipulated that way. If you want to download it, then instead of `res.send( result )` (as in the last example) use the following code:
*Note:* This is set for geojson. Obviously change this to straight json if required.
  
	var file = { "file" : result };
	res.set({ "Content-Disposition" : "attachment; filename=neighborhoods.geojson" }); //specify name here
	res.set({ "Content-type" : "application/vnd.geo+json" });
	res.send( file.file );
	client.end();