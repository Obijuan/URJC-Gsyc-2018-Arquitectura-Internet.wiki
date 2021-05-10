![](https://github.com/Obijuan/URJC-Gsyc-2018-Arquitectura-Internet/raw/master/wiki/p5-tcp-dns/Portada/Portada.png)

### Mayo de 2021
-----

## Contenido

* [1. Comunicación de aplicaciones usando el protocolo TCP](#1-comunicaci%C3%B3n-de-aplicaciones-usando-el-protocolo-tcp)  
  * [1.1. Análisis inicial de la captura de TCP](#11-an%C3%A1lisis-inicial-de-la-captura-de-tcp)  
  * [1.2. Números de secuencia](#12-n%C3%BAmeros-de-secuencia)  
  * [1.3. RTT](#13-rtt)  
  * [1.4. MSS](#14-mss)  

# Práctica 5: TCP, DNS

## Resumen

En esta práctica continuaremos aprendiendo sobre el funcionamiento básico del **protocolo de nivel de transporte
TCP**, así como también sobre el **servicio DNS**  

⚠️ **Nota importante**: Al cargar capturas en Wireshark es necesario **ordenar los paquetes** por su **marca de tiempo**. Para
ello, pulsa en la pestaña **Time** , de esta forma podremos analizar lo que ha ocurrido ordenadamente, siguiendo el eje temporal

### Descargas

* **Guión de la práctica en PDF**: P5-guion.pdf (opcional) (es lo mismo de esta wiki)

Ficheros que debes **descargar** para realizar la práctica:

* **Captura 1**: [captura-1-tcp.cap](https://github.com/Obijuan/URJC-Gsyc-2018-Arquitectura-Internet/raw/master/wiki/p5-tcp-dns/Download/captura-1-tcp.cap)  
* **Captura 2**: [captura-2-tcp-mss-pmtu.cap](https://github.com/Obijuan/URJC-Gsyc-2018-Arquitectura-Internet/raw/master/wiki/p5-tcp-dns/Download/captura-2-tcp-mss-pmtu.cap)  

## 1. Comunicación de aplicaciones usando el protocolo TCP

### 1.1 Análisis inicial de la captura de TCP

Utilizando Wireshark, abre la captura 1 (captura-1-tcp.cap). En ella se muestra una comunicación TCP entre dos aplicaciones

Contesta a las siguientes preguntas:

1. ¿Cuál es la dirección IP y el puerto del cliente TCP y la dirección IP y el puerto del servidor TCP?  
2. ¿Cuántos segmentos TCP se han enviado desde el cliente al servidor?  
3. ¿Cuántos segmentos TCP se han enviado desde el servidor al cliente?  
4. Indica qué extremo cierra antes la conexión (cliente o servidor)  

### 1.2. Números de secuencia

Sigue analizando la captura 1

En el menú de Wireshark, seleccionando en el menú Edit→Preferences→Protocols→TCP, puedes desactivar la opción
**Relative Sequence Numbers & Window Scaling**. De esta forma podrás observar los números de secuencia reales, en lugar
de los números relativos que muestra por omisión Wireshark

1. ¿Cuántos bytes de datos envía el servidor al cliente? Razona la respuesta. Indica cuáles son los números de secuencia del SYN y del FIN que envía el servidor, y qué relación tienen con la cantidad de datos enviada por el servidor al cliente

2. ¿Cuántos bytes de datos envía el cliente al servidor? Razona la respuesta. Indica cuáles son los números de secuencia del SYN y del FIN que envía el cliente, y qué relación tienen con la cantidad de datos enviada por el cliente al servidor

Cuando hayas observado los números de secuencia reales, **vuelve a activar** la opción **Relative Sequence Numbers &
Window Scaling** para que resulte más fácil analizar la captura en los siguientes apartados

### 1.3. RTT

Continúa analizando la captura 1

1. Para cada uno de los segmentos de datos que envía el cliente al servidor, indica cuál es el RTT. Observa para ello
los tiempos de envío de los segmentos y los de recepción de sus correspondientes asentimientos

### 1.4. MSS

Abre ahora el archivo de captura 2 (captura-2-tcp-mss-pmtu.cap). En ella se muestra el principio de una comunicación TCP. Ordena en Wireshark los paquetes por la columna Time

Contesta a las siguientes preguntas:

1. Indica cuál es el **valor anunciado** de **MSS** en las cabeceras opcionales de los **paquetes SYN** de los dos sentidos de la conexión. Dados estos dos valores, indica qué tamaño de datos crees usarán ambos sentidos de la conexión si tienen que enviar datos

2. Mira los **tamaños de las cabeceras** de los distintos segmentos, medidos en palabras de **4 bytes** y razona por qué no todos los segmentos tienen el mismo tamaño. ¿Crees que el tamaño de la cabecera puede influir en el tamaño máximo de datos que posteriormente utilizará TCP para enviar segmentos?

3. Teniendo en cuenta que en el instante en el que se envía el **segmento número 4**, la máquina 11.0.0.11 tenía más de 2.000 bytes de datos que enviar a la máquina 12.0.0.12, ¿por qué envía menos? ¿Cuántos bytes envía en ese segmento 4? ¿Cómo se justifica el número de bytes de datos que contiene el segmento 4 dados los valores de MSS anunciados en los segmentos SYN?

4. Explica qué tipo de paquete son los **paquetes 5** y **7** de la captura. ¿Qué significan y cuál puede ser la razón de que se hayan enviado? ¿Qué campo de la cabecera IP de los paquetes 4 y 6 ha provocado que se envíen los paquetes 5 y 7?

5. Mira el **paquete 8** de la captura. ¿Por qué se retransmite este segmento? Comprueba el tamaño de su campo de
datos. Explica la relación de este valor con la información contenida en los paquetes 5 y 7
