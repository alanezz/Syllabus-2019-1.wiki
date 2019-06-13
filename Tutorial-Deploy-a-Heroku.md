## Aplicación básica

Supongamos que tenemos una sencilla aplicación en Flask, cuyo código se muestra a continuación:

`app.py`
```
from flask import Flask
import pandas
import pymongo

app = Flask(__name__)

@app.route('/')
def hello_world():
    return 'Hello World!'

if __name__ == '__main__':
    app.run()
```

## Manejo de dependencias
Al igual que para la entrega 4, sugerimos utilizar un entorno virtual para la instalación de las librerías necesarias. En este tutorial usaremos `pipenv`. Por lo tanto, debemos hacer:
```bash
pipenv install flask pandas pymongo
```
Esto genera dos archivos, _Pipfile_ y _Pipfile.lock_, que sirven para congelar las versiones de las librerías que estamos usando. Así, otro desarrollador solo tiene que ejecutar `pipenv install` para instalarlas.

## Correr la aplicación
Primero debemos ingresar al entorno virtual. Para ello ejecutamos:
``` bash
pipenv shell
``` 
y para correr la aplicación:
```bash
python app.py
```

Vemos que está funcionando:

![](https://i.ibb.co/9YSWwYV/tutorial1.png)

![](https://i.ibb.co/Qn2GSYH/tutorial2.png)

## Deploy a producción
Una vez dentro de la terminal de postgres, pueden ejecutar:
