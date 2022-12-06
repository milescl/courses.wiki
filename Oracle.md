# Recursos Oracle
Para trabajar con una base de datos oracle, se debe tener instaladas las librerías, las cuales pueden ser obtenidas desde: 
[Oracle Instant Client](https://www.oracle.com/database/technologies/instant-client.html), en donde se debe realizar la descarga para el sistema operativo / arquitectura en la cual se está trabajando, ya sea X86/64. 

## 1.  Descarga la Librería de Oracle Database. 
* La siguiente imagen, describe la página de descarga del proveedor.

![image](https://user-images.githubusercontent.com/109394677/205098921-c9119c85-ba25-449c-a69c-9fd186a479a2.png)


* Haz click sobre la versión que deseas descargar, en este caso, descargaré la siguiente librería. 


![image](https://user-images.githubusercontent.com/109394677/205130794-45c72c75-562e-4ba6-8a55-fb1bacb948a3.png)


* Una vez que se ha descargado la librería necesaria, descomprime el contenido en alguna carpeta de tu computador, que no contenga caracteres especiales, ni espacios. Por ejemplo: 

![image](https://user-images.githubusercontent.com/109394677/205130132-41aa0cf8-5f39-4b69-87fc-a0512205da59.png)

* En mi caso, tengo una partición adicional, unidad llamada `Z:\`. En tu caso, puedes descomprimir en `C:\`, y considera esta ruta para el resto del documento. Procura descomprimir el contenido en una ruta de rápido acceso, que no contenga caracteres especiales como tildes, y espacios, ya que podría generar algún problema al reconocer las rutas. 

![image](https://user-images.githubusercontent.com/109394677/205130447-fbecb2c2-bc6b-4933-9711-9e9194ee2ce0.png)


* es necesario agregar a la variable de entorno (PATH), del sistema operativo. Al final de la página de descarga, están las instrucciones de instalación. 

Para un entorno Microsoft Windows, se debe agregar la carpeta a las variables de entorno PATH, dando click con el derecho, y luego propiedades.
 
![image](https://user-images.githubusercontent.com/109394677/205100907-d5f6aba1-b465-4e07-8d19-1be26b71b212.png)


* A continuación, accede a la configuración avanzada del sistema. 


![image](https://user-images.githubusercontent.com/109394677/205101575-fcd37225-3467-4d49-bff0-ad6a3b2115e8.png)

* Posteriormente, 

![image](https://user-images.githubusercontent.com/109394677/205101730-2dd45c58-ab1a-432d-8a96-ddd26e9dc116.png)

* Luego realizar

![image](https://user-images.githubusercontent.com/109394677/205101987-63c8b46f-c76b-4582-9055-93c67e2a6024.png)

* Agrega la ruta en donde se ha extraído `Oracle Instant Client`, en la variable de entorno `PATH`

![image](https://user-images.githubusercontent.com/109394677/205103106-4cc486d0-f351-4bea-960f-cb8014d5eb33.png)

* Para que el terminal reconozca la nueva PATH, cierra el terminal, y abre nuevamente (Aunque sugiero cerrar VSCode, y abrir nuevamente).

Cambia el Terminal que trae por defecto VSCode (powershell), por CMD, presionando las teclas CTRL+SHIFT+P, y escribe `>Terminal: Select Default Profile`, como indica la siguiente figura. 

![image](https://user-images.githubusercontent.com/109394677/205104243-ad9612b7-c442-4077-8109-759cb4cbc76b.png)

* Luego, 

![image](https://user-images.githubusercontent.com/109394677/205104501-ea15f255-9e7d-4c48-8cd0-c0dbd571d609.png)

## Python
Por medio de Conda, crea un nuevo entorno, para trabajar con la arquitectura correspondiente. 
```bash
conda create -n py311 python=3.11 --channel conda-forge -y
```
![image](https://user-images.githubusercontent.com/109394677/205105637-b28e16b2-c600-41a2-9f04-714f358e3ea8.png)

Activa el nuevo entorno creado, por medio de: 

```bash
conda activate py311
```

#### Verifica que estás trabajando con la versión correspondiente: 

```bash
python --version
```
![image](https://user-images.githubusercontent.com/109394677/205106391-7fe10a7d-2714-4d49-9447-f6d2fae50404.png)

 Instala la librería para Python `cx_Oracle`
```bash
conda install cx_Oracle --channel conda-forge -y
```
![image](https://user-images.githubusercontent.com/109394677/205107158-77f83571-3753-414c-b63a-3ec9b27f4a68.png)

#### Configuración de VSCode

Ya está listo el entorno, para programar por medio de VSCode. Crea un `archivo.py`, y verifica que estás trabajando con la versión correspondiente de python, desde VSCode. 

![image](https://user-images.githubusercontent.com/109394677/205107949-814766e4-dc0e-4ae6-9c39-f9086d2bbb32.png)

Escribe la primera instrucción para comprobar que reconoce el módulo, y podrás comprobar que todo funciona correctamente. 

![image](https://user-images.githubusercontent.com/109394677/205108316-03552a7a-2ed0-4355-a46f-b5eefe32d1c1.png)

Descomprime el wallet que has descargado desde Oracle Cloud Database, en alguna carpeta de tu computador. En este caso, lo descomprimiré en una unidad de disco Z:
![image](https://user-images.githubusercontent.com/109394677/206014704-31851ba2-6dc3-4058-81d2-ac61478f66c8.png)

Edita el archivo SQLNET.ORA, y cambia la ruta en donde se encuentra el directorio WALLET (El que se descomprimió anteriormente). Recuerda reemplazar los BackSlashes, por Slashes

![image](https://user-images.githubusercontent.com/109394677/206014965-b53babfe-cffd-4ad3-bbb7-f74df71a3767.png)



El siguiente código, conecta a una base de datos, y extrae los registros de una tabla de usuario (La que debe existir previamente)

```python
import cx_Oracle
import os

os.environ['TNS_ADMIN'] = 'Z:/Wallet_DB20220530152721'
conn = cx_Oracle.connect('admin', 'CLAVEBDD', 'db20220530152721_high')
c = conn.cursor()
c.execute('select * from usuarios')
for row in c:
    print(row)


```
**NOTA IMPORTANTE:** En las rutas, reemplaza los backslashes `\`  por slashes `/`
 
![image](https://user-images.githubusercontent.com/109394677/205113555-752138fe-6bd1-4376-b3a4-6670d22bf905.png)

## Javascript


# FAQ

**Error ORA-00942**
\
![image](https://user-images.githubusercontent.com/109394677/205355697-212352b1-d698-428f-ba9f-f50041f7f732.png)

Descripción: La tabla no existe en la base de datos
Solución: Conecta a la base de datos (ej: SQLDeveloper), y crea la tabla requerida (usuarios). 
