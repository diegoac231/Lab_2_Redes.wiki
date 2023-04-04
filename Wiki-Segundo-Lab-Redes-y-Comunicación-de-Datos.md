#### Autores:
* Felipe Alejandro Mendoza N.
* Diego Avila C.
* Valentina Rodriguez

## Introducción
En esta Wiki se describira y explicara la Configuración y simulación de una Red LAN con la topologia dada.

## Contrucción cableado estructurado y configuración inicial
Lo primero que hicimos fue colocar 3 switches CISCO Serie 2960, 6 PCs y un router Cisco 2811 en la ventana lógica de Cicsco Packet Tracer. Después hicimos las respectivas conexiones tal y como la actividad nos pedía. Ya con todos los dispositivos conectados configuras las direcciones IP, las máscaras de subred y la puerta de enlace predeterminada (Default Gateway) para cada PC según las características proporcionadas.  Ya con las PCs configuradas, empezamos con las creaciones de las VLANs, primero configuramos la VLAN 99 (el cual es la VLAN nativa), le asignamos su dirección IP, mascara de subred y la puerta de enlace predeterminada: 

* Dirección IP VLAN 99 switch 1: 172.164.99.2 
* Mascara de subred: 255.255.255.0
* Default Gateway: 172.164.99.1

* Dirección IP VLAN 99 switch 2: 172.164.99.3
* Mascara de subred: 255.255.255.0
* Default Gateway: 172.164.99.1

* Dirección IP VLAN 99 switch 3: 172.164.99.4
* Mascara de subred: 255.255.255.0
* Default Gateway: 172.164.99.1

Después de esto, se configuró las VLANs 10, 15 y 30 en los puertos correspondientes de los switches. 
* F0/1-5: VLAN 99 (NATIVA)
* F0/6-9: VLAN 30 (TECNOLOGIA)
* F0/10-12: VLAN 15 (MARKETING)
* F0/13-24: VLAN 10 (TESORERIA)

## Explicación de la creación VLANs
* Switch> enable
* Switch# configure terminal
* Switch(config)# vlan 30 
* Switch(config-vlan)# name Tecnología
* Switch(config-vlan)# exit
(así para todas las VLANs en todos los switch)
Para la VLAN 99:
* Switch> enable
* Switch# configure terminal
* Switch(config)# interface vlan 99
* Switch(config-if)# ip address 172.164.2  255.255.255.0
* Switch(config-if)# no shutdown
* Switch(config-if)# exit
* Switch(config)# ip default-gateway 172.164.99.1
(así en todos los switch)

Configurar las VLANs para cada puerto (ejemplo con switch 1):
* Switch# configure terminal
* Switch(config)#interface range f0/6-9
* Switch(config-if-range)# switchport mode access
* Switch(config-if-range)# switchport access vlan 30
* Switch(config-if-range)# exit
* Switch(config)# interface range f0/10-12
* Switch(config-if-range)# switchport mode access
* Switch(config-if-range)# switchport access vlan 15
* Switch(config-if-range)# exit
* Switch(config)# interface range f0/13-24
* Switch(config-if-range)# switchport mode access
* Switch(config-if-range)# switchport access vlan 10
* Switch(config-if-range)# exit
* Switch(config)# interface range f0/1-5
* Switch(config-if-range)# switchport trunk encapsulation dot1q
* Switch(config-if-range)# switchport mode trunk
* Switch(config-if-range)# switchport trunk native vlan 99
* Switch(config-if-range)# switchport trunk allowed vlan 10,15,30,99
* Switch(config-if-range)# exit
* Switch(config)# interface f0/1
* Switch(config-if)# switchport trunk encapsulation dot1Q
* Switch(config-if)# switchport mode trunk
* Switch(config-if)# switchport trunk allowed vlan 10,15,30,99
* Switch(config-if)# exit
* Switch(config)# interface f0/2
* Switch(config-if)# switchport trunk encapsulation dot1Q
* Switch(config-if)# switchport mode trunk
* Switch(config-if)# switchport trunk allowed vlan 10,15,30,99
* Switch(config-if)# exit
(así en cada switch)

## Configuración final a los routers
Ahora configuramos el router: 
* Router> enable
* Router# configure terminal
* Router(config)# interface f0/1
* Router(config-if)# ip address 172.164.99.1 255.255.255.0
* Router(config-if)# no shutdown
* Router(config-if)# exit

Creamos las sub interfaces en el router:
* Router(config)# interface f0/1.30
* Router(config-subif)# description VLAN 30 - Tecnologia
* Router(config-subif)# encapsulation dot1Q 30
* Router(config-subif)# ip address 192.168.10.1 255.255.255.0
* Router(config-subif)# exit 
(así con cada VLAN)
Y por ultimo colocamos:
* Router(config)#ip routing

## Retos Presentados
Retos   presentados   durante   el   desarrollo   de   la   práctica: Uno de los grandes retos durante la practica fue la parte de realizar los enlaces troncales, ya que creiamos que los estabamos haciendo bien, pero a la hora de verificar, las pcs que estaban en diferentes vlan no lograban conectarse entre si.

