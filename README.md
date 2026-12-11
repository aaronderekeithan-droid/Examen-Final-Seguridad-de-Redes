Link del video: https://youtu.be/kT855El-XS8

# Examen final de Seguridad de Redes — Transferencia de zona DNS

**Aaron Hernández · Matrícula 2025-0800 · Instituto Tecnológico de las Américas (ITLA)**

## Propósito del laboratorio

En esta práctica evalué qué información podía obtener un equipo de la red de usuarios al consultar el servidor DNS interno. Primero comprobé la conectividad y observé qué registros exponía la zona `itla0800.lab`. Después restringí las transferencias en BIND y apliqué un filtro en R1. La prueba final consistió en comprobar si, con ambos controles activos, un usuario todavía podía resolver un nombre de la zona.

## Topología

PC1 y el equipo atacante están conectados a SW1 en la red `10.8.25.0/24`. El servidor DNS se encuentra en `10.8.26.0/24`. Esta distribución hace que el tráfico de los clientes hacia el servidor atraviese R1, donde se aplica el filtro de red.

```mermaid
flowchart LR
    PC["PC1"] ---|"SW1 e0/1"| SW["SW1-20250800"]
    AT["Equipo atacante · Ubuntu Server"] ---|"SW1 e0/2"| SW
    SW ---|"SW1 e0/0 ↔ R1 e0/0"| R["R1-20250800"]
    R ---|"R1 e0/1 ↔ DNS eth0"| DNS["Servidor DNS · BIND"]
```

![Topología en PNETLab con los equipos, el nombre y la matrícula](imagenes/topologia.png)

El nodo identificado como **Kali** en el lienzo de PNETLab ejecutaba **Ubuntu Server 20.04** durante la demostración.

### Direccionamiento IP

| Equipo | Interfaz | Dirección IPv4 | Función |
|---|---|---|---|
| R1-20250800 | Ethernet0/0 | `10.8.25.1/24` | Puerta de enlace de los usuarios |
| R1-20250800 | Ethernet0/1 | `10.8.26.1/24` | Enlace al segmento del servidor DNS |
| SW1-20250800 | VLAN 1 | `10.8.25.2/24` | Administración del switch |
| PC1 | eth0 | `10.8.25.10/24` | PC de usuario |
| Ubuntu Server 20.04 | eth0 | `10.8.25.20/24` | Equipo atacante |
| Servidor DNS Linux | eth0 | `10.8.26.53/24` | Servidor BIND de la zona `itla0800.lab` |

## 1. Antes del ataque — Conectividad base

Desde PC1 ejecuté `ping 10.8.26.53` y recibí **cinco respuestas**. Esta prueba confirmó que PC1 podía llegar al servidor DNS a través del router y recibir tráfico de vuelta antes de aplicar la mitigación.

![Cinco respuestas al ping enviado desde PC1 hacia el servidor DNS](imagenes/antes.png)

## 2. Ataque — Información expuesta por el DNS

La configuración inicial permitía al equipo atacante solicitar una transferencia completa de la zona interna. La salida mostró **11 registros en la transferencia**, entre ellos varios registros de tipo A que relacionaban nombres internos con direcciones IPv4.

![Salida de la transferencia con los nombres e IP de la zona interna](imagenes/ataque.png)

| Nombre publicado | Dirección IPv4 | Información que aporta |
|---|---|---|
| `ns1.itla0800.lab` | `10.8.26.53` | Identifica el servidor de nombres de la zona |
| `mail.itla0800.lab` | `10.8.26.25` | Sugiere la dirección asociada al correo |
| `db.itla0800.lab` | `10.8.26.90` | Sugiere la ubicación de una base de datos |
| `rrhh.itla0800.lab` | `10.8.26.110` | Relaciona una dirección interna con Recursos Humanos |

Con estos datos, un atacante podría identificar equipos de interés antes de conocer sus direcciones. Por ejemplo, el nombre `db` orienta la atención hacia `10.8.26.90`. Confirmar que allí se ejecuta una base de datos requeriría una comprobación adicional.

### Evidencia de la transferencia en Wireshark

La captura se realizó sobre el enlace `e0/1` de R1. En la lista de paquetes aparecen la solicitud AXFR desde `10.8.25.20` hacia `10.8.26.53` y la respuesta del DNS en sentido inverso. Esta evidencia permite relacionar el intercambio de red con los registros que aparecen en la terminal.

![Solicitud AXFR y respuesta DNS capturadas en el enlace de R1](imagenes/captura.png)

## 3. Mitigación — Controles aplicados

### Control 1. Restringir las transferencias en BIND

En la definición de la zona `itla0800.lab` configuré la siguiente directiva:

```conf
allow-transfer { none; };
```

El laboratorio cuenta con un único servidor autoritativo, por lo que ningún equipo necesita recibir una copia completa de la zona. Esta directiva deshabilita las transferencias y permite mantener las consultas ordinarias de los usuarios.

### Control 2. Filtrar el acceso a TCP/53 en R1

Apliqué la lista de acceso extendida `PROTEGE-DNS` en **entrada sobre Ethernet0/0**, la interfaz de R1 que recibe el tráfico de la red de usuarios.

| Origen | Destino y tráfico | Acción |
|---|---|---|
| PC1 · `10.8.25.10` | `10.8.26.53`, TCP/53 | Permitir |
| Demás equipos del segmento | `10.8.26.53`, TCP/53 | Denegar y registrar coincidencias |
| Equipos del segmento | `10.8.26.53`, UDP/53 | Permitir |
| Tráfico IP restante | Otros destinos o servicios | Permitir |

Cada control cumple una función distinta. **R1 filtra las conexiones que pueden llegar al puerto TCP/53 del servidor. BIND decide si entrega una copia de la zona.** Por eso, aunque PC1 tenga permitido conectarse por TCP/53, la política de BIND también se aplica a ese equipo.

## 4. Después de la mitigación — Comprobación

Con ambos controles activos, repetí la solicitud desde el equipo atacante. La terminal mostró `host unreachable`. A continuación consulté el registro A de `www.itla0800.lab` desde el mismo equipo y el DNS devolvió **`10.8.26.80`**. En una misma pantalla se aprecia el fallo de la transferencia y el resultado correcto de la consulta ordinaria.

![Transferencia fallida y consulta normal de www.itla0800.lab resuelta correctamente](imagenes/despues.png)

En R1 comprobé los contadores con `show access-lists PROTEGE-DNS`. La salida muestra **dos coincidencias en la regla que deniega TCP/53** y **dos en la que permite UDP/53** hacia el servidor. Esto complementa la salida del cliente y muestra qué reglas procesaron el tráfico.

![Contadores de la ACL PROTEGE-DNS después de las pruebas](imagenes/acl.png)

## Archivos del laboratorio

| Recurso | Contenido |
|---|---|
| [Configuración de R1](configs/R1-20250800.txt) | Direccionamiento, interfaces y ACL final |
| [Configuración de SW1](configs/SW1-20250800.txt) | Configuración del switch de usuarios |
| [Configuración de la zona en BIND](configs/dns/named.conf.local.txt) | Declaración de la zona y política final de transferencia |
| [Registros de itla0800.lab](configs/dns/db.itla0800.lab.txt) | Nombres internos y direcciones configuradas |
| [Carpeta de imágenes](imagenes/) | Topología y evidencias del antes, la transferencia y el después |