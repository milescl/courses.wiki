# Recursos de Python

## Qué es un gestor de entornos virtuales

1. Descarga e instala miniconda, desde http://conda.io
![image](https://user-images.githubusercontent.com/109394677/231607918-600cd765-bcb9-4d83-87fa-0093196e1678.png)


2. Una vez instalado, abre "Anaconda prompt" (miniconda3), desde el botón de inicio de windows. 

![image](https://user-images.githubusercontent.com/109394677/231608030-251785c4-4f9c-4c79-8a6f-f3465f84425b.png)
 
3. Ejecuta las instrucciones que se indican a continuación.

``` conda create -n py311 ``` Crea un entorno virtual, de nombre py311. 

``` conda activate py311 ``` Activa el entorno virtual creado anteriormente. 

``` conda search python --channel conda-forge ``` Busca un package llamado python, desde el canal conda-forge, el cual mantiene las últimas versiones de softwares. 

``` conda install python --channel conda-forge ``` Instala la última versión de python, desde el canal conda-forge. 

Verificar la versión de python
``` python --version ``` 
