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

### 9. Verifique que sea posible hacer Telnet desde un PCa los demás switches y al router R1. ¿Qué comando TCP/IP debe utilizar? Capture la verificación realizada.

* Comando a utilizar "do show run" para ver las conexiones telnet que tiene
* Comando a utilizar "Telnet (IP)" para manipular el switch o router desde otro pc 

#### Switch:
<img width="1362" alt="telnet switch 1" src="https://user-images.githubusercontent.com/78186138/229972317-b1c791a1-0aeb-4c32-9f0e-1472fa7fa9c8.png">


#### Router:
<img width="1507" alt="Telnet router" src="https://user-images.githubusercontent.com/78186138/229972374-4f0db878-ad22-4c19-a8a7-b711f9429cd8.png">



### 10. Analice el tráfico generado en la LAN al verificar la conectividad de un PC a otro y de un PC al gateway. Adicionalmente, entre dos PCs pertenecientes a VLANs distintas. Justifique su análisis utilizando capturas con el simulador deCisco Packet Tracer (vista simulación).

Al analizar el tráfico que genera un computador para verificar la conectividad a otro, se puede ver que al momento de enviar el mensaje “Ping (Y el ip del otro computador)” se genera un mensaje de color negro.

<img width="834" alt="Screenshot 2023-04-04 at 10 08 05 PM" src="https://user-images.githubusercontent.com/78186138/229973410-06f5d654-d73f-4811-8211-a013ca77213e.png">

Este es enviado al primer switch, pues es a lo único que está conectado directamente el PC.

<img width="380" alt="Screenshot 2023-04-04 at 10 08 16 PM" src="https://user-images.githubusercontent.com/78186138/229973467-b9a3946d-1ac6-47a3-a752-f7d082c16063.png">

Este primer switch examina cual próximo switch contiene la PC con la ip ingresada en la primera PC.

<img width="348" alt="Screenshot 2023-04-04 at 10 08 29 PM" src="https://user-images.githubusercontent.com/78186138/229973511-1618cbbb-8904-45df-afe0-26734f767497.png">

Y a esta llega el mensaje y finalmente este segundo switch envía el mensaje al PC correspondiente y este devuelve el mensaje.

<img width="385" alt="Screenshot 2023-04-04 at 10 08 39 PM" src="https://user-images.githubusercontent.com/78186138/229973560-ad24a49a-1a54-46bb-af77-849dcc9e008d.png">

El mensaje pasa por los dos switches entre las PC’s comunicándose, para llegar otra vez a la primera PC y esta logro verificar conectividad y a su vez se midió el tiempo que tardo el mensaje en realizar ese recorrido.

<img width="169" alt="Screenshot 2023-04-04 at 10 33 56 PM" src="https://user-images.githubusercontent.com/78186138/229974699-4d9e9b83-24b4-4876-87cf-765f64ddea6b.png">

### Conexión con el gateway:

Al analizar el tráfico que genera un computador para verificar la conectividad con su gateway, se puede ver que al momento de enviar el mensaje “Ping (Y la dirección del gateway)” se genera un mensaje de color negro.

<img width="789" alt="Screenshot 2023-04-04 at 10 27 22 PM" src="https://user-images.githubusercontent.com/78186138/229974380-4eebb314-e229-47f5-8c45-c69e6a533021.png">

Este es enviado al primer switch, pues es a lo único que está conectado directamente el PC.

<img width="380" alt="Screenshot 2023-04-04 at 10 08 16 PM" src="https://user-images.githubusercontent.com/78186138/229974440-b0025fc6-4f90-4460-8d12-6b395c30ca94.png">

Este primer switch examina cual próximo switch contiene la dirección del Gateway y en este caso es el otro switch.

<img width="303" alt="Screenshot 2023-04-04 at 10 27 45 PM" src="https://user-images.githubusercontent.com/78186138/229974479-3fdb7f4d-f0ed-49a6-8739-c85c62d8b322.png">

El mensaje llega al router, el cual tiene esa dirección ip, la del Gateway y este devuelve el mensaje por el mismo camino.

<img width="240" alt="Screenshot 2023-04-04 at 10 27 56 PM" src="https://user-images.githubusercontent.com/78186138/229974561-4cb8cba6-5423-4b52-832b-42c06908e811.png">

El mensaje pasa por los dos switches, para llegar otra vez a la primera PC y esta logró verificar conectividad y a su vez se midió el tiempo que tardo el mensaje en realizar ese recorrido.

<img width="169" alt="Screenshot 2023-04-04 at 10 33 56 PM" src="https://user-images.githubusercontent.com/78186138/229974699-4d9e9b83-24b4-4876-87cf-765f64ddea6b.png">






