You can think of the backend project as 2 projects in one. It actually contains a part that does edge preprocessing and keeps the database up to date which is housed in the `data` folder. and the actual HTTP server and the algorithm which is contained in the `server` folder. There's also a `tests` folder but this is a bit out of date since the application has changed quite a bit since (it needs a refresh). 

# Data

```
Data \
     | (this script updates the database)
     | update.sh
     |
     | (don't call this directly, does the actual legwork)
     | manage.py 
     |
     | (this contains connection details for the database)
     | manage_config.py
     |
     | (this contains the SQL schema which should be used to init the db)
     | lopeningent_schema.sql 
     |
     | (this directory has the POI sets, see the appropriate wiki page)
     | poisets\ 
     |
     | (this directory has some tools for poi set generation)
     | poisettools\ 
```

# Server
```
comming soon
```