# Trabajo práctico 09
## Proyecto de partida y cambios
El proyecto de partida fue el Trabajo Práctico Nº 8 (tp-08-salas-http-mongodb), el cual es un programa que permite leer un catálogo de reservas de salas de estudios desde una base de datos en mongodb Atlas. 
Este programa permite leer el contenido de reservas, el cual es utilizado a traves del servidor express, para poder mostrar con distintos EndPoints como ser: 
* Listado de todas las reservas.
* Mostrar el detalle de una reserva seleccionada (especificada por id en el endpoint).
* Agregar una nueva reserva.
* Mostrar el estado de la aplicación. 

A este programa de base "tp-08-salas-http-mongodb", se le agregó/modificó: 
* Archivo reservas.js dentro de la carpeta controladores.
* Archivo errores.js en la carpeta middleware.
* Archivo cambios-reservas.js en la carpeta middleware.
* Archivo reservas-api.js en la carpeta rutas agregando las rutas para PUT, PATHC y DELETE.
  Tambien se agregaron los métodos de validacion validarReemplazoReserva() y validarActualizacionReserva() del archivo del middleware cambios-reservas.js, para los métodos PUT y PACTH de las rutas correspondientes.
* Archivo reservas-mongo.js en la carpeta servicios. 

Dentro de la carpeta scripts no hubio cambios.

## Versiones utilizadas
* "ejs": "^7.0.2",
* "express": "^5.3.0",
* "express-ejs-layouts": "^2.5.1",
* "mongoose": "^9.12.3",
* "morgan": "^1.12.1" 

## Configuración del entorno
Variables definidas en .env:
* PORT=3000
* NODE_ENV=development
* MONGODB_URI = "mongodb+srv://marianoubaid_db_user:QyzX6y3ffyNuBDYl@cluster0.9qb9hpr.mongodb.net/reservas_salas_u7"

Confirmación del uso de Atlas Free:
npm run comprobar

> comprobar
> node --env-file=.env scripts/comprobar-conexion.js

Conexión con MongoDB establecida.

## DNS
En el presente trabajo práctico, en el archivo base.datos.js, se agregó node:dns y se ejecutó
dns.setServers(["8.8.8.8", "1.1.1.1"]) antes de conectar.
DNS traduce nombres y permite consultar registros. Con una URI mongodb+srv:// , el driver consulta registros SRV para descubrir los servidores y TXT para obtener opciones. Una falla como querySrv ECONNREFUSED indica que falló esa consulta DNS; no demuestra que Atlas haya rechazado la contraseña. Los mensajes ENOTFOUND , ETIMEOUT o ESERVFAIL también requieren revisar host, DNS y red según la operación que falló.
La lista configura servidores DNS públicos para las consultas de resolución de este proceso Node.js: 8.8.8.8 y 1.1.1.1. No cambia el DNS de Windows, del navegador o de Compass, ni abre permisos en Atlas

## Comando de inicio:
* npm run start
Este comando ejecuta el sript definicio en el package.json:
* node --env-file=.env src/index.js

## Estructura por capas
tp-09-salas-crud-mongodb/
* -- public/                   # conservar CSS y otros recursos
* -- scripts/
*   |-- comprobar-conexion.js  # permite comprobar conexión a base datos reservas_salas_u7 en MongoDB
*   |-- crear-reserva.js       # permite crear una reserva en la base datos reservas_salas_u7 en MongoDB
*   |-- listar-reservas.js     # permite listar las reservas de base datos reservas_salas_u7 en MongoDB
* -- views/                    # conservar layout y vistas
* -- src/
*   |-- index.js              # crea dependencias y arranca
*   |-- app.js                # configura Express y monta routers
*   |-- config/     
*       |-- base-datos.js    # conecta y desconecta a Base dde datos MongoDB
*       |-- entorno.js       # procesa process.env
*   |-- rutas/
*       |--reservas-api.js 
*       |--reservas.js
*   |-- controladores/reservas.js
*   |-- servicios/
*       |--reservas-mongo.js
*       |--reservas.js
*   |-- middleware/
*       |-- cambios-reservas.js  #Validar Actualizaciones y Reemplazos 
*       |-- errores.js    # ID y tiempo
*       |-- solicitudes.js    # ID y tiempo
*       |-- reservas.js       # sección y validación
|-- modelos/
*       |-- reservas.js       # Definicion del esquema para el modelo de la reserva
* -- .env
* -- .gitignore
* -- eslint.config.js
* -- package.json
* -- package-lock.json
* -- README.md

## Contratos de PUT/PATCH/DELETE:
POST /api/reservas => estado  201, recurso y Location; default pendiente
GET /api/reservas/:id => estado  200 y recurso, o 404
PUT /api/reservas/:id => estado  200 y reemplazo completo con el mismo ID
PATCH /api/reservas/:id => estado  200 y cambios parciales permitidos con el mismo ID
DELETE /api/reservas/:id => estado 204 sin cuerpo si eliminó un documento
GET /api/reservas => estado  200 con un arreglo de reservas
ID inválido => estado  400 JSON
ID válido ausente al consultar, modificar o borrar => estado  404 JSON
Entrada o consulta inválida => estado  400 JSON sin modificación
Fallo inesperado => estado 500 JSON seguro

