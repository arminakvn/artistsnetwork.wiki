### Database
Using [mongoDB] (http://www.mongodb.org) with the following schema to store the data for the development:

```
 db: artistdb
-- collections: 
-------- bios (for development samplebios)
-------- artists (for development sampleartists) 
-------- armorynode
-------- armoryedge
-------- orgnode
-------- orgedge
-------- locnode
-------- locedge
```

Adding/importing data to from cvs:
```
mongoimport --db <database name> --collection <collection name> --type csv --headerline <csv path/file>
```
Using mongodb driver [mongoose] (http://mongoosejs.com) for connecting the the database and serving json with [Express] (http://expressjs.com)-- server file [here](../blob/master/server.coffee).
mongoose requires to have schema for the data defined same as the mongodb database's, for example:
```
BiosSchema = new Schema({
  _id: Schema.Types.ObjectId
  Name: String
  FirstParagraph: String
}, collection: 'bios')
```
Note that bios is the existing collection on mongo database. Express `get/` functions are used to serve data to the application.

__Currently__ get the data as json for d3 with the following api/ajax calls:
```
http://localhost:3001/bios
http://localhost:3001/artists
http://localhost:3001/armorynodes
http://localhost:3001/armoryedges
http://localhost:3001/artistsbytype/:t
```