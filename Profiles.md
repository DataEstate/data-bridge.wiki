Current Live Version: 0.1.0

Current Dev Version: 0.2.0

# Overview #
Most of the magic of the data bridge is controlled by the sync profile, which takes the format of a JSON file. A sync profile is comprised of three objects:
- **source** - The data source of where the data is being pulled from. 
- **dest** - Destination data source where the data is to be updated/inserted. 
- **logs** (v0.2.0) - This is an optional field, which when defined will define the file paths to write the log. Logs will have the date appended to them like so "-20190601". 

A profile looks something like this:

```json

{
  "source": {
    "type": "MSSQL",
    "connection": {
       "server": "127.0.0.1",
       "port": 1433,
       "database": "TestDB",
       "username": "someuser",
       "password": "somepassword"
    },
    "query": "SELECT * FROM test_table WHERE productCategoryID = 'ACCOMM'"
  },
  "dest": {
    "type":"MONGODB",
    "connection": {
       "server": "127.0.0.1",
       "port": 27017, 
       "database": "TestDBSync"
   },
   "query": {
     "collection": "testCollection",
     "find": {
       "id": "{ID}"
     },
     "update": {
       "$set": {
          "name": "{name}"
       }
     }
   },
   "logs": {
      "process": {
         "path": "filepath"
      },
      "error": {
         "path": "err_filepath"
      }
   }
}
```

Both **source** and **dest** objects have similar structure, and they are made up of three main elements:

* **type** - The data source type. Currently supported ones are: MS-SQL, MongoDB, API for source data; and MS-SQL, MongoDB and CSV for destination. 

Available **type values** are:
- MONGO, MSSQL, API and CSV. 

* **connection** - Information on how to connect to the data source. The connection object will look different for each data source type.

* **query** - Similarly, the query object will look different based on the data source. Moreover, the source query, where it fetches data from the database will bit a bit different from the destination query as well.