## Solicitudes Postman
* PUT - http://localhost:3000/api/reservas/6b109ba189418b0e6e61aa6b
* Original
{
    "estudiante": "Diego2",
    "email": "diego2@example.com",
    "sala": "Sala Sur",
    "fecha": "2026-10-28",
    "turno": "Mañana",
    "personas": 5,
    "estado": "pendiente"
}

Body con los cambios:
{
    "estudiante": "Diego3",
    "email": "diego3@example.com",
    "sala": "Sala Norte",
    "fecha": "2026-10-29",
    "turno": "Mañana",
    "personas": 5,
    "estado": "pendiente"
}

- Estado: 200 OK

* PATCH - http://localhost:3000/api/reservas/6b109ba189418b0e6e61aa6b
Body:
{
    "personas": 3
}

Resultado:
{
    "estudiante": "Diego3",
    "email": "diego3@example.com",
    "sala": "Sala Norte",
    "fecha": "2026-10-29",
    "turno": "Mañana",
    "personas": 3,
    "estado": "pendiente"
}

- Estado: 200 - OK

* PATCH - http://localhost:3000/api/reservas/6b109ba189418b0e6e61aa6b
Body:
{
    "estado": "confirmada"
}

Resultado:
{
    "id": "6b109ba189418b0e6e61aa6b",
    "estudiante": "Diego3",
    "email": "diego3@example.com",
    "sala": "Sala Norte",
    "fecha": "2026-10-29",
    "turno": "Mañana",
    "personas": 2,
    "estado": "confirmada"
}

- Estado: 200 - OK

* POST - http://localhost:300/api/reservas/6b1b26a08ada264b2c6c76d9

Body:
{
    "id": "6b1b26a08ada264b2c6c76d9",
    "estudiante": "Ana Ejemplo",
    "email": "ana@example.com",
    "sala": "Sala Norte",
    "fecha": "2026-10-28",
    "turno": "Mañana",
    "personas": 2,
    "estado": "pendiente"
}

- 201-Created

* PATCH - http://localhost:3000/api/reservas/6b1b26a08ada264b2c6c76d9

Body:
{
     "personas": 3
}

Resultado:
{
    "id": "6b1b26a08ada264b2c6c76d9",
    "estudiante": "Ana Ejemplo",
    "email": "ana@example.com",
    "sala": "Sala Norte",
    "fecha": "2026-10-28",
    "turno": "Mañana",
    "personas": 3,
    "estado": "pendiente"
}

- Estado: 200 - OK

* GET - http://localhost:3000/api/reservas/6b00af695542a4cf00ca8a64

{
        "id": "6b00af695542a4cf00ca8a64",
        "estudiante": "Homero Simpson",
        "email": "hsimpson@gmail.com",
        "sala": "Sala Norte",
        "fecha": "2026-10-27",
        "turno": "Mañana",
        "personas": 2
}

- Estado: 200 - OK

* DELETE - http://localhost:3000/api/reservas/6b00af695542a4cf00ca8a64

- 204-No Content

* GET - http://localhost:3000/api/reservas/6b00af695542a4cf00ca8a64

{
    "error": "Reserva no encontrada."
}

- 404-Not Found

* DELETE: http://localhost:3000/api/reservas/6b00af695542a4cf00ca8a64

{
    "error": "Recurso no encontrado."
}

- 404-Not Found

* GET - http://localhost:3000/api/reservas/6b00af695542a4cf00ca8a64

{
    "error": "Reserva no encontrada."
}

- 404-Not Found


## Matriz de resultados
POST válido => estado 201, Location y estado pendiente
PUT completo => estado 200, mismo ID, siete campos
PUT incompleto => estado 400 y recurso intacto
PATCH personas o estado => estado 200 y campos omitidos conservados
PATCH vacío, campo extra, _id o $set => estado 400 sin modificación
personas 0, 7, 2.5, true, arreglo, objeto => estado 400 sin modificación
estado o enum inválido => estado 400 sin modificación
ID mal formado => estado 400
ID válido ausente en PUT/PATCH => estado 404 sin creación
JSON mal formado o cuerpo ausente => estado 400 JSON
DELETE existente => estado 204 sin cuerpo; una reserva menos en el listado
Repetir DELETE / GET posterior => estado 404
Reiniciar después de actualizar y eliminar => Cambios persistidos
Sitio, formulario y /estado => Contratos conservados
Fallo inesperado simulado en prueba aislada => estado 500 sin secretos


## Prueba de reinicio
Al ejecutar nuevamente el comando npm run start, y acceder a los endpoints, se obtinene los mismos resultados que en la ejecución anterior, y el/los registro/s actualizado/s, reemplazado/s y/o eliminado/s se conservan los resultados de estas operaciones aplciada a la base de datos.

## Criterio de borrado
Para determinar que elemento de la base de datos eliminar, utilizamos el ID (en el endpoint), que identifica al registro que queremos aplicarle esta operación.

## Reglas de validación
* Los métodos de validacion validarReemplazoReserva() y validarActualizacionReserva() del archivo del middleware cambios-reservas.js, se utilizan para los métodos PUT (reemplazo) y PACTH (actualización parcial de algun/os campo/s específico/s) de las rutas correspondientes definidas en las rutas de rutas/reservas-api.js .








