
---
##### users table 

|name|datatype|size|NULL|index|
|:---|:---|:---|:---|:---|
|username|varchar|20|not NULL|PK|
|password|varchar|20|not NULL| |
|enable|boolean||| |
|role|varchar|10|not NULL||
---

##### coffees table 
|name|datatype|size|NULL|index|
|:---|:---|:---|:---|:---|
|coffees_id|int| |not NULL|PK|
|name|varchar|20|not NULL| |
|price|varchar|20|not NULL| |
|enable|boolean||||
---

##### condiments table
|name|datatype|size|NULL|index|
|:---|:---|:---|:---|:---|
|condiments_id|int| |not NULL|PK|
|name|varchar|20|not NULL| |
|price|varchar|20|not NULL| |
|enable|boolean||||
---

##### orders
|name|datatype|size|NULL|index|
|:---|:---|:---|:---|:---|
|orders_id|int| |not NULL|PK|
|username|varchar|20|not NULL|FK|

|time|timestamp||not NULL| |
|price|money|20|not NULL| |
---



