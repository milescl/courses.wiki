# Qué es Javascript

# NextJS

## Conectar a base de datos MongoDB. 
1. Ejecutar los comandos descritos en la sección [Utilizando Prisma](https://github.com/milescl/courses/wiki/MongoDB#utilizando-prisma)
2. Una vez que hayas obtenido el modelo (Schema), debes generar el cliente de conexión, dentro de tu carpeta de proyecto NextJS
```bash
npx prisma generate
```
3. A continuación, crea un archivo de conexión para el cliente. por ejemplo, puedes crear la carpeta **db/index.js**
```javacript
import { PrismaClient } from '@prisma/client'
const prisma = new PrismaClient()
```
