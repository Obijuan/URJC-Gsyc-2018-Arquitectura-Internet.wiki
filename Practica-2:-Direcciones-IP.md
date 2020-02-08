![](https://github.com/Obijuan/URJC-Gsyc-2018-Arquitectura-Internet/raw/master/wiki/p2-dir-ip/Portada/Portada.png)

### Febrero de 2020
-----

## Contenido

1. [Configuración de direcciones IP: comando ifconfig](https://github.com/Obijuan/URJC-Gsyc-2018-Arquitectura-Internet/wiki/Practica-2:-Direcciones-IP#1-configuraci%C3%B3n-de-direcciones-ip-comando-ifconfig)
2. TODO


# Práctica 2: Direcciones IP

## Resumen

El **nivel de red** se encarga de que máquinas que están en **subredes diferentes**, y que por tanto **NO** comparten el mismo medio físico, se puedan comunicar entre sí. En esta práctica aprenderemos a configurar las **interfaces de red** de las máquinas para trabajar a nivel de red y comprobaremos la interconexión entre ellas usando el **comando ping**

**IMPORTANTE**: Toma nota de todo lo que hagas en un cuaderno de laboratorio, ya sea en papel o en formato electrónico. En él deberı́a constar lo que vas aprendiendo en cada apartado de la práctica, los pasos que has tenido que ir dando para obtener los resultados pedidos, los comandos que has empleado, las respuestas a las preguntas que se realizan en el enunciado, y cualquier otra información que consideres oportuna. Este cuaderno de laboratorio te será muy útil para repasar lo aprendido

### Descargas

* **Guión de la práctica en PDF**: [TODO]() (opcional) (es lo mismo de esta wiki)

Ficheros que debes **descargar** para realizar la práctica:

* Fich 1

## Red local IP

Partiremos de un escenario que ya conocemos: **tres ordenadores** que comparten un mismo **medio físico**. Es lo que conocemos como una **red de área local** o una **subred**. Internet se construye mediante la **interconexión** de muchas subredes a través de unos elementos llamados **rúters** (que son también ordenadores)

1. Arranca **Netgui** y construye esta **subred**, formada por los tres odenadores pc1, pc2 y pc3

![](https://github.com/Obijuan/URJC-Gsyc-2018-Arquitectura-Internet/raw/master/wiki/p2-dir-ip/red-local-01.png)

* Cada máquina tiene una **interfaz de red** por donde se comunica con el resto de máquina. Esta interfaz tiene una **dirección física**, que ya conocemos, que le permite intercambiar información con las máquinas que comparten **su mismo medio físico** (las máquinas de su propia subred). Ya hemos trabajado con las direcciones físicas en las prácticas anteriores

* Además, cada interfaz de red tiene una **dirección IP**, que le permitirá comunicarse con **cualquier máquina** de toda la red, situada en cualquiera de las **subredes** que la componen. Por supuesto, con las direcciones IP tambień se comunican las máquinas de su propia subred (mismo medio físico)

* En la subred que hemos creado, asignaremos a cada **interfaz de red** de cada máquina su propia **dirección IP**. Utilizaremos las siguientes:

| Máquina | Interfaz de red | Dirección IP |
|---------|-----------------|--------------|
|  pc1    | eth0            | 10.0.100.1   |
|  pc2    | eth0            | 10.0.100.2   |
|  pc3    | eth0            | 10.0.100.3   |

* Las direcciones IP se dividen en **dos partes**: la primera es la **dirección de la subred**. Cada subred tiene su propio identificador. La segunda es la dirección de la propia interfaz de red de la máquina en cuestión

* Para configurar la dirección IP de la interfaz de una máquina necesitamos dos parámetros: La **dirección IP** completa y la **máscara de red**. La máscara de red nos sirve para obtener la dirección de la propia Subred. En la subred que hemos creado, la **máscara de red** será **255.255.255.0**

2. **Arrancar** las tres máquinas, una a una. Empezamos configurando la **dirección IP** de la **pc1**

* Desde la **terminal** de pc1, ejecuta el **comando ifconfig**. ¿Cuántas interfaces de red están activas?

Para conectar las subredes debemos **identificarlas**. Cada una tiene una **dirección de subred**, y todas las **máquina**s de esa subred tienen su propia **dirección IP**. Esta es la dirección que nos permite comunicarnos con cualquier otra máquina que se encuentre en cualqueir otra subred de internet

Las **direcciones IP** de las máquinas se dividen en **dos partes**: la primera es la **dirección de la subred**, y la segunda es la **dirección de la máquina**. Para cada subred utilizamos un parámetro llamado **máscara de subred** que nos permite extraer a partir de la dirección IP de una máquina, cuál es la dirección de la subred 

* Red de 3 ordenadores, sin configurar nada



## 1. Configuración de direcciones IP: comando ifconfig

ifconfig eth0 11.0.0.1 netmask 255.255.255.0



