Welcome to the user_manager wiki!

# user_manager
 Api para manejo de usuarios
Welcome to the placas-app wiki!

# Instalación:

`git clone https://github.com/Fernando158/user_manager.git`

Ejemplo para Windows:

* Luego de descargar la app se deben situar en la carpeta user_manager desde la consola.

* Crear entorno virtual

`python -m virtualenv venv`

* Activar entorno virtual:

`./venv/Scripts/activate`

Una vez iniciado tu entorno vitual, descarga las librerias ejecutando el archivo requirements.txt

`pip install -r requirements.txt`

* Procedemos a realizar las migraciones con el comando:

`python manage.py makemigrations user_manager`

`python manage.py migrate`

* Luego de hacer la migracion de la bd podemos encender el servidor:

`python manage.py runserver`

 Una vez ejecutado el comando nos vamos al navegador y podemos empezar a probar.

# Ejemplos:

1. Endpoint para registrar un usuario.

* http://127.0.0.1:8000/users/signup/

Se deben pasar un json con los siguientes parametros:
```json
{
    "username":"",
    "first_name":"",
    "last_name": "",
    "email": "",
    "password": "",
    "password_confirmation": ""
}
```

Retornara un json:
```json
{
    "user": {
        "username": ""
    }
}
```
- loggin de usuario:

* http://127.0.0.1:8000/users/login/
Parámetros a enviar:
```json
{
    "username":"",
    "password":""
}
```
Retorna:
```json
{
    "user": {
        "username": ""
    },
    "jwt": ""
}
```
Nota: Esta consulta devuelve un jwt.

http://127.0.0.1:8000/operation_logs/

Retorna un json con todos los registros del usuario:
```json
{
    "id": {
        "api": "http://localhost:8000/users/login/",
        "metodo": "POST",
        "status_code": 201,
        "fecha": "11/08/2022 14:32:16"
    }
}
```
http://127.0.0.1:8000/diff_days/

Parámetros a enviar:
```json
{
    "fecha_inicio": "11/09/2021",
    "fecha_fin": "10/10/2021"
}
```
Retorna:
```json
{
    "diferencia_dias": 29
}
```
