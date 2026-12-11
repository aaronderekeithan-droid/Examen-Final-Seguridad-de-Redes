[Video de la demostración](ENLACE_DEL_VIDEO)

# Examen Final: Transferencia de zona DNS (AXFR)

Laboratorio aislado que muestra cómo un servidor DNS que permite transferencias de zona expone el inventario de nombres e IP de la red interna, y cómo se mitiga con configuración del servidor y filtrado en el router.

Aaron Hernandez - 20250800

## Topología

```mermaid
graph LR
  KALI[Kali 10.8.25.20] --- SW1[SW1-20250800]
  PC1[PC1 10.8.25.10] --- SW1
  SW1 --- R1[R1-20250800]
  R1 --- DNS[DNS 10.8.26.53]
```

![Topología](imagenes/topologia.png)

## Direccionamiento

| Equipo | Interfaz | IP |
|---|---|---|
| R1-20250800 | e0/0 | 10.8.25.1/24 |
| R1-20250800 | e0/1 | 10.8.26.1/24 |
| SW1-20250800 | vlan 1 | 10.8.25.2/24 |
| PC1 | eth0 | 10.8.25.10/24 |
| Kali | eth0 | 10.8.25.20/24 |
| DNS | eth0 | 10.8.26.53/24 |

## Antes

Conectividad y consulta normal funcionando.

![Antes](imagenes/antes.png)

## Ataque

Desde Kali, `dig axfr itla0800.lab @10.8.26.53` devuelve toda la zona con una sola consulta. Con ese inventario un atacante identifica correo, base de datos, VPN, RR.HH. y administración, y elige objetivos para phishing o fuerza bruta sin hacer escaneos ruidosos.

![Ataque](imagenes/ataque.png)

![Captura de la transferencia](imagenes/captura.png)

## Mitigación

- BIND, `allow-transfer { none; }`: el servidor rechaza toda transferencia de zona.
- R1, ACL `PROTEGE-DNS` en e0/0: solo el administrador (10.8.25.10) puede usar TCP/53 hacia el DNS. UDP/53 sigue permitido, por lo que las consultas normales no se afectan.

## Después

La transferencia ya no funciona y las consultas normales siguen respondiendo.

![Después](imagenes/despues.png)

![Contadores de la ACL](imagenes/acl.png)

## Estructura

- `configs/`: configuración de R1, SW1 y archivos de BIND del DNS.
- `imagenes/`: evidencias del antes, el ataque y el después.