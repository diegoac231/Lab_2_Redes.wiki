## Retos Presentados
Retos   presentados   durante   el   desarrollo   de   la   práctica: Uno de los grandes retos durante la practica fue la parte de realizar los enlaces troncales, ya que creiamos que los estabamos haciendo bien, pero a la hora de verificar, las pcs que estaban en diferentes vlan no lograban conectarse entre si.

## Preguntas
### 3."Verifique que se haya asignado correctamente las direcciones IP a cada una de las interfaces NIC de los PCs. ¿Qué comando TCP/IP debeutilizar? Capture la verificación realizada."
* Comando a utlizar es "ipconfig"

![Pregunta 32](https://user-images.githubusercontent.com/125577841/229949148-b54aeb59-ed8e-48e5-82ab-5017d453fe41.png)

### 5."Verifique  que  se  hayan  creado  y  configurado  correctamente  las  VLANs.  ¿Qué  comando  CISCO  debe utilizar? Capture la verificación realizada."
* Comando a utilizar es "show vlan brief"

![Pregunta 55](https://user-images.githubusercontent.com/125577841/229951690-2a4eb4e3-f7aa-4c4d-b6f9-7c4e939bb893.png)


### 6. Verifique que haya conectividad entre las PCs pertenecientes a la misma VLAN. ¿Qué comandos TCP/IP debe utilizar? ¿Los PCs tienen conectividad con su puerta de enlace? ¿Por qué? ¿Existe conectividad entre PCs pertenecientes a VLAN distintas? ¿Por qué? Capture la verificación realizada.
* Comando a utilizar "ping" dirección IP de la otra pc
* Comando a utilizar "ping" PUERTA DE ENLACE

![Pregunta 3](https://user-images.githubusercontent.com/125577841/229949082-60613d75-69b0-4ca2-a662-737419b06206.png)

La conectividad de entre PCs pertenecientes a VLAN distintas depende de la configuracion del router.

### 8. Verifique  que el  protocolo  STP  esté  configurado.  ¿Qué  comando  CISCO  debe utilizar?¿Cuál  Switch  fue asignado como puente raíz?¿Por qué?Capture la verificación realizada.
*show spanning tree

![Pregunta 8](https://user-images.githubusercontent.com/125577841/229955954-e29b8432-9b96-42af-9f9a-27b2452d1900.png)

El switch asignado como puente raiz fue el 2, como se muestra acontinuacion es el de menor valor del root ID. Esto es debido ya que el puente raiz debe ser el mas proximo al router ya que puede ser la puerta de enlace y minimizar el trafico de la red.

### 9. Verifique que sea posible hacer Telnet desde un PCa los demás switches y al router R1. ¿Qué comando TCP/IP debe utilizar? Capture la verificación realizada.

* Comando a utilizar "do show run" para ver las conexiones telnet que tiene
* Comando a utilizar "Telnet (IP)" para manipular el switch o router desde otro pc 

#### Switch:
<img width="1362" alt="telnet switch 1" src="https://user-images.githubusercontent.com/78186138/229972317-b1c791a1-0aeb-4c32-9f0e-1472fa7fa9c8.png">


#### Router:
<img width="1507" alt="Telnet router" src="https://user-images.githubusercontent.com/78186138/229972374-4f0db878-ad22-4c19-a8a7-b711f9429cd8.png">



### 10. Analice el tráfico generado en la LAN al verificar la conectividad de un PC a otro y de un PC al gateway. Adicionalmente, entre dos PCs pertenecientes a VLANs distintas. Justifique su análisis utilizando capturas con el simulador deCisco Packet Tracer (vista simulación).


