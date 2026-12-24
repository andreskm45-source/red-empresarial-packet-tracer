# Red empresarial con sede central y sucursal (Cisco Packet Tracer)

Laboratorio de una red empresarial segmentada en VLAN, con enrutamiento entre VLAN, DHCP, DNS, servidor web, OSPF entre dos sedes, ACL para invitados y seguridad básica de acceso.

![Topología](capturas/01-topologia.png)

## Tecnologías aplicadas

- VLAN y enlaces troncales 802.1Q
- Inter-VLAN routing (*router-on-a-stick*)
- DHCP en ambos routers
- OSPF (área 0) sobre un enlace serial
- ACL extendida nombrada para la VLAN de invitados
- DNS y servidor web (HTTP)
- Access Point con SSID para invitados
- Port-security, SSH v2, contraseñas cifradas y banner de acceso

## Direccionamiento

| VLAN | Nombre | Red | Gateway | Sede |
|---|---|---|---|---|
| 10 | Administrativa | 192.168.10.0/24 | 192.168.10.1 | Central |
| 20 | Ventas | 192.168.20.0/24 | 192.168.20.1 | Central |
| 30 | Invitados | 192.168.30.0/24 | 192.168.30.1 | Central |
| 40 | Sucursal | 192.168.40.0/24 | 192.168.40.1 | Sucursal |
| 50 | Servidores | 192.168.50.0/24 | 192.168.50.1 | Central |

Enlace WAN (serial): `10.0.0.0/30` — R1 `10.0.0.1`, R2 `10.0.0.2`.

El servidor DNS (`192.168.50.6`) se entrega por DHCP. Las direcciones `192.168.50.1 - 192.168.50.15` están excluidas del DHCP para equipos con IP fija.

## Equipos

| Equipo | Modelo | Función |
|---|---|---|
| R1 `Sede-Central` | 2911 | Gateway de las VLAN 10/20/30/50, DHCP, OSPF, ACL |
| R2 `Sucursal` | 2911 | Gateway de la VLAN 40, DHCP, OSPF |
| SW-1 | 2960 | Acceso de la sede central, troncal a R1 |
| SW-2 | 2960 | Acceso de la sucursal, troncal a R2 |
| Web server / DNS server | Server-PT | VLAN 50 |
| Access Point | AP-PT | SSID de invitados en VLAN 30 |

## Política de la ACL `INVITADOS-IN`

Se aplica en `Gig0/0.30` en sentido entrada. Los invitados pueden:

1. Obtener IP por DHCP.
2. Consultar DNS y navegar al servidor web de la VLAN 50.
3. Salir hacia cualquier otro destino no interno (`permit ip any any`).

Se les bloquea el acceso a las VLAN 10, 20, 40 y 50 (salvo DNS/HTTP) y al enlace WAN.

## Pruebas realizadas

| Prueba | Resultado | Evidencia |
|---|---|---|
| Ping R1 → R2 por el enlace serial | 100 % | [captura](capturas/02-acl-y-ping-wan.png) |
| Vecino OSPF en estado FULL | Correcto | ver [documentación](docs/documentacion.md) |
| Web `www.empresa.local` desde Administración | Carga | [captura](capturas/04-web-desde-administracion.png) |
| Web `www.empresa.local` desde invitados (Wi-Fi) | Carga | [captura](capturas/03-web-desde-invitados.png) |
| Ping de invitados a VLAN internas | Bloqueado por la ACL | ver documentación |

## Estructura del repositorio

```
├── README.md
├── topologia/      archivo .pkt de Packet Tracer
├── configs/        configuración de R1, R2, SW1, SW2 y la página web
├── capturas/       evidencias
└── docs/           documentación detallada
```

## Cómo abrir el proyecto

Abre `topologia/proyecto_ospf1.pkt` con Cisco Packet Tracer 8.x.

> Las configuraciones de `configs/` tienen las contraseñas y hashes reemplazados por marcadores. Es un laboratorio académico.
