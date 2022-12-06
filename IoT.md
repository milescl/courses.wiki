# Dispositivos

ESP-32

![image](https://user-images.githubusercontent.com/109394677/206003122-16af7700-9270-478d-b051-1746b50d090d.png)

Para configurar el dispositivo, utilizaremos el software Arduino, el cual puede ser obtenido desde la página oficial de [Arduino](https://www.arduino.cc/en/software). Descarga la última versión, e instala dando click a siguiente, hasta finalizar. 
/
A continuación, realiza busca el driver correspondiente a tu placa (Driver UART), verificando el chip de tu placa. 

IMAGEN DE CHIP

En este ejemplo, utilizaremos CP2102, el cual su respectivo driver, puede ser descargado desde [Silicon Labs](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads)



PAra el gestor de Tarjetas, puedes copiar la URL desde el fabricante [ESPRESSIF](https://espressif-docs.readthedocs-hosted.com/projects/arduino-esp32/en/latest/installing.html)
/
O bien, copiando la siguiente URL
```code
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
```

![image](https://user-images.githubusercontent.com/109394677/206005638-53f21833-5be1-41a3-a524-bf54afa7ac28.png)


Pega la URL, en el gestor de tarjetas del software de Arduino. 

![image](https://user-images.githubusercontent.com/109394677/206005874-05b26c17-3252-4af3-b542-b2927caad6a2.png)

Realiza la instalación de placas adicionales, 

![image](https://user-images.githubusercontent.com/109394677/206006256-c4e77be0-a445-4b3c-b00c-a40a850de112.png)

Escribe esp-32 en el cuadro de búsqueda, y si todo va bien, aparecerá la opción de instalar las placas. 

![image](https://user-images.githubusercontent.com/109394677/206006616-25a20484-d83b-41d5-a4df-6ec8929bf1e4.png)

Una vez que ha finalizado la instalación, selecciona la versión de tu placa, desde: 
Para esta versión de placa, utilizaremos WEMOS LOLIN32, como indica la siguiente figura.

![image](https://user-images.githubusercontent.com/109394677/206014052-92cecdf1-a6c0-4547-9b2a-12672f89aeaf.png)

Si tienes otra versión, intenta con la siguiente: 

![image](https://user-images.githubusercontent.com/109394677/206007382-ab690809-3beb-4c55-b43a-710bf936296f.png)


A continuación, selecciona el puerto que está utilizando la placa de desarrollo. 

![image](https://user-images.githubusercontent.com/109394677/206007727-da3ad6c9-6f00-4a59-9a5c-fd76398e49fa.png)


si todo va correcto, entonces debería aparecer algo similar a 

![image](https://user-images.githubusercontent.com/109394677/206007913-95d8114b-24d4-4dea-a5fe-39f710ea6b86.png)

Si no reconoce el puerto COM, entonces no has cargado los drivers UART (ver más arriba). Intenta reiniciar el computador, y verificar que se ha instalado correctamente la placa, desde el administrador de dispositivos. 
/
![image](https://user-images.githubusercontent.com/109394677/206010741-b078749b-75ea-429b-a2b8-83cbf6288606.png)


A continuación, escribe el siguiente código en arduino
```c
void setup() {
  // put your setup code here, to run once:
  pinMode(2, OUTPUT);
}

void loop() {
  // put your main code here, to run repeatedly:
  digitalWrite(2,HIGH);
  delay(1000);
  digitalWrite(2,LOW);
  delay(1000);
  
}
```

Compila el proyecto, y cárgalo en la placa. Inmediatamente después de presionar el botón SUBIR, presiona el botón BOOT de la placa de desarrollo, sin soltar, hasta que haya cargado el proyecto a la placa. El LED conectado en el puerto G2, comenzará a parpadear. 


![image](https://user-images.githubusercontent.com/109394677/206013854-4685bd13-1416-46b7-8d7b-f28226ae4e28.png)





