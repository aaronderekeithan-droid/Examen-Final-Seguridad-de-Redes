Link del video: https://youtu.be/kT855El-XS8

Examen final de Seguridad de Redes | Transferencia de zona DNS

Aaron Hernández · Matrícula 2025-0800 · Instituto Tecnológico de las Américas (ITLA)

Propósito

En este laboratorio de PNETLab evalué qué información podía obtener un equipo de la red de usuarios al consultar el DNS interno. Comparé una consulta ordinaria, que devuelve la dirección de un nombre concreto, con una transferencia completa de la zona itla0800.lab (AXFR). Después apliqué controles en el servidor y en el router y comprobé que los usuarios todavía podían resolver nombres.

Topología y direccionamiento

PC1 y el equipo atacante comparten la red 10.8.25.0/24. El servidor DNS está en la red 10.8.26.0/24, por lo que las solicitudes desde ambos clientes atraviesan R1. Esa separación permite filtrar en el router el tráfico dirigido al DNS.

flowchart LR
    PC["PC1"] ---|e0/1 de SW1| SW["SW1-20250800"]
    AT["Atacante · Ubuntu Server"] ---|e0/2 de SW1| SW
    SW ---|e0/0 a e0/0| R["R1-20250800"]
    R ---|e0/1 a eth0| DNS["DNS · BIND"]



El nodo rotulado Kali en el lienzo de PNETLab ejecutaba Ubuntu Server 20.04 durante la demostración.

Equipo

Interfaz

Dirección IPv4

Función

R1-20250800

e0/0

10.8.25.1/24

Puerta de enlace de la red de usuarios

R1-20250800

e0/1

10.8.26.1/24

Enlace hacia el servidor DNS

SW1-20250800

VLAN 1

10.8.25.2/24

Administración del switch

PC1

eth0

10.8.25.10/24

PC de usuario

Ubuntu Server 20.04

eth0

10.8.25.20/24

Equipo atacante

Servidor DNS

eth0

10.8.26.53/24

Servidor autoritativo de itla0800.lab

1. Conectividad antes del ataque

Desde PC1 ejecuté ping 10.8.26.53 y recibí cinco respuestas. Con esta prueba confirmé que el tráfico llegaba desde la red de usuarios hasta el servidor y que las respuestas regresaban a PC1.



2. Transferencia de zona e información expuesta

La configuración inicial de BIND permitía al equipo atacante obtener una copia de la zona. La salida de la transferencia indica 11 registros recibidos. Entre ellos aparecen registros A que relacionan nombres internos con direcciones IPv4.



Nombre publicado

Dirección IPv4

Información que sugiere

mail.itla0800.lab

10.8.26.25

Posible servidor de correo

db.itla0800.lab

10.8.26.90

Posible base de datos

rrhh.itla0800.lab

10.8.26.110

Equipo asociado a Recursos Humanos

Un atacante podría usar esos nombres para decidir qué sistemas investigar primero. El registro de db, por ejemplo, revela una dirección asociada a esa función. Confirmar que allí se ejecuta una base de datos requeriría evidencia adicional.

Evidencia en Wireshark

La captura del enlace e0/1 de R1 muestra la solicitud AXFR desde 10.8.25.20 hacia 10.8.26.53 y la respuesta en sentido inverso. La captura de red identifica a los participantes y la salida de la terminal permite leer el inventario recibido.



3. Mitigación en BIND y R1

Control

Configuración aplicada

Efecto

Servidor DNS

allow-transfer { none; }; en la definición de itla0800.lab

BIND deshabilita las transferencias de esta zona. El laboratorio tiene un único servidor autoritativo.

Router R1

ACL PROTEGE-DNS en entrada sobre e0/0

Permite a PC1 (10.8.25.10) usar TCP/53 hacia el DNS y descarta ese tráfico desde los demás equipos del segmento. UDP/53 permanece permitido.

Los controles actúan en puntos distintos. R1 decide qué conexiones TCP llegan al servidor. Si una conexión procede de PC1 y pasa el filtro del router, BIND sigue aplicando su propia política para determinar si entrega la zona.

4. Comprobación después de la mitigación

Con los controles activos, repetí la solicitud de transferencia desde el equipo atacante. La terminal mostró host unreachable. A continuación consulté el registro A de www.itla0800.lab desde el mismo equipo y el DNS devolvió 10.8.26.80. La segunda prueba confirma que la resolución ordinaria por UDP seguía funcionando.



En R1, la salida de show access-lists PROTEGE-DNS muestra dos coincidencias en la regla que deniega TCP/53 y dos coincidencias en la que permite UDP/53. Estos contadores complementan la evidencia del cliente y permiten identificar qué reglas procesaron el tráfico.



Archivos del laboratorio

Configuración final de R1 y configuración final de SW1.

Definición de la zona en BIND y registros de itla0800.lab.

Capturas de la topología y las pruebas.