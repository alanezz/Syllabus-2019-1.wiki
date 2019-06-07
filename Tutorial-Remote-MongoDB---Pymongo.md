En este tutorial veremos como realizar la conexión de un grupo específico a una base de datos Mongo, desde terminal y desde python con el modulo `pymongo`.
## Desde Terminal
Para conectarse desde la terminal al servidor dispuesto por la universidad, realizar el siguiente comando en cualquier consola bash con `mongo` instalado

```bash
mongo -u grupoXX -p grupoXX --authenticationDatabase admin 146.155.13.149/grupoXX
```
Es importante notar que pueden existir problemas si la conexión se realiza desde una red de eduroam.

## Desde Python-Pymongo
Para realizar la conexión desde pymongo, ya sea en localhost o en un servidor externo, se debe hacer la conexión de la siguiente forma
```python
from pymongo import MongoClient
uri = "mongodb://grupoXX:grupoXX@146.155.13.149/grupoXX?authSource=admin"
# La uri 'estándar' es "mongodb://user:password@ip/database?authSource=admin"
client = MongoClient(uri)
db = client.get_database()
```