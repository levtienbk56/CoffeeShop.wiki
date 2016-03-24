
---
##### user table 

|name|datatype|size|NULL|index|
|:---|:---|:---|:---|:---|
|user_id|int| |not NULL|PK|
|username|varchar|20|not NULL| |
|password|varchar|20|not NULL| |
|enable|boolean||| |
|role|varchar|10|not NULL||
---

##### coffee table 
|name|datatype|size|NULL|index|
|:---|:---|:---|:---|:---|
|id|int| |not NULL|PK|
|name|varchar|20|not NULL| |
|price|varchar|20|not NULL| |
|opt|varchar|2000|||
---

##### condiment table
|name|datatype|size|NULL|index|
|:---|:---|:---|:---|:---|
|id|int| |not NULL|PK|
|name|varchar|20|not NULL| |
|price|varchar|20|not NULL| |
---

##### order
|name|datatype|size|NULL|index|
|:---|:---|:---|:---|:---|
|id|int| |not NULL|PK|
|time|timestamp||not NULL| |
|price|money|20|not NULL| |
---



