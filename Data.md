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
Using mongodb driver [mongoose] (http://mongoosejs.com) for connecting the the database and serving json with [Express] (http://expressjs.com).

Express [defined here](../blob/master/server.coffee) `get/` functions are used to serve data to the application. 