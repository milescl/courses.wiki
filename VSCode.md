# Cómo utilizar VSCode

## Instalación 
**Windows**
Para realizar la instalación, puedes visitar la [página oficial de VSCode](https://code.visualstudio.com/download), descargar la versión que corresponda al sistema operativo instalado en tu equipo, y seguir las instrucciones del instalador. 
\
Otra alternativa, es utilizar desde un terminal (Windows), la herramienta winget(http://winget.run), similar a otros gestores de paquetes, como `yum` o `apt` en Linux
```bash
winget install Microsoft.VisualStudioCode -h
```
\
La opción -h, indica realizar una instalación Silenciosa.
\Ejemplo: 
![image](https://user-images.githubusercontent.com/109394677/205334893-21f8dc59-bbd7-439a-a4cf-d06afa87e557.png)
Acepta el contrato, presionando la tecla `y`, seguido de un `enter`
Una vez instalado, ejecuta el programa desde el botón de inicio de windows.
![image](https://user-images.githubusercontent.com/109394677/205335322-a3eea8f5-9ee9-449d-83ac-85accd5c7bda.png)


\

Sincroniza la configuración de VSCode almacenada en Github. Si no existe, entonces creará la configuración que actualmente estamos creando.
![image](https://user-images.githubusercontent.com/109394677/205336210-1aba3a46-0c61-4336-92ca-fb707113580d.png)

Al hacer click, entonces pedirá iniciar sesión para poder sincronizar las configuraciones seleccionadas. 
\
![image](https://user-images.githubusercontent.com/109394677/205336778-9d3be89d-2dad-4de8-a85c-2410a98d782f.png)

\

Puedes iniciar sesión con una cuenta Microsoft, o bien con Github. En este caso, accederemos con Github, para obtener todo el potencial de la cuenta. 

![image](https://user-images.githubusercontent.com/109394677/205336974-0d569773-710f-4bac-b19d-db9d2c7cc93f.png)

![image](https://user-images.githubusercontent.com/109394677/205337126-4ae5c571-7fba-4242-b464-61309b3a5bf1.png)


![image](https://user-images.githubusercontent.com/109394677/205337431-e5f7df0c-f5f1-474a-9320-58955a537738.png)

![image](https://user-images.githubusercontent.com/109394677/205337491-09d7b002-ecd9-4f0e-b4cf-8d463b0d7588.png)

## Extensiones
Las extensiones, son programas que pueden ser añadidos a VSCode, para facilitar el desarrollo de sistemas, proporcionando herramientas como autocompletar, snippets (bloques de código), conexión a Base de Datos, etc. 

Para acceder a las extensiones, debes hacer click en el siguiente botón de la barra de herramientas que está en el costado izquierdo de VSCode. 

![image](https://user-images.githubusercontent.com/109394677/205338168-5109b5e9-2e95-4862-a9a5-5e74c16dd6f2.png)

\

### Github Codespace
La herramienta Github Codespace, permite conectar y crear una máquina virtual, para la ejecución de código, desarrollo y testing. 

![image](https://user-images.githubusercontent.com/109394677/205338580-3605706c-ebd4-455b-b30a-135179fe3bf2.png)


Una vez instalado, se agregó un nuevo ícono en la barra izquierda, como se puede apreciar en la siguiente imagen: 
\
![image](https://user-images.githubusercontent.com/109394677/205339541-8e339e64-afe8-411d-8c80-23876b7a9964.png)

Haz click en Remote Exporer, y luego inicia sesión en Github. 

A continuación, se agregó un botón verde, en el costado inferior izquierdo de VSCode, para conectar o crear un codespace. 

![image](https://user-images.githubusercontent.com/109394677/205340406-dc05d475-094d-41bf-aa1a-50ff4a4c730f.png)

Crea un codespace, para algún repositorio local que tengas creado. Si no sabes cómo crear uno puedes ver CÓMO CREAR UN REPOSITORIO EN GITHUB (Próximamente). 
Elige un repositorio Local, o bien escribe el nombre del Repositorio Remoto. En este caso, me conecto a milescl/. En tu caso, obtén el nombre de usuario que quieras clonar. github.com/_**NOMBREUSUARIO/**_
![image](https://user-images.githubusercontent.com/109394677/205341496-fb93f37d-a2d0-452d-9b8c-3b6b78c5327f.png)

Selecciona el Branch (o rama), a la cual te quieras conectar. 

![image](https://user-images.githubusercontent.com/109394677/205343144-4ebd71c5-de8a-40e8-a1e2-281c9adc897e.png)

a continuación, elige la configuración de VM que quieras utilizar (RAM, CPU, etc). NOTA: Utiliza los recursos que necesites, parte con una configuración básica (2G RAM), Mientras más recursos utilices, más energía consumes. Piensa en el calentamiento global 

**Mucho éxito!.**


