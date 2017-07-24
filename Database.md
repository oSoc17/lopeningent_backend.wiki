# Table of Contents
- [1. Node Table](https://github.com/oSoc17/lopeningent_backend/wiki/Database#1-node-table)
- [2. Edge Table](https://github.com/oSoc17/lopeningent_backend/wiki/Database#2-edge-table)
- [3. POI Table](https://github.com/oSoc17/lopeningent_backend/wiki/Database#3-poi-table)
- [4. Users Table](https://github.com/oSoc17/lopeningent_backend/wiki/Database#4-users-table) 

## 1. Node Table

| **Column Name** | **Type**  | **Example**           |
|-----------------|:---------:|----------------------:|
| nid         	  | SERIAL    | 234245125161          |
| coord       	  | POINT     | (53.0033, 3.8524)     |

| **Constraint Name** | **Type**      | **Column(s)** |
|-------------------  |:-------------:|--------------:|
| nodes_pkey          | PRIMARY KEY   | nid    	      |

## 2. Edge Table

| **Column Name** | **Type**        | **Example**         		    |
|-----------------|:---------------:|--------------------------------------:|
| eid         	  | SERIAL          | 234245125161      		    |
| rating          | REAL            | 4.5 				    |
| tags       	  | VARCHAR(128)[]  | ["Water", "Tourism", "Park"] 	    |
| to_node         | INTEGER         | 234245125161                          |
| from_node       | INTEGER         | 234512315166                          |

| **Constraint Name** | **Type**                   | **Column(s)**          |
|---------------------|:--------------------------:|-----------------------:|
| edges_pkey          | PRIMARY KEY		   | eid      	            |
| to_fkey             | FOREIGN KEY                | to_node -> nodes.nid   |
| from_fkey           | FOREIGN KEY                | from_node -> nodes.nid |
| rating_cap          | CHECK if (0.0 <= r <= 5.0) | rating                 |

## 3. POI Table

The `pois` table holds all the POI points and their metadata. This data gets evaluated by a preprocessing algorithm and updates the edge metadata for the routing algorithm. It is also used to return a list of interesting points to display them on the map for better lookup by the users.

| **Column Name** | **Type**     | **Example**     		  |
|-----------------|:------------:|-------------------------------:|
| pid         	  | SERIAL	 | 234245125161                   |
| name      	  | VARCHAR(128) | "Gravensteen"  		  |
| description     | TEXT	 | "Medieval castle built in..."  |
| coord      	  | POINT	 | (53.0033, 3.8524)  	          |
| type    	  | VARCHAR(128) | "tourism"			  |

| **Constraint Name** | **Type**      | **Column(s)** |
|-------------------  |:-------------:|--------------:|
| pois_pkey           | PRIMARY KEY   | pid   	      |

## 4. Users Table

The user id that is stored in this table is the same id that is used by firebase. The other fields are just statistics of the user, that are given by the application.

| **Column Name** | **Type**     | **Example**     	          |
|-----------------|:------------:|-------------------------------:|
| uid         	  | VARCHAR(256) |  "i213251k2i123215lk1231"  	  |
| avg_speed	  | REAL         |  12,13 (km/h)                  |
| avg_heartrate	  | INTEGER 	 |  132				  |
| avg_distance	  | INTEGER 	 |  591 (m)			  |
| tot_distance	  | INTEGER 	 |  2370 (m)			  |
| tot_duration	  | INTEGER 	 |  40 (sec)		          |
| avg_duration	  | INTEGER 	 |  35 (sec)			  |
| runs		  | INTEGER 	 |  10				  |
| edit_time       | BIGINT       |  12314151 (msec)               |

| **Constraint Name** | **Type**      | **Column(s)** |
|-------------------  |:-------------:|--------------:|
| users_pkey          | PRIMARY KEY   | uid	      |