# Introducción

* Ejercicios de evaluación y sus **soluciones** correspondientes al **bloque III de prácticas**: Enrutamiento IP, ARP, UDP y TCP

## Enunciado en PDF

* [Bloque-III-Practica.pdf](https://github.com/Obijuan/URJC-Gsyc-2018-Arquitectura-Internet/raw/master/wiki/2020-mayo/bloque-iii/Bloque-III-Practica.pdf)
* Escenario para Netgui: [escenario-test.zip](https://github.com/Obijuan/URJC-Gsyc-2018-Arquitectura-Internet/raw/master/wiki/2020-mayo/bloque-iii/escenario-test.zip)

# Soluciones

## Parte I: Enrutamiento IP

Descomprime el escenario disponible en el fichero [escenario-test.zip](https://github.com/Obijuan/URJC-Gsyc-2018-Arquitectura-Internet/raw/master/wiki/2020-mayo/bloque-iii/escenario-test.zip) y ábrelo con Netgui. Arranca todas las máquinas

1. Obtén las tablas de enrutamiento de TODAS las máquinas que estén configuradas e indica el comando que hay que usar. Adjunta pantallazos de los resultados en el terminal en todas las máquinas

* Sol: Para ver las tablas de encaminamiento usamos el comando **route**

El ordenador pc1 no está configurado (no tiene IP asignada)

```
pc2:~# route
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
20.20.20.128    *               255.255.255.128 U     0      0        0 eth0
default         20.20.20.213    0.0.0.0         UG    0      0        0 eth0
pc2:~#
```

```
pc3:~# route
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
30.30.30.0      *               255.255.255.0   U     0      0        0 eth0
default         30.30.30.14     0.0.0.0         UG    0      0        0 eth0
pc3:~#
```


