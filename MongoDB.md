# Cómo utilizar MongoDB Atlas

# Mongodb Atlas and VSCode
Obtén los parámetros de conexión de la base de datos, desde mongodb.com
![imagen](https://user-images.githubusercontent.com/109394677/208175589-81cf2b0f-4efb-416d-a829-e6e8ccbd18ec.png)
\
![imagen](https://user-images.githubusercontent.com/109394677/208175700-698e220d-233f-4b53-80f2-932c3123e62d.png)
\
![imagen](https://user-images.githubusercontent.com/109394677/208175837-a5d6b5fe-6e0e-489a-9366-b05072cffe16.png)

Reemplaza el username/password, por los datos del usuario creado para la base de datos, para el formato que has copiado. 
```code
mongodb+srv://**ELUSUARIO**:**LACLAVE**@cluster0.**TUSERVIDOR**.mongodb.net/
```

![imagen](https://user-images.githubusercontent.com/109394677/208173886-15cbb8f8-0234-4039-8479-c099b0738d5b.png)
\


Establece la conexión a la base de datos con MongoDB

![imagen](https://user-images.githubusercontent.com/109394677/208174855-cfc9c8bb-d4f1-40a7-bbdb-8d24575d74a0.png)

![imagen](https://user-images.githubusercontent.com/109394677/208175439-042b81af-3af5-4191-83b9-4603ca0b3ae7.png)

# Integrar MongoDB Shell para Visual Studio. 
En primer lugar, realizar la descarga de mongosh, desde [MongoDB Shell](https://www.mongodb.com/try/download/shell)

![image](https://user-images.githubusercontent.com/109394677/233154812-403e95cb-d08d-4504-9ffd-973e75056406.png)

Posteriormente, descomprimir el archivo descargado, en alguna carpeta. Ejemplo: 

![image](https://user-images.githubusercontent.com/109394677/233155071-074eb613-ee56-4db3-8bd9-175cd9be8f3a.png)


Una vez que se ha descomprimido en la carpeta, ingresar a la carpeta bin, que es en donde se encuentra el ejecutable mongosh.exe, y copia la ruta. 

![image](https://user-images.githubusercontent.com/109394677/233155306-ce2722c0-d8ec-4404-a889-44e1265149b5.png)

Agrega la ruta, a la **variable de entorno PATH**, del equipo. Para ello, desde el explorador de archivos, haz click con el botón derecho, sobre ESTE EQUIPO, y luego propiedades. 

![image](https://user-images.githubusercontent.com/109394677/233155627-f2e51556-857c-4a47-bb6d-4d2804d3d659.png)

Posteriormente, accede a la configuración avanzada del sistema. 

![image](https://user-images.githubusercontent.com/109394677/233155967-807fbd0b-6a94-412e-ad12-89794ed2eedf.png)

Una vez realizado lo anterior, acceder a las variables de entorno. 

![image](https://user-images.githubusercontent.com/109394677/233156452-2586eb85-1216-4a97-850e-7b20d2429e77.png)

Selecciona la variable PATH, y luego presiona EDITAR. 

![image](https://user-images.githubusercontent.com/109394677/233156606-6ac3598b-2483-4477-a6f4-78efcd046832.png)

Crea una nueva, y pega la ruta en donde se encuentra la carpeta bin de mongosh. Por ejemplo: 

![image](https://user-images.githubusercontent.com/109394677/233156830-651f7792-4181-40f9-94f5-f472cf30292a.png)



# Comandos para MongoDB

1. Instalación Local de MongoDB <br>
2. Uso de MongoDB Atlas <br>
3. Métodos de Conexión: <br>
3.1 Compass <br>
3.2 mongosh (shell) <br>
3.3 VSCode <br>
3.4 Atlas <br>
4. Comandos MongoDB <br>
    4.1 Base de Datos <br>
        4.1.1 Crear/Cambiar Base de Datos en uso: ``` use('nombrebasedato') ``` <br>
        4.1.2 Listar Base de datos: ```show databases```, ```show dbs``` <br>
        4.1.2 Borrar Base de Datos: ```db.drop()``` <br>
    4.2 Colecciones: <br>
        4.2.1 Crear una Colección: ```db.createCollection('nombrecoleccion');``` <br>
        4.2.2 Borrar una Colección: ```db.nombrecoleccion.drop();``` <br>
        4.2.3 Listar colecciones: ```show collections;``` <br>
    4.3 Documentos <br>
        4.3.1 Insertar <br>
            4.3.1.1 Un Documento: ```db.nombrecoleccion.insertOne({'nombre':'juan', 'apellido':'perez'});``` <br>
            4.3.1.2 Varios Documentos: ```db.nombrecoleccion.insertMany([{'nombre':'abc'},{'nombre':'def'}]);``` <br>
        4.3.2 Listar (equivalente en SQL select * from basedatos)  <br>
            4.3.2.1 Todos los Documentos: ``` db.nombrecoleccion.find() ``` <br>
            4.3.2.2 Filtrar documentos <br>
                -Un(os) Documento(s) (en SQL: ...where nombre='juan'): ``` db.nombrecoleccion.find({'nombre':'juan'}) ``` <br>
                - Condiciones  (en SQL, ...where edad < 10, >, <=, >=, <>, etc  ): <br>
                    ``` db.nombrecoleccion.find({'edad': {$lt:18} }) ``` <br>
                    **$lt** : Less Than (Menores que) <br>
                    **$lte**: Less Than and Equals (Menores o iguales a) <br>
                    **$gt** : Greater Than (Mayores que) <br>
                    **$gte**: Greater than and Equals (Mayores o igual que) <br>
                    **$eg** : Equals (Es igual a) <br>
                    **$ne** : Not Equal (No es igual a) <br>
                    **$in**   : Buscar en Array (ej: SELECT * from personas where rut IN [123,456,789]) <br>
                    **$nin**      : No existe en el array (ej: SELECT * from personas where rut NOT IN [123,456,789]) <br>


Utilización de AND / OR
Por defecto, al realizar la siguiente consulta. Ejemplo: 
```
use sample_airbnb;
db.listingsAndReviews.find({'minimum_nights':'2', 'property_type':'House'}).limit(1);
```

Listará todas las propiedades, en donde el mínimo de noches sea 2, y además, el tipo de propiedad sea 'House'.
Nótese, que esto es un AND, por lo cual otra forma de poder escribirlo, sería con la sintaxis:
 
```
db.nombredelacoleccion.find({$and : [{'CAMPO1','VALOR1'},{'CAMPO2':'VALOR2'}] });
```

para lo cual, en el ejemplo de sample_airbnb, sería de la siguiente manera: 

```
use sample_airbnb;
db.listingsAndReviews.find({$and : [{'minimum_nights':'2'}, {'property_type':'House'}] }.limit(1);
```

La sintaxis de or, sería similar al anterior, cambiando el término $and por $or

## Actividad Práctica de Consultas
1. Desde MongoDB Atlas, cargar la base de datos de ejemplo, de AIRBNB, como muestra la siguiente figura. 

![imagen](https://user-images.githubusercontent.com/109394677/231554919-8dc7b16f-c111-4bbc-a0ee-090749fa52ae.png)

Selecciona la opción LOAD SAMPLE

![imagen](https://user-images.githubusercontent.com/109394677/231555251-19c42a26-bf8d-4056-ace1-c485c600d37a.png)

### Instrucciones
1. Lista las bases de datos de ejemplo que han sido cargadas. 
2. Utiliza la base de datos de Airbnb.
3. Lista los siguientes documentos: 
* Todos las casas que están en arriendo en Brasil.
* Lista todos las propiedades que no cuesten más de 200 usd.
* lista todas las propiedades que tengan 1 baño. 
* Lista las propiedades que tengan más de 2 habitaciones. 
* Lista las propiedades que tengan al menos 3 camas.  

# Aggregation
MongoDB Aggregation framework
\
Filtrar: ``` $match ```
Ordenar: ``` $sort ```
Transformar: ``` 
Agrupar: 

```javascript
db.example.aggregate[
    {$match : { ...PARAMS... } },
    {$group : { ...PARAMS... } },
    {$sort : { ...PARAMS... } },
    { NUEVOCAMPO : {$sum : "$campo1" } }
]

```

Mayor información, directamente desde la página [mongodb.com](https://www.mongodb.com/docs/manual/aggregation/)
Artículo relacionado en [medium.com](https://medium.com/@dcortes.net/agregaciones-y-tuber%C3%ADas-en-mongo-db-aggregation-operations-67adb83080d0), además de [DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-use-aggregations-in-mongodb)

# Utilizando PRISMA

MongoDB
Objetivo: Utilizar un gestor de documentos (ODM / ORM), para facilitar la utilización de los modelos de dato

1. Instalar NodeJS
winget install OpenJS.NodeJS

2. Instalar VSCode
winget install Microsoft.VisualStudioCode

3. Abrir VSCode, y crear una carpeta (vacìa). 
4. Abrir un terminal CTRL+SHIFT+ñ
5. Inicializa el repositorio npm a utilizar, por medio de: 
```bash
npm init -y
```
6. Instala los siguientes elementos, para utilizar prisma. 
```bash
npm install prisma typescript ts-node @types/node --save-dev
```
7. Inicializa Typescript, por medio de. 
```bash
npx tsc --init
```
8. Inicializa Prisma, por medio de
```bash
npx prisma
```
9. Crea un proyecto prisma, por medio de:
```bash
npx prisma init
```
10.- Añade el string de conexiòn de mongo db, al archivo llamado .env
```javascript
DATABASE_URL="mongodb+srv://USUARIO:CLAVEDEBDD@cluster0.SERVIDOR.mongodb.net/LABASE"
```
11.- Desde el archivo schema.prisma, modifica el provider a mongodb
```javascript
datasource db {
  provider = "mongodb"
  url      = env("DATABASE_URL")
}
```
12.- Ejecuta el comando siguiente, para conectar a la base de datos, y obtener el, modelo
```bash
npx prisma db pull
```
