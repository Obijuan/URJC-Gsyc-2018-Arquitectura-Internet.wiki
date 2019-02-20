# Contenido

* [Introducción](#introducci%C3%B3n)
* [Red local de cuatro máquinas](#red-local-de-cuatro-m%C3%A1quinas)
  * [Arrancando las máquinas](#arrancando-las-m%C3%A1quinas)
  * [Preparando la red](#preparando-la-red)
* (TODO)
* [Autores](#autores)
* [Créditos](#creditos)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

# Introducción

(TODO)

# Red local de cuatro máquinas

Este es el **escenario** con el que vamos a trabajar ([red-local4.zip](https://github.com/Obijuan/URJC-Gsyc-2018-Arquitectura-Internet/raw/master/wiki/s4-ethernet-varias-maq/downloads/red-local4.zip)) : Una **red local** formada por **cuatro máquinas**. Cuando las máquinas están en la misma red local, se dice que son **máquinas vecinas**, ya que se pueden enviar mensajes directamente entre ellas (comparten el mismo medio físico)

![](https://github.com/Obijuan/URJC-Gsyc-2018-Arquitectura-Internet/raw/master/wiki/s4-ethernet-varias-maq/red-local-01.png)

Para **enviar mensajes** entre ellas necesitamos conocer su **direcciones ehternet**, o bien enviar **mensajes de broadcast** (con la dirección destino FF:FF:FF:FF:FF:FF, que les llega a todos)

Para entender el **funcionamiento** de esta red local haremos lo siguientes con las máquinas

* **PC1** será la encargada de enviar mensajes a la red, usando el programa **eth-send.py**
* **PC2** estará esperando a recibir las tramas para él, con el programa **eth-receive.py**
* **PC3** igual que PC2: Esperando a recibir las tramas dirigidas a él, con elprograma **eth-receive.py**
* **PC4** lo usaremos para escuchar la red, y ver todas las tramas que circulan por ella. Ejecutará el programa **eth-sniffer.py**

## Arrancando las máquinas

Los primero que hacemos es arrancar las máquinas para que se nos abran los 4 terminales. En cada máquina activaremos la ethernet con el comando:

```
ifconfig eth0 up
```

y nos situaremos en el directorio **/hosthome** para ejecutar los comandos

```
cd /hosthome
```

Así es como estaría la **máquina PC4** una vez ejecutados esos comandos

![](https://github.com/Obijuan/URJC-Gsyc-2018-Arquitectura-Internet/raw/master/wiki/s4-ethernet-varias-maq/red-local-02.png)

## Preparando la red

**Lanzamos** los programas para escuchar la red, cada uno el suyo, como se ha descrito al comienzo del apartado

(TODO)

Escenario:

* PC2 y PC3 a la escucha con eth-receive
* PC4 escucha todo: eth-sniffer
* PC1 envío de tramas a otras máquinas, a PC2, a PC3 y broadcast (eth-
* Captura de tramas con tcpdump desde PC4
* tcpdump -i eth0 -w test.cap -s 0
* Analisis de la trama con Wireshark


# Autores

* [Felipe Ortega](https://github.com/glimmerphoenix)
* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Creditos

* Creado a partir del contenido generado por profesores del departamento GSYC para la asignatura de Arquitectura de Internet: [Jose Centeno González](https://gsyc.urjc.es/personal/jose-centeno-gonzalez.1.html), [Pedro de las Heras](https://gsyc.urjc.es/personal/pedro-de-la-heras-quiros.1.html)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)

