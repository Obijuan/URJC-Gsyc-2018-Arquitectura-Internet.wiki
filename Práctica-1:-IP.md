# Configuración de direcciones IP: ifconfig

* Arranca NetGUI
* Crea la siguiente red, donde pc1, pc2, pc3 y pc4 son ordenadores y r1 es un *router*

![](https://github.com/Obijuan/URJC-Gsyc-2018-Arquitectura-Internet/raw/master/wiki/p1-ip/escenario-p1-1.png)

* Guarda la configuración de la red con Archivo/Guardar. Elije como nombre **p1-escenario1** (sin espacio)
* Arranca los ordenadores y el encaminador, de uno en uno. **Espera a que una máquina termine completamente de arrancar antes de encender la siguiente**. Los *hubs* son elementos pasivos que no hay que arrancar

1. Comprueba la configuración de la red de cada una de las máquinas y en el encaminador mediante el comando *ifconfig*. ¿Qué interfaces de red tienen configuradas cada una de ellas, y qué dirección IP tiene configurada cada interfaz?

2. Asigna las direcciones IP a las interfaces de red de las máquinas y el router, con el comando ifconfig, de la siguiente forma:  
    * Como netmask usa en todos los casos 255.255.255.0
    * A todas las interfaces conectadas al hub1 asígnales una dirección que empiece por 140.0.1, como por ejemplo la 140.0.1.1
    * A todas las interfaces conectadas al hub2 asígnales una dirección que empiece por 140.0.2, como por ejemplo la 140.0.2.1

(TODO)


# Configuración de direcciones IP mediante ficheros de configuración

(TODO)