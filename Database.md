We've decided to go for a relational database system to store all the node, edge, logging and user information, namely PostgreSQL. Before this change, all the node and edge information including metadata was stored inside a combination of .json files which had to be reprocessed every time the server started. The user data was stored inside Firebase, and the edge ratings were stored inside mongodb. 

We felt it was necessary to provide a robust and central data storage solution. This way, we were able to reduce complexity of the preprocessing and algorithm code, and improve the ease of use.

# Table of Contents
    - [1 Node Table](https://github.com/oSoc17/lopeningent_backend/wiki/Database#1-node-table)
    - [2 Edge Table](https://github.com/oSoc17/lopeningent_backend/wiki/Database#2-edge-table)
    - [3 POI Table](https://github.com/oSoc17/lopeningent_backend/wiki/Database#3-poi-table)
    - [4 Users Table](https://github.com/oSoc17/lopeningent_backend/wiki/Database#4-users-table) 

## 1. Node Table

The `nodes` table contains every `(lat, lon)` combination corresponding to street junctions on the Open Street Map data. These should only contain nodes that are actually runnable by people. Nodes that are on highways should be left out. 

Nodes are not supposed to have metadata. This is attached to edges instead, since weighting calculations modify the weight assigned to an edge.

| **Column Name** | **Type**  | **Example**           |
|-----------------|:---------:|----------------------:|
| nid         	  | SERIAL	  | 234245125161      	  |
| coord       	  | POINT  	  | (53.0033, 3.8524) 	  |

| **Constraint Name** | **Type**      | **Column(s)** |
|-------------------  |:-------------:|--------------:|
| nodes_pkey      	  | PRIMARY KEY	  | nid    	      |

## 2. Edge Table

The `edges` table contains an `eid` uniquely identifying every edge so it can be paired up with nodes in the `edge_nodes` table later on. The `meta` column provides storage for a `JSON` structure which contains a key/value mapping between a certain attribute and a boolean signifying if the egde has this attribute. 

We chose to use a JSON structure because this allows for more flexibility if extra POI sets get added along the line. It would be a matter of updating the `meta` column with new data programatically instead of having to go into SQL to add a new column for every new field in the future.

| **Column Name** | **Type**  | **Example**         				|
|-----------------|:---------:|------------------------------------:|
| eid         	  | SERIAL	  | 234245125161      					|
| rating          | REAL      | 4.5 								|
| tags       	  | VARCHAR(128)[]	  | ["Water", "Tourism", "Park"] 	|

| **Constraint Name** | **Type**                   | **Column(s)** |
|-------------------  |:--------------------------:|--------------:|
| edges_pkey      	  | PRIMARY KEY				   | eid      	   |
| rating_cap          | CHECK if (0.0 <= r <= 5.0) | rating        |

## 3. POI Table

The `pois` table holds all the POI points and their metadata. This data gets evaluated by a preprocessing algorithm and updates the edge metadata for the routing algorithm. It is also used to return a list of interesting points to display them on the map for better lookup by the users.

| **Column Name** | **Type**     | **Example**     				  |
|-----------------|:------------:|-------------------------------:|
| pid         	  | SERIAL	     | 234245125161  			      |
| name      	  | VARCHAR(128) | "Gravensteen"  				  |
| description     | TEXT	     | "Medieval castle built in..."  |
| coord      	  | POINT	     | (53.0033, 3.8524)  			  |
| type    	  	  | VARCHAR(128) | "tourism"					  |

| **Constraint Name** | **Type**      | **Column(s)** |
|-------------------  |:-------------:|--------------:|
| pois_pkey      	  | PRIMARY KEY	  | pid   	      |

## 4. Users Table

The user id that is stored in this table is the same id that is used by firebase. The other fields are just statistics of the user, that are given by the application.

| **Column Name** | **Type**     | **Example**     				  |
|-----------------|:------------:|-------------------------------:|
| uid         	  | INTEGER	     |  5161  			      	      |
| avg_speed		  | REAL 		 |  12,13 (km/h)			      |
| avg_heartrate	  | INTEGER 	 |  132							  |
| avg_distance	  | INTEGER 	 |  591   (m)					  |
| tot_distance	  | INTEGER 	 |  2370   (m)					  |
| tot_duration	  | ABSTIME 	 |  							  |
| avg_duration	  | ABSTIME 	 |  							  |
| runs			  | INTEGER 	 |  							  |



| **Constraint Name** | **Type**      | **Column(s)** |
|-------------------  |:-------------:|--------------:|
| users_pkey      	  | PRIMARY KEY	  | uid			  |