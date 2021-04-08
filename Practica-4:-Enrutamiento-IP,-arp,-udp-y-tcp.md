![](https://github.com/Obijuan/URJC-Gsyc-2018-Arquitectura-Internet/raw/master/wiki/p4-ip-arp-udp-tcp/Portada/Portada.png)

### Abril-Mayo de 2021
-----

## Contenido

* [1. Escenario A: Configuración enrutamiento IP](#1-escenario-a-configuraci%C3%B3n-enrutamiento-ip)  
  * [1.1. Capturas de tráfico (ARP)](#11-capturas-de-tr%C3%A1fico-arp)
* TODO

# Práctica 4: Enrutamiento IP. ARP, UDP y TCP

## Resumen

En la **primera parte** de esta práctica se afianzan los siguientes conceptos y capacidades:
* Trabajar con escenarios de red preconfigurados
* Estudiar las direcciones IP y las tablas de encaminamiento existentes en máquinas preconfiguradas,
* Realizar cambios a tablas de encaminamiento para cumplir las condiciones pedidas
* Elegir direcciones IP y máscaras de subred apropiadas
* Estudiar la salida del comando `traceroute` para deducir las rutas entre máquinas.

En la **segunda parte** de la práctica se cubre el funcionamiento básico de los **protocolos de nivel de transporte** UDP y TCP.

**Nota**: Al cargar capturas en Wireshark es necesario ordenar los paquetes por su marca de tiempo, pulsando en la pestaña Time, de esta forma podremos analizar lo que ha ocurrido ordenadamente siguiendo el eje temporal.

### Descargas

* **Guión de la práctica en PDF**: TODO (opcional) (es lo mismo de esta wiki)

Ficheros que debes **descargar** para realizar la práctica:

* **Captura 1**:  
* **Escenarios de red**: 
  * **Escenario A**: [lab-p4-a.zip](https://github.com/Obijuan/URJC-Gsyc-2018-Arquitectura-Internet/raw/master/wiki/p4-ip-arp-udp-tcp/Download/lab-p4-a.zip) 
* **Información adicional**: 

## 1. Escenario A: Configuración enrutamiento IP

Descarga el fichero **lab-p4-a.zip**, que contiene un escenario de red y descomprímelo. Lanza ahora NetGUI. En el menú, elige File → Open y selecciona la carpeta **lab-p4-a**. Verás aparecer la siguiente red:

![](https://github.com/Obijuan/URJC-Gsyc-2018-Arquitectura-Internet/raw/master/wiki/p4-ip-arp-udp-tcp/Images/Escenario-A-01.png)

**Arranca** todas las máquinas de una en una, esperando que una máquina haya terminado su arranque antes de arrancar la siguiente.

1. Observa las **direcciones IP** que aparecen configuradas en el escenario de red. Comprobarás que todas las máquinas 
excepto **r3** tienen ya configurada su dirección IP. Comprueba **qué rutas** tienen configuradas

![](https://github.com/Obijuan/URJC-Gsyc-2018-Arquitectura-Internet/raw/master/wiki/p4-ip-arp-udp-tcp/Images/Escenario-A-02.png)  

2. Comprueba que en **pc1** no funciona un `ping` a la dirección 30.0.0.2. ¿Por qué? Realiza los cambios necesarios
en la configuración de **pc1** para que dicho ping funcione. Realiza los cambios de forma que pc1 mantenga su
nueva configuración aunque se apague y vuelva a encenderse

3. La máquina **r3** no tiene configuradas sus interfaces de red. Configura direcciones IP adecuadas para sus interfaces
**eth0**, **eth1** y **eth2**, de forma que dicha configuración se mantenga después de apagar y volver a encender r3

4. Realiza los cambios necesarios para que **pc2** y **pc3** puedan intercambiar datagramas IP y lo hagan por las siguientes rutas:  
  * Desde **pc2** a **pc3**: pc2 ➜ r3 ➜ pc3 
  * Desde **pc3** a **pc2**: pc3 ➜ r4 ➜ r2 ➜ pc2
  * Intenta realizar los mínimos cambios posibles. Comprueba que las rutas seguidas son las pedidas ejecutando traceroute desde **pc2** a **pc3** y viceversa

5. Realiza los cambios necesarios para que **pc4** pueda intercambiar datagramas IP con **pc1**, **pc2** y **pc3**, independientemente de la ruta por la que lo haga. Intenta realizar los mínimos cambios posibles.

6. Localiza qué máquinas de entre **pc1**, **pc2**, **pc3** y **pc4** no pueden intercambiar datagramas entre sí. Realiza los cambios necesarios para que puedan. Intenta realizar los mínimos cambios posibles.

7. Apaga **r1** y **r4**. Realiza los cambios necesarios para que **pc1**, **pc2**, **pc3** y **pc4** puedan seguir intercambiando
datagramas IP entre sí. Intenta realizar los mínimos cambios posibles.

### 1.1 Capturas de tráfico (ARP)  

Antes de comenzar a realizar los siguientes ejercicios, espera al menos 10 minutos después de haber ejecutado el
último ping del apartado anterior   
**Importante**: asegúrate también que los PCs **pc1**, **pc4** y el router **r2** tienen sus tablas de enrutamiento respectivas configuradas de forma que **r2** es el router que encamina el tráfico de ida y vuelta entre **pc1** y **pc4**.

1. Consulta el estado de las cachés de ARP en los pcs y en los routers. Explica su contenido  

2. Arranca en **r2** y en **pc4** un `tcpdump` para capturar tráfico en su **interfaz eth0**, guardando la captura en un fichero

3. Ejecuta en **pc1** un ping a **pc4** que envíe sólo 1 paquete *ICMP Echo Request* (`ping -c 1 <máquinaDestino>`)  

4. Interrumpe las capturas en **r2** y **pc4** (Ctrl+C)

5. Comprueba el estado de las cachés de ARP en **pc1**, **pc4**, y **r2**. Explica su contenido.  

6. Arranca en un terminal de la **máquina real** la aplicación **wireshark** para cargar el fichero de captura que has
obtenido. Observa y anota el valor de los siguientes campos en los mensajes de la captura:  
  * Mensaje de solicitud de ARP que envía pc1 a r2.

------



## 2. Análisis de la fragmentación en IP

Carga en **wireshark** el fichero **P3-cap2.cap**

**Responde** a las siguientes preguntas:

1. ¿Crees que **IP** está aplicando **fragmentación** en alguno de los datagramas mostrados en la captura? Piensa en argumentos y evidencias que puedan justicar tu respuesta

2. ¿Cuántos **datagramas IP completos** se pueden encontrar en esta captura? En caso de que se haya aplicado fragmentación sobre alguno de ellos, indica los siguientes datos para cada datagrama fragmentado:  
  * a) Identificador del datagrama.  
  * b) Número total de fragmentos en que ha sido dividido.  
  * c) Número de secuencia de captura en wireshark (panel superior, primera columna a la izquierda) del fragmento que ha permitido reconstruir por completo el datagrama  
  * d) ¿Cuál es el primer fragmento? Indica su número de secuencia de captura en Wireshark. ¿Por qué sabemos que lo es?  
  * e) ¿Cuál es el último fragmento? Indica su número de secuencia de captura en Wireshark. ¿Por qué sabemos que lo es?  

3. Estima cuál es el tamaño de la **MTU** de la capa por debajo de IP que está provocando que se realice fragmentación (si es que en verdad se produce fragmentación). Comprueba, para los fragmentos de datagramas que encuentres en la captura, el valor del campo offset de fragmentación. Verifica que los valores permiten reconstruir el datagrama original

## 3. Configuración de tablas de encaminamiento con route

Lanza ahora **NetGUI** y abre el escenario **P3-escenario**. Te aparecerá la siguiente red:

![](https://github.com/Obijuan/URJC-Gsyc-2018-Arquitectura-Internet/raw/master/wiki/p3-ip-icmp/Images/Escenario-01.png)

Este escenario realiza una configuración asignando **direcciones IP** a **todas las interfaces** de las máquinas, excepto a pc2. Esta configuración inicial está almacenada en el fichero **/etc/network/interfaces** de cada una de las máquinas, tal y como se ha visto en la práctica anterior

**Arranca** únicamente las siguientes máquinas: **pc2**, **pc5**, **r2** y **r3**. Esto es lo que te aparecerá:

![](https://github.com/Obijuan/URJC-Gsyc-2018-Arquitectura-Internet/raw/master/wiki/p3-ip-icmp/Images/Escenario-02.png)

Teniendo en cuenta que **sólo están estas máquinas arrancadas**, responde a las siguientes **cuestiones**:

1. Escribe en **pc2** la orden `ping 127.0.0.1`. ¿Obtienes mensajes de respuesta? ¿Quién está enviando esos mensajes de respuesta? Con la orden `route` puedes consultar la **tabla de encaminamiento**. Comprueba la tabla de encaminamiento de **pc2** para ayudarte a entender lo que está pasando

2. Modifica el fichero **/etc/network/interfaces** de **pc2** para que pc2 tenga una **dirección IP** acorde a la subred a la que está conectado. (Nota: Deberás consultar previamente la máscara de la subred que tienen las otras máquinas conectadas a la misma subred que pc2 y que estén arrancadas en ese momento). **Reinicia** la red en pc2 para que se **aplique la configuración** que has escrito en el fichero **/etc/network/interfaces**

3. Comprueba con `route` cómo en **pc2**, tras asignar la dirección IP a su interfaz de red, se ha añadido automáticamente una nueva entrada en la tabla de encaminamiento. Con esta tabla de encaminamiento en **pc2**, ¿a qué otras direcciones IP crees que podrá **pc2** enviar datagramas IP?

4. Dado que el resto de las máquinas tienen ya configurada una dirección IP, deberías poder suponer cuál es el contenido de su **tabla de encaminamiento**:  
  * ¿Cuál crees que será la tabla de encaminamiento de **pc5**?. Compruébalo consultando su tabla. Con esta tabla de encaminamiento, ¿a que otras direcciones IP crees que pc5 podrá enviar datagramas IP?
  * ¿Cuál crees que será la tabla de encaminamiento de **r3**?. Compruébalo consultando su tabla. Con esta tabla de encaminamiento, ¿crees que **r3** puede enviar datagramas IP a **pc2** y **pc5**? ¿Y a **pc9**?
  * ¿Cuál crees que será la tabla de encaminamiento de **r2**?. Compruébalo consultando su tabla. Con esta tabla de encaminamiento, ¿crees que **r2** puede enviar datagramas IP a **pc2** y **pc5**?. ¿Y a **pc7**?

5. Haz `ping` desde **pc2** a **pc5** y haz `ping` desde **pc5** a la dirección de **r3(eth0)**. Ten en cuenta que no puedes utilizar los nombres pc2, pc5, etc en el comando ping, sino que **debes usar las direcciones IP correspondientes**. ¿Funcionan estos comandos ping? ¿Qué entradas de las tablas de encaminamiento se consultan en cada caso?

6. Haz un `ping` de **pc2** a la dirección de **r3(eth1)**. ¿Funciona este ping? ¿Por qué?

7. Añade una ruta con el comando `route` en **pc2** para que los datagramas IP que no sean para su propia subred los envíe a traves del router **r3** a otras direcciones (según corresponda en cada caso). Comprueba después que la nueva configuración ha funcionado en **r3**

8. Haz ahora `ping` de **pc2** a **r2(eth2)**. ¿Funciona este ping? ¿Qué entradas de las tablas de encaminamiento se consultan?  

9. Haz `ping` de **pc1** a **pc8**. ¿Por qué no funciona este ping?

10. En función del contenido actual de las tablas de encaminamiento de las máquinas y del **router**, explica qué máquinas de la red **no podrán comunicarse** con el resto, en la situación actual

11. Añade las rutas que consideres necesarias utilizando el comando `route` para que funcione un **ping** de **pc2** a **pc5** y de **pc2** a **pc8**. Ten en cuenta que podrás utilizar rutas de máquinas, rutas de subred o ruta por defecto

12. Indica si crees que con la configuración que has realizado funcionará un **ping** de **pc8** a **pc2** y de **pc9** a **pc2**. Compruébalo

## 4. Configuración de tablas de encaminamiento mediante ficheros de configuración

**Arranca** el resto de las máquinas y routers de la red y obtendrás un diagrama similar a este:

![](https://github.com/Obijuan/URJC-Gsyc-2018-Arquitectura-Internet/raw/master/wiki/p3-ip-icmp/Images/Escenario-03.png)

Ten en cuenta que en **pc1** ya tendrás configurada una dirección IP. Mantén esta configuración

1. En base a la información que observas en las diferentes interfaces que muestra el esquema, indica la **dirección de red** y la **máscara** que se podría asignar para identificar a la red completa de la figura (es decir, que englobe a todas las subredes individuales que se muestran)

2. ¿Cuántas subredes distintas observas en la figura? Escribe la dirección IP que identifica a cada una de estas subredes junto con su máscara

3. Reinicia las máquinas **pc2**, **r2** y **r3**

4. Consulta las tablas de encaminamiento en todas las máquinas y routers. Comprobarás que las rutas que configuraste en el apartado anterior han desaparecido. Los pcs y ruters sólo tienen ruta a las subredes a las que están directamente conectados. Por tanto sólo se podrán comunicar con sus máquinas vecinas en cada subred

5. Con la configuración actual, indica qué máquinas se pueden comunicar entre sí, especificando sus direcciones IP (anota toda esta información en el cuaderno de bitácora para repasarla luego y comprenderla)

6. Modifica el fichero **/etc/network/interfaces** en los ordenadores y en los rúters de la red de forma que funcionen las siguientes rutas. Podrás utilizar rutas de máquina, de subred o rutas por defecto:  
  * a) Conectividad entre **pc1** y **pc3** en los dos sentidos, a través de las siguientes rutas:  
    * pc1 ➜ r1 ➜ pc3
    * pc3 ➜ r1 ➜ pc1
    * Ejecuta en **pc1** la orden `ping -c 3 <dirIPpc3>` para comprobar si hay conectividad entre las máquinas. Para verificar que el camino es el descrito previamente, deberás ejecutar `route` en **pc1** y observar qué entrada de la tabla de encaminamiento se utiliza cuando se desea alcanzar **pc3**. Esta entrada debería indicar que el siguiente salto es **r1**. A continuación en **r1** deberás ejecutar `route` y observar qué entrada de la tabla de encaminamiento se utiliza cuando se desea alcanzar **pc3**. Esta entrada debería indicar que **r1** no necesita ningún rúter adicional para alcanzar **pc3**
    * De forma análoga deberás consultar las tablas de encaminamiento en el sentido inverso: pc3 ➜ r1 ➜ pc1  
  * b) Conectividad entre **pc3** y **pc5** en los dos sentidos, a través de las siguientes rutas:  
    * pc3 ➜ r2 ➜ pc5
    * pc5 ➜ r2 ➜ pc3
    * Ejecuta en **pc3** la orden `ping -c 3 <dirIPpc5>` para comprobar si hay conectividad entre las máquinas. Para verificar que el camino es el descrito previamente, deberás ejecutar `route` en **pc3** y observar qué entrada de la tabla de encaminamiento se utiliza cuando se desea alcanzar **pc5**. Esta entrada debería indicar que el siguiente salto es **r2**. A continuación en **r2** deberás ejecutar `route` y observar qué entrada de la tabla de encaminamiento se utiliza cuando se desea alcanzar **pc5**. Esta entrada debería indicar que **r2** no necesita ningún rúter adicional para alcanzar **pc5**
    * De forma análoga deberás consultar las tablas de encaminamiento en el sentido inverso: pc5 ➜ r2 ➜ pc3
  * c) Conectividad entre **pc1** y **pc7** en los dos sentidos, a través de las siguientes rutas:  
    * pc1 ➜ r1 ➜ r2 ➜ pc7
    * pc7 ➜ r2 ➜ r1 ➜ pc1
    * Ejecuta en **pc1** la orden `ping -c 3 <dirIPpc7>` para comprobar si hay conectividad entre las máquinas. Para verificar que el camino es el descrito previamente, deberás ejecutar `route` en **pc1** y observar qué entrada de la tabla de encaminamiento se utiliza cuando se desea alcanzar **pc7**. Esta entrada debería indicar que el siguiente salto es **r1**. Después, deberás ejecutar `route` en **r1** y observar qué entrada de la tabla de encaminamiento se utiliza cuando se desea alcanzar **pc7**. Esta entrada debería indica que el siguiente salto es **r2**. A continuación en **r2** deberás ejecutar `route` y observar qué entrada de la tabla de encaminamiento se utiliza cuando se desea alcanzar **pc7**. Esta entrada debería indicar que **r2** no necesita ningún rúter adicional para alcanzar **pc7**
    * De forma análoga deberás consultar las tablas de encaminamiento en el sentido inverso: pc7 ➜ r2 ➜ r1 ➜ pc1  

7. Ejecuta en **pc1** un `traceroute` hacia **pc3** y en **pc3** un `traceroute` hacia **pc1**, para comprobar que las rutas son las especificadas

8. Ejecuta en **pc3** un `traceroute` hacia **pc5** y en **pc5** uno hacia **pc3** para comprobar que las rutas son las especificadas

9. Ejecuta en **pc1** un `traceroute` hacia **pc7** y en **pc7** uno hacia **pc1** para comprobar que las rutas son las especificadas. En este último `traceroute` observarás que aparecen unos *. ¿A qué crees que se debe?

### 4.1 Capturas de tráfico

Antes de comenzar a realizar los siguientes ejercicios asegúrate de que las rutas entre las máquinas son las
especificadas en el apartado anterior, y que se pueden comunicar correctamente entre sí

1. Lanza `tcpdump`, almacenando los paquetes capturados en ficheros diferentes, capturando tráfico en las siguientes interfaces: **r1(eth0)**, **r2(eth0)**, **r3(eth1)** y **pc5(eth0)**

2. Ejecuta en **pc1** un `ping` a **pc5** que envíe sólo 2 paquetes (`ping -c 2 <máquinaDestino>`)

3. Interrumpe las 4 capturas en todas las máquinas (ejecutando en cada ventana de terminal Ctrl+C)

4. En un terminal de la máquina real lanza la aplicación **wireshark** 4 veces, una para cada fichero de captura creado en el punto anterior, de forma que se puedan ver simultáneamente las distintas capturas. Observa en las capturas cómo los datagramas IP que se envían y reciben con la orden `ping` contienen un mensaje de **ICMP**. Comprueba en estos datagramas los siguientes datos de las cabeceras IP e ICMP:
  * Dirección IP origen
  * Dirección IP destino
  * TTL en la cabecera IP
  * Tipo de Protocolo en la cabecera IP
  * tipo y Código en la cabecera ICMP

5. Consultando las capturas, responde a las siguientes cuestiones:
  * a) ¿En qué se distinguen los mensajes "de ida" del `ping` de los mensajes "de vuelta"?  
  * b) ¿En qué capturas se pueden ver los mensajes "de ida" del ping? ¿Y los mensajes de vuelta? ¿Por qué?
  * c) Comprueba los valores del campo TTL de la cabecera IP de todos los datagramas de todas las capturas y explica dichos valores

6. Arranca de nuevo `tcpdump` en las mismas máquinas e interfaces que lo has hecho anteriormente pero guardando las capturas en otros ficheros diferentes: en **r1(eth0)**, en **r2(eth0)**, en **r3(eth1)** y en **pc5(eth0)**

7. Ejecuta en **pc1** la orden `traceroute` a **pc3**  

8. Cuando la orden anterior haya terminado, interrumpe las capturas ( Ctrl+C )

9. A la vista del resultado que se ha obtenido en **pc1**: ¿qué saltos intermedios ha atravesado un paquete para llegar de **pc1** a **pc5**?

10. Abre con **wireshark** los nuevos ficheros de captura que has obtenido. Identifica en los ficheros de capturas los siguientes paquetes:
  * Los 3 mensajes enviados por **pc1** con TTL=1
  * Los 3 ICMP de TTL excedido enviados por **r1**
  * Los 3 mensajes enviados por **pc1** con TTL=2  
  * Los 3 ICMP de TTL excedido enviados por **r2**
  * Los 3 mensajes enviados por **pc1** con TTL=3
  * Los 3 ICMP de puerto inalcanzable enviados como respuesta por **pc5**

11. Consultando las capturas, responde a las siguientes cuestiones:
  * a) ¿Por qué ruta van viajando los mensajes enviados por **pc1** con TTL creciente?  
  * b) ¿Por qué ruta viajan los ICMP enviados por **r1**? ¿Qué dirección IP usa **r1** como IP de origen al enviar esos ICMP?
  * c) ¿Por qué ruta viajan los ICMP enviados por **r2**? ¿Qué dirección IP usa **r2** como IP de origen al enviar esos ICMP?  
  * d) ¿Por qué ruta viajan los ICMP enviados por **pc5**?

## Apéndice: Introducción al análisis del escenario en NetGUI

Descarga el fichero **p3-escenario.zip** que contiene un escenario de red. Descomprímelo. Se creará la carpeta **P3-escenario**. En ella se encuentran los ficheros del escenario

Entre los ficheros del escenario se incluye el script `reset-lab`, que devuelve el escenario a su estado inicial cuando se ejecuta. Para ejecutar el script hay que estar en la carpeta del escenario, y desde allí escribir en una ventana de terminal de la máquina real:

```
./reset-lab
```

Si se desea simplemente devolver algunas máquinas a su estado inicial, pero no todas, es dcir, si por ejemplo se dea devolver al estado inicial sólo **pc1** y **r1**, se escribirá:

```
./reset-lab pc1 r1
```

Tras descomprimir el escenario este se encuentra en su estado inicial, por lo que no es necesario ejecutar `reset-lab` al principio

**NOTA**: Para realizar esta práctica tendrás que consultar la documentación adicional sobre los comandos para
modicar la tabla de encaminamiento, y sobre los comandos `ping` y `traceroute`
