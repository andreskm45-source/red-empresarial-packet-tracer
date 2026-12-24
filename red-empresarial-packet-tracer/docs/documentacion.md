# Documentación del proyecto

## 1. Objetivo

Diseñar e implementar una red segmentada para una empresa con una sede central y una sucursal, que incluya enrutamiento dinámico, servicios de red y control de acceso para invitados.

## 2. Topología

![Topología](../capturas/01-topologia.png)

- **Sede central:** R1 conectado por troncal 802.1Q a SW-1. Cuatro VLAN: Administrativa (10), Ventas (20), Invitados (30) y Servidores (50).
- **Sucursal:** R2 conectado por troncal a SW-2 con la VLAN 40.
- **WAN:** enlace serial 10.0.0.0/30 entre R1 (DTE) y R2 (DCE, `clock rate 2000000`).

## 3. Conexiones principales

| Origen | Puerto | Destino | Puerto | Tipo |
|---|---|---|---|---|
| R1 | Gig0/0 | SW-1 | Gig0/1 | Troncal |
| R1 | Se0/0/0 | R2 | Se0/0/0 | Serial |
| R2 | Gig0/0 | SW-2 | Gig0/1 | Troncal |
| SW-1 | Fa0/1 - Fa0/2 | PC VLAN 10 | Fa0 | Acceso |
| SW-1 | Fa0/3 - Fa0/4 | PC VLAN 20 | Fa0 | Acceso |
| SW-1 | Fa0/5 - Fa0/6 | Access Point | Port 0 | Acceso VLAN 30 |
| SW-1 | Fa0/7 - Fa0/8 | Servidores | Fa0 | Acceso VLAN 50 |
| SW-2 | Fa0/1 - Fa0/3 | PC VLAN 40 | Fa0 | Acceso |

## 4. Configuración por funciones

### 4.1 VLAN y enrutamiento entre VLAN
Los switches llevan los puertos de acceso en su VLAN y un troncal permitido para las VLAN 10, 20, 30, 40 y 50. Cada router usa una subinterfaz por VLAN con `encapsulation dot1Q <id>`.

### 4.2 DHCP
R1 reparte direcciones para las VLAN 10, 20, 30 y 50; R2 para la VLAN 40. Cada pool entrega gateway y servidor DNS.

### 4.3 OSPF
Proceso en área 0 en ambos routers, con `network` para el enlace WAN y para cada LAN. Los IDs de proceso son distintos (1 y 2) porque son de significado local.

### 4.4 ACL de invitados
Ver `configs/R1-Sede-Central.txt`. La ACL va en entrada en `Gig0/0.30` para filtrar lo más cerca del origen.

### 4.5 Seguridad
- Contraseñas cifradas (`service password-encryption`, `enable secret`).
- SSH v2 en las líneas VTY.
- Port-security con MAC sticky (máximo 2) en puertos de acceso.
- Puertos no usados en `shutdown` en SW-1.
- Banner de acceso.

## 5. Pruebas

1. `ping 10.0.0.2` desde R1: 5/5 exitosos ([captura](../capturas/02-acl-y-ping-wan.png)).
2. `show ip ospf neighbor`: vecino 2.2.2.2 en `FULL`.
3. `show ip route`: rutas `O` hacia las redes remotas en ambos routers.
4. Navegador en un PC de Administración: [captura](../capturas/04-web-desde-administracion.png).
5. Navegador en el laptop invitado: [captura](../capturas/03-web-desde-invitados.png).
6. Ping de invitados a las VLAN internas: bloqueado (verificar con `show access-lists`).

## 6. Problemas encontrados y soluciones

| Problema | Causa | Solución |
|---|---|---|
| No había ping entre sede y sucursal aunque OSPF estaba en `FULL` | OSPF no anunciaba las LAN: faltaban los comandos `network` | Agregar `network` de cada LAN en ambos routers |
| Aparecía una ruta `O* 0.0.0.0/0` por Gig0/0 | OSPF activado en la interfaz física de la troncal | Quitar `ip ospf ... area 0` de Gig0/0 |
| `Host Name Unresolved` al abrir `www.empresa.local` | Los equipos no recibían el servidor DNS por DHCP | Agregar `dns-server` a cada pool |
| El registro DNS no coincidía con la IP del servidor | IP distinta entre el registro A y el servidor | Corregir el registro A |

## 7. Mejoras posibles

- Asignar IP de administración a los switches (VLAN de gestión) para poder usar SSH en ellos.
- Eliminar el proceso `router ospf 1` vacío que quedó en R2.
- Corregir el texto del banner (`PEROSONAL` → `PERSONAL`) en los routers.
- Agregar una VLAN de gestión y deshabilitar los puertos no usados en SW-2.
- Probar una ACL reflexiva o `established` para tráfico de retorno.
