![](https://github.com/Obijuan/URJC-Gsyc-2018-Arquitectura-Internet/raw/master/wiki/2020-2021-Ej-Evaluacion/P1/Portada/Portada.png)

### Marzo de 2021
### Profesores: Felipe Ortega y Juan González
-----

## Contenido

1. [Análisis de ficheros de captura de tráfico](#1-analisis-de-ficheros-de-captura-de-tr%C3%A1fico)  
2. [Generación de tráfico Ethernet y análisis de la captura de tráfico](#2-generaci%C3%B3n-de-tr%C3%A1fico-ethernet-y-an%C3%A1lisis-de-la-captura-de-tr%C3%A1fico)

# Ejercicios de Evaluación. P1: Protocolos y Ethernet

* ✈️ **Envío**: El envío se realizará a través del espacio de entrega habilitado en el apartado **Evaluación** de la página de la asignatura en Aula Virtual.

* 🔧️ **Herramientas software**: Utiliza NetGUI, Wireshark así como las herramientas Linux que se han ido introduciendo en las Prácticas 0 y 1 para contestar las preguntas de cada apartado.

* 📄️ **Formato**: Puedes enviar tus respuestas en un fichero de procesador de textos (LibreOffice
  u OpenOffice) o en formato PDF. También es válido componer un documento con una herramienta
  de notas para tables, siempre que el envío se realice **en formato PDF**.

* ⚠️ **Advertencia**: Incluye claramente en el documento de tu respuesta tus datos personales, así como **toda la información solicitada** en
  cada pregunta (pantallazos, comandos, justificaciones, etc.). De lo contrario, la respuesta no puntuará.

* 🗓️ **Fecha tope de entrega**: *xxxxx-xxx-xxxx*.

### Descargas

* **Guión de la práctica en PDF**: TODO (opcional) (es lo mismo de esta wiki)

Ficheros que debes **descargar** para realizar los ejercicios:

* **Captura 1**: [evp1-captura1.cap](https://github.com/Obijuan/URJC-Gsyc-2018-Arquitectura-Internet/raw/master/wiki/2020-2021-Ej-Evaluacion/P1/Download/evp1-captura1.cap)
* **Escenario de red**: lab-p1.zip

## 1. Analisis de ficheros de captura de tráfico

**Abre** el fichero de captura con [wireshark](https://www.wireshark.org/) y **responde** a las siguientes preguntas:

1. ¿Cuantas tramas se han capturado en total?  

2. Accede a la trama capturada a los **14.711630** segundos. Indica qué **protocolos**
se usan y a **qué nivel** de la **arquitectura TCP/IP** corresponden

3. Seguimos con la misma trama anterior, capturada a los **14.711630** segundos y
responde a las siguientes preguntas:   
  * 3.1: ¿Cuantos bytes se envía por el cable físico? (Sin contar el preámbulo y el CRC)  
   
* 3.2. ¿Y contando el CRC?

* 3.3. ¿Cuantos bytes tiene la cabecera del protocolo Ethernet?  

* 3.4. ¿Cuántos bytes tiene la cabecera del protocolo IP? (si lo usa)  

* 3.5. ¿Cuántos bytes tiene la cabecera del protocolo TCP? (si lo usa)  

4. Usando la misma trama anterior, responde las siguientes preguntas:  

  * 4.1: ¿Cuál es la dirección física de la máquina que recibe la trama?  
    
  * 4.2: ¿Cuá es la dirección física de la máquina que envía la trama?  
   
  * 4.3: ¿Cuál es el valor del campo *Type* de esta trama ethernet?  

5. Analiza **todas** las tramas y escribe todos los protocolos diferentes que veas que se  
están usando, y clasifícalos segun  niveles según la **arquitectura TCP/IP**  


6. Analiza la trama número 8

* 6.1: ¿Cuántos dato útiles (bytes) se transportan en el protocolo  
de último nivel?  
  
* 6.2: ¿Qué mensaje se está enviando?  

7. Analiza todas las tramas. Localiza todas las máquinas que hay e indica para cada una de ellas su **dirección física** y su **dirección de red**

## 2. Generación de tráfico Ethernet y análisis de la captura de tráfico

**Abre el escenario** proporcionado con **NetGUI**. Se trata de un escenario que **ya está configurado**, y que sólo contiene un único ordenador: pc1

1. **Completa el escenario** para que sea igual al mostrado en la figura, PERO cambia el nombre del PC **xxx** por **tus iniciales**. Así, si tu nombre fuese Antonio Gonzalez Martínez este PC debería llamarse **agm**. **No arranques** ninguna máquina hasta que no termines de hacer el dibujo. Una vez finalizado haz una **captura de pantalla** de NETGUI con tu escenario y **adjúntala** somo solución a este apartado

![](https://github.com/Obijuan/URJC-Gsyc-2018-Arquitectura-Internet/raw/master/wiki/2020-2021-Ej-Evaluacion/P1/Images/Ej2-01.png)

---------------

**Arranca NetGUI** y desde al opción **File/Open** abre la carpeta **lab-p1**. Se te cargará un **escenario** que tiene sólo un ordenador: pc1. **Añade** el resto de elementos que se muestran en este **diagrama** (usando exactamente los mismos nombres)

![](https://github.com/Obijuan/URJC-Gsyc-2018-Arquitectura-Internet/raw/master/wiki/p1-ethernet/netgui-01.png)

**No arranques** ninguna máquina hasta que no termines de hacer el dibujo. **Guárdalo** (File/Save)

Este escenario **ya está configurado**, de forma que al arrancar las máquinas, se podrán comunicar entre ellas. En las siguientes prácticas aprenderemos a realizar esta configuración nosotros, pero para esta práctica partiremos de uno ya configurado

**Arranca** cada uno de los PCs y el **router**, de uno en uno, esperando que termine de arrancar una máquina para arrancar la siguiente. Observarás que el icono de las máquinas aparece ahora con **dos triángulos azules**, que indican que las máquinas están **ejecutándose**. Al arrancar las máquinas se **configuran** con una **dirección de nivel de red**, una **dirección IP**. El protocolo IP será objeto de estudio del tema siguiente.

1. Consulta las **direcciones Ethernet** que hay configuradas en cada una de las **interfaces** de las máquinas. Para ello ejecuta el comando **ifconfig**. Ten en cuenta que en **r1** tiene dos interfaces: **eth0** y **eth1**. Apunta las **direcciones Ethernet** de cada **interfaz** y dispositivo.

2. **Inicia** una captura en pc3 y otra en pc4. Para ello ejecuta los siguientes comandos

En **pc3**:

```
pc3:~# tcpdump -i eth0 -s 0 -w /hosthome/pc3.cap
```

En **pc4:**

```
pc4:~# tcpdump -i eth0 -s 0 -w /hosthome/pc4.cap
```

Ahora vas a **generar tráfico** de la siguiente forma: **pc1** va a enviar una **trama Ethernet** a **pc2** y pc2 va a responder. Para ello **ejecuta en pc1**:

```
pc1:~# arping -c 1 00:07:e9:22:22:22
```

Donde:

* La **dirección Ethernet** que estamos utilizando (00:07:e9:22:22:22) es la **dirección Ethernet** destinataria de las tramas, en este caso la de **pc2**.

* La opción -c 1 hace que *arping* envı́e un **único paquete** a la máquina pc2 y que ésta le responda

Interrumpe las capturas pulsando *Ctrl+C* en cada una de las ventanas de **pc3** y **pc4**

**Analiza** las **tramas Ethernet** que aparecen en ambas capturas. Para cada paquete indica:  

(a) Dirección Ethernet origen  

(b) Dirección Ethernet destino  

(c) ¿Qué ocurre en la captura de pc4?  

(d) ¿Qué crees que se hubiera capturado en las interfaces de pc1(eth0), pc2(eth0), r1(eth0), r1(eth1) y
pc5(eth0) si hubiéramos arrancado también tcpdump en dichas interfaces? ¿Por qué?  

(e) Indica qué máquinas reciben la primera trama capturada y qué máquinas la procesan y se la entregan al
protocolo de nivel superior

(f) Indica qué máquinas reciben la segunda trama capturada y qué máquinas la procesan y se la entregan al
protocolo de nivel superior

(g) Si la primera trama llevara como dirección destino **ff:ff:ff:ff:ff:ff** indica qué máquinas recibirı́an dicha trama y qué máquinas se la entregarı́an al protocolo de nivel superior

3. Supón qué ocurrirı́a si se enviara una trama Ethernet de pc4 a pc5 y se capturara el tráfico en las siguientes
interfaces: pc1(eth0) y r1(eth1). Realiza la prueba y comprueba si tus suposiciones son ciertas

4. Supón qué ocurrirı́a si se enviara una trama Ethernet de pc1 a pc4 y se capturara el tráfico en pc2(eth0) y en
pc5(eth0). Realiza la prueba y comprueba si tus suposiciones son ciertas

