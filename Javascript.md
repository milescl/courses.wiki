# Qué es Javascript

# NextJS &#10003;
1. Para crear un proyecto con NextJS, debes tener instalado [NodeJS](https://nodejs.org/en)
2. Desde VSCode, abre una carpeta vacía desde tu computador, haciendo click en FILE -> OPEN FOLDER.
3. Abre un terminal, presionando las teclas <kbd>CTRL</kbd>+<kbd>SHIFT</kbd>+<kbd>ñ</kbd>
4. Para crear un proyecto con NextJS, ejecuta desde el terminal
```bash
npx create-next-app myproject
```
**NOTA**&#10071;: Si ya tienes un proyecto creado, puedes integrar prisma, con los siguientes pasos del documento.
## Conectar a base de datos MongoDB &#128142;. 
1. Ejecutar los comandos descritos en la sección [Utilizando Prisma](https://github.com/milescl/courses/wiki/MongoDB#utilizando-prisma)
2. Una vez que hayas obtenido el modelo (Schema), debes generar el cliente de conexión, dentro de tu carpeta de proyecto NextJS
```bash
npx prisma generate
```
3. A continuación, crea un archivo de conexión para el cliente. por ejemplo, puedes crear la carpeta **db/index.js**, con el siguiente contenido de ejemplo, para obtener la colección 'products' (Debes tener creada la colección o tabla en la base de datos)
```js
import { PrismaClient } from '@prisma/client';
const prisma = new PrismaClient();

export const getProducts = async () => {
    const products = await prisma.products.findMany();
    console.log(products);
    await prisma.$disconnect();
    return(products);
}

```
Si estás utilizando una base de datos relacional, el comando de búsqueda, es el mismo. 

4. Crea una API, en nextJS. Para ello, crea la siguiente estructura de carpetas: 
```
myproject
└───api
    └───products 
        └───route.js 
```
5. En el archivo api/products/route.js, invocaremos la función creada en el punto número 3, por medio de las siguientes instrucciones: 
```js
import { PrismaClient } from '@prisma/client';
const prisma = new PrismaClient();

export async function getProducts() {
    const products = await prisma.products.findMany()
    console.log(products)
  }
  
  getProducts()
    .then(async () => {
      await prisma.$disconnect()
    })
    .catch(async (e) => {
      console.error(e)
      await prisma.$disconnect()
      process.exit(1)
    })

```
6. Desde el archivo principal app/page.js, pega el contenido que llamará a la API creada.
```js
'use client';
import { useState, useEffect } from "react";

export default function Home() {
  const [products, setProducts] = useState([]);
  useEffect( () => {
    fetch('/api/products')
    .then(response => response.json())
    .then(data => {
      setProducts(data.data);
    });
  },[]);
  return (
    <main className="">
      {products.map(
        (productElement) => {
            return(<h1 key={productElement.id}>{productElement.name}</h1>)
        }
      )}
    </main>
  )
}
```
