\# Small Office Network



Laboratorio de redes empresariales pequeñas en Cisco Packet Tracer, con segmentación lógica mediante VLAN y enrutamiento inter-VLAN mediante router-on-a-stick.



\## Topología



!\[Topología de red](screenshots/topology.png)



\- Router Cisco 1941

\- Switch Cisco 2960-24TT

\- Tres estaciones de trabajo



\## Direccionamiento IP



| VLAN | Departamento | Red | Gateway |

|---|---|---|---|

| 10 | Administración | 192.168.10.0/24 | 192.168.10.1 |

| 20 | Ventas | 192.168.20.0/24 | 192.168.20.1 |

| 30 | Soporte | 192.168.30.0/24 | 192.168.30.1 |



\## Implementación



\- Puertos access asignados a las tres VLAN.

\- Enlace trunk con encapsulación IEEE 802.1Q.

\- Subinterfaces del router para comunicación inter-VLAN.

\- Direccionamiento IPv4 estático.

\- Validación y diagnóstico mediante ping e ipconfig.



\## Cómo ejecutar el laboratorio



1\. Descargar \[network-topology.pkt](topology/network-topology.pkt).

2\. Abrirlo con Cisco Packet Tracer 8.2.1 o una versión compatible.

3\. Desde PC0, abrir Desktop > Command Prompt y ejecutar:



```text

ping 192.168.10.1

ping 192.168.20.10

ping 192.168.30.10

```



La validación final obtuvo cuatro respuestas de cuatro en cada destino.



\## Configuraciones



\- \[Router](configs/router-config.txt)

\- \[Switch](configs/switch-config.txt)



\## Diagnóstico de conectividad



En una copia del laboratorio se introdujo una puerta de enlace incorrecta en PC0. Se aisló la falla con pruebas de ping e ipconfig, se restauró el gateway correcto y se comprobó la recuperación de la conectividad.



\## English summary



A small office network built in Cisco Packet Tracer using three VLANs, 802.1Q trunking and router-on-a-stick. The project demonstrates network segmentation, inter-VLAN routing, connectivity testing and troubleshooting an incorrect default gateway.

