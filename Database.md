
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

##### orders table
|name|datatype|size|NULL|index|
|:---|:---|:---|:---|:---|
|orders_id|int| |not NULL|PK|
|username|varchar|20|not NULL|FK|
|time|timestamp||not NULL| |
|total|double||not NULL| |
---

##### cups table
|name|datatype|size|NULL|index|
|:---|:---|:---|:---|:---|
|cups_id|int| |not NULL|PK|
|orders_id|int||not NULL|FK|
|coffees_id|int||not NULL|FK|
|condiments|varchar|20|not NULL| |
|price|double||not NULL| |
---

##### events table 
|name|datatype|size|NULL|index|
|:---|:---|:---|:---|:---|
|events_id|int| |not NULL|PK|
|title|varchar|200|not NULL| |
|start|timestamp||not NULL| |
|end|timestamp||not NULL||
|color|varchar|20|||
---

