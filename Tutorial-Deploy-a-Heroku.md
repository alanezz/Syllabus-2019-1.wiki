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
Al igual que para la entrega 4, sugerimos utilizar un entorno virtual para la instalación de las librerías necesarias. Esto les permitirá ejecutar la aplicación de forma local en un entorno controlado y sin llenar su ordenador de librerías. 

En este tutorial usaremos `pipenv`. Por lo tanto, debemos hacer:
```bash
pipenv install flask pandas pymongo
```
Esto genera dos archivos, _Pipfile_ y _Pipfile.lock_, que sirven para congelar las versiones de las librerías que estamos usando. Así, otro desarrollador solo tiene que ejecutar `pipenv install` para instalarlas y no tener problemas de compatibilidad.

## Correr la aplicación de forma local
Primero debemos ingresar al entorno virtual. Para ello ejecutamos:
``` bash
pipenv shell
``` 
Una vez dentro, para correr la aplicación:
```bash
python app.py
```

Vemos que está funcionando:

![](https://i.ibb.co/9YSWwYV/tutorial1.png)

![](https://i.ibb.co/Qn2GSYH/tutorial2.png)

## Deploy a producción

Primero, necesitamos un servidor web que corra nuestra aplicación en producción de manera eficiente, como por ejemplo **gunicorn**. Lo instalamos con:
```bash
pipenv install gunicorn
```

Luego, Heroku necesitará 2 archivos adicionales:
* _Procfile_: especifica los comandos que deben ser ejecutados por la aplicación al iniciar. Se puede usar para declarar una variedad de tipos de procesos, incluyendo el servidor web de la aplicación.
* _requirements.txt_: tiene la misma función que Pipfile.lock, pero en otro formato para ser leído por Heroku.

Por lo tanto, creamos un archivo llamado `Procfile` con el siguiente contenido:
```
web: gunicorn app:app
```
Donde `app:` sirve para especificar el nombre del ejecutable, en este caso `app.py`

Para crear el archivo de requerimientos ejecutamos:
```
pip freeze > requirements.txt
```

Ahora estamos listos para subir nuestra aplicación :ok_hand:. 
Para continuar necesitamos instalar la [Command Line Interface](https://devcenter.heroku.com/articles/heroku-cli#download-and-install) de Heroku. 

Una vez instalada, nos loggeamos desde la terminal con 
```
heroku login
```

Luego, creamos una aplicación de heroku con:
```
heroku create
```
Esto nos entrega una URL del tipo [https://shrouded-bastion-96026.herokuapp.com/ ](https://shrouded-bastion-96026.herokuapp.com/ ). Lo que en realidad hizo este comando fue añadir un repositorio remoto para nuestro proyecto, que será el encargado de almacenar los archivos y hacer _build_ de la aplicación.

Si ingresamos a este URL, vemos que nuestra aplicación no está corriendo. Esto es porque no hemos hecho commit de nuestros archivos y no los hemos pusheado a este repositorio remoto.
```
git add --all
git commit -m "my first app"
git push heroku master
```
Este último comando, además de subir los cambios, provoca el build de la aplicación, que podemos seguir a través de la terminal.

Finalmente, nuestra aplicación está operativa!

![](https://i.ibb.co/PGTgqwv/tutorial3.png)

## Notas

* Para hacer otro deploy, basta con repetir las últimas 3 instrucciones.

* Les recomendamos iniciar su aplicación desde un nuevo repositorio privado de git. De esta forma podrán subir sus cambios con `git push` y trabajar en grupo con manejo de versiones. 

* En general, un proyecto local puede estar relacionado con múltiples repositorios remotos. Así podemos pushear a distintas ramas de cada uno con la sisntaxis `git push <remoto> <rama>`

* Pueden administrar su aplicación desde el [Dashboard](https://dashboard.heroku.com/apps) de Heroku.

* Los archivos de esta aplicación están [aquí](https://github.com/IIC2413/Syllabus-2019-1/tree/master/Ayudant%C3%ADas/heroku-tutorial-app)