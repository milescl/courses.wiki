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
    { NUEVOCAMPO : {$sum : {"$campo1","$campo2"} } }
]

```

Mayor información, directamente desde la página [mongodb.com](https://www.mongodb.com/docs/manual/aggregation/)
Artículo relacionado en [medium.com](https://medium.com/@dcortes.net/agregaciones-y-tuber%C3%ADas-en-mongo-db-aggregation-operations-67adb83080d0), además de [DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-use-aggregations-in-mongodb)