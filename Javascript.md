# Qué es Javascript

# NextJS
1. Para crear un proyecto con NextJS, debes tener instalado [NodeJS](https://nodejs.org/en)
2. Desde VSCode, abre una carpeta vacía desde tu computador, haciendo click en FILE -> OPEN FOLDER.
3. Abre un terminal, presionando las teclas <kbd>CTRL</kbd>+<kbd>SHIFT</kbd>+<kbd>ñ</kbd>
4. Para crear un proyecto con NextJS, ejecuta desde el terminal
```bash
npx create-next-app myproject
```
**NOTA**: Si ya tienes un proyecto creado, puedes integrar prisma, con los siguientes pasos del documento.
## Conectar a base de datos MongoDB. 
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

