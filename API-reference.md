### What's an API?
API stands for *Application Programming Interface*. APIs are a general way to interact with different elements in the computing pipeline, but for this particular case, the API is a way for the user to get data from the server in a structured way. The user inputs a url (or using Javascript, makes an Ajax function call to a url) and the result is all the data on the server that matches the url. 

### General API path notes:
- Everything should start with either `localhost:3000` for development or `bcworkshop.org` for general usage.  
- Slashes should be used literally.  
- Colons (`:`) are used to denote a field that is user specified. For example, don't put in the URL bar `/topojson/:table`, put `/topojson/neighborhoods` (neighborhoods is a table in the database).  
- Question marks (`?`) are used after a field to make it optional. So just putting `/topojson` won't work because the `:table` field is not-optional. Putting `/topojson/neighborhoods` will work as the `:fields?` and `:where?` sections are both optional.  
- If there are two optional fields in a row (for example, the topojson endpoint), and only the second clause is needed, use the asterix (`*`) in the first clause to denote 'get all'. See final example of `topojson` for a use case.

### /topojson/:table/:fields?/:where?  
Returns polygons and associated information for the given database table, or optionally only specified fields, or optionally fields where the given query is true.

Format: TopoJSON

Example: `/topojson/neighborhoods`  
Example returns: *all polygons in the neighborhood table with all their properties*

![Results from topojson](images/topojson-result.png)

Example: `/topojson/neighborhoods/gid,name`  
Example returns: *all polygons in the neighborhood table, but with only the gid and name properties of each*

Example: `/topojson/neighborhoods/gid,name/id=258`  
Example returns: *only the polygon of Pleasant Grove (id=258) and the gid and name properties of Pleasant Grove*

Example: `/topojson/neighborhoods/*/id=258`  
Example returns: *only the polygon of Pleasant Grove (id=258), but with all its properties*

### /names/:fields?/:id?
Returns a list of names and ids in the neighborhoods table.

Format: JSON

Example: `/names`  
Example returns:  
`[{"id":240,"name":"Oak Lawn"},{"id":248,"name":"Parkdale"},...,{"id":344,"name":"White Rock"}]`

### /services/:neighborhood
Returns all organizational information about the neighborhood specified.

Format: JSON

Example: `/services/258`  
Example returns:  
`[{"id":"61","name":"Pleasant Grove Mission Possible","url":"www.pleasantgrovemissionpossible.org -- outdated","contact":null,"email":null,"phone":"214.392.3901","category":null}]`

### /download
Returns the contents of the neighborhoods table as a geojson file for download. It automatically triggers the browser download.

Format: GeoJSON

Example: `/download`

### /process/:neighborhood
Returns all polygons that are crowd-submitted boundaries for the given neighborhood id.

Format: TopoJSON

Example: `/process/258`  
Example returns:  

![Process neighborhood result](images/process-neighborhood.png)

### /latlon/:lat/:lon
Returns information about organizations that are associated with neighborhood polygons that overlap the given lat (latitude) / lon (longitude) point.

Format: JSON

Example: `latlon/32.810230/-96.799658`  
Example returns:  
`[{"id":"65","name":"Cityplace Company\n", "url":"www.cityplace.org", "contact":null,"email":null,"phone":null, "category":null},  
{"id":"110","name":"Turtle Creek Association\n", "url":"www.turtlecreekassociation.org", "contact":null, "email":"info@turtlecreekassociation.org", "phone":"214.526.2800\n", "category":null},  
{"id":"119", "name":"Uptown Dallas, Inc.\n", "url":"www.uptowndallas.net", "contact":"Mary Alice Garrison (Office Manager)", "email":"maryalice@uptowndallas.net", "phone":"469.341.1199", "category":null}]`