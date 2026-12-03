# Laboratorio DHCP en Windows Server 2022

Laboratorio práctico de **DHCP** integrado con **Active Directory** y **DNS** en un entorno virtual (VirtualBox). Cubre desde la instalación del servicio hasta la copia de seguridad, la restauración y el diagnóstico de fallos.

*English: Hands-on DHCP lab on Windows Server 2022 integrated with Active Directory and DNS: scopes, reservations, dynamic DNS, MAC filtering, delegation, backup/restore and troubleshooting.*

## Objetivo

Automatizar la asignación de direcciones IP en una red interna, mantener IP fijas para equipos concretos mediante reservas, integrar el servicio con DNS y Active Directory, y saber recuperar y diagnosticar el servicio cuando falla.

## Entorno

| Componente | Detalle |
|---|---|
| Servidor | Windows Server 2022 (`SRV-AD01`): AD DS, DNS y DHCP |
| Cliente | Windows 10 Pro (`CLIENTE-W10`), unido al dominio `ad.lab.test` |
| Red del laboratorio | Red interna de VirtualBox `192.168.50.0/24` |
| Ámbito DHCP | `192.168.50.100` – `192.168.50.200` |
| Internet | El cliente tiene un segundo adaptador en NAT, independiente del DHCP del laboratorio |

## Topología

```mermaid
flowchart LR
  subgraph R["Red interna 192.168.50.0/24"]
    S["SRV-AD01<br/>AD DS · DNS · DHCP<br/>192.168.50.10"]
    C["CLIENTE-W10<br/>reserva 192.168.50.110"]
  end
  C -- "DORA (DHCP)" --> S
  C -- "consultas DNS" --> S
  C -. "solo internet" .-> N["Red NAT de VirtualBox"]
```

## Conceptos clave

El cliente obtiene su configuración de red en 4 pasos (**DORA**): *Discover, Offer, Request, Acknowledge*.

| Concepto | Significado |
|---|---|
| Ámbito (scope) | Rango de direcciones IP que el servidor puede repartir |
| Concesión (lease) | Tiempo durante el cual el cliente conserva su IP |
| Exclusión | Direcciones del rango que no se reparten |
| Reserva | IP fija para un equipo concreto, identificado por su MAC |
| Opciones | Datos extra que recibe el cliente: DNS, dominio, puerta de enlace |
| APIPA (`169.254.x.x`) | IP que se asigna el cliente cuando no encuentra ningún servidor DHCP |

## Prácticas realizadas

### 1. Instalación, autorización y ámbito

Instalación del rol, autorización del servidor en Active Directory y creación del ámbito con sus opciones. No se configura puerta de enlace porque la red interna no tiene router.

```powershell
Install-WindowsFeature DHCP -IncludeManagementTools
Add-DhcpServerSecurityGroup
Restart-Service DHCPServer
Add-DhcpServerInDC

Add-DhcpServerv4Scope -Name "LAB" -StartRange 192.168.50.100 -EndRange 192.168.50.200 `
  -SubnetMask 255.255.255.0 -LeaseDuration 8.00:00:00

Set-DhcpServerv4OptionValue -ScopeId 192.168.50.0 -DnsServer 192.168.50.10 -DnsDomain "ad.lab.test"
```

Con el cliente en modo automático se renovó la IP solo en el adaptador de la red interna:

```
ipconfig /release "Ethernet"
ipconfig /renew "Ethernet"
```

![Ámbito LAB y sus opciones](capturas/01-ambito.png)

![Concesión activa del cliente vista desde el servidor](capturas/02-concesion-servidor.png)

**Resultado:** el cliente recibió `192.168.50.100` con servidor DHCP y DNS `192.168.50.10` y una concesión de 8 días.

### 2. Exclusión, reserva y duración de la concesión

Exclusión del rango `.190`–`.200` para dispositivos con IP fija y reserva de `192.168.50.110` para el cliente, identificado por su MAC. La reserva debe estar dentro del rango del ámbito.

```powershell
Add-DhcpServerv4ExclusionRange -ScopeId 192.168.50.0 -StartRange 192.168.50.190 -EndRange 192.168.50.200

Add-DhcpServerv4Reservation -ScopeId 192.168.50.0 -IPAddress 192.168.50.110 `
  -ClientId "08-00-27-2A-8C-95" -Name "CLIENTE-W10" -Description "Cliente Windows 10"

Get-DhcpServerv4Lease -ScopeId 192.168.50.0
```

También probé a cambiar la duración de la concesión y a restaurarla:

```powershell
Set-DhcpServerv4Scope -ScopeId 192.168.50.0 -LeaseDuration (New-TimeSpan -Hours 1)
Set-DhcpServerv4Scope -ScopeId 192.168.50.0 -LeaseDuration (New-TimeSpan -Days 8)
```

![Exclusión, reserva y estado de la concesión](capturas/03-reserva-exclusion.png)

![Cliente con la IP reservada y concesión de 1 hora](capturas/03b-cliente-reserva.png)

**Resultado:** la reserva pasó de `InactiveReservation` a `ActiveReservation` cuando el cliente renovó, y recibió `192.168.50.110`. Con la concesión de 1 hora, el cliente mostró la caducidad una hora después de la obtención.

### 3. DNS dinámico y zona inversa

DHCP registra automáticamente en DNS el nombre de cada cliente, y se creó una zona inversa para la red.

```powershell
Set-DhcpServerv4DnsSetting -ScopeId 192.168.50.0 -DynamicUpdates Always -DeleteDnsRROnLeaseExpiry $true
Add-DnsServerPrimaryZone -NetworkId "192.168.50.0/24" -ReplicationScope Domain
Get-DnsServerResourceRecord -ZoneName "ad.lab.test" -Name "CLIENTE-W10"
```

![Registro DNS dinámico del cliente](capturas/04-registro-dns.png)

**Resultado:** el registro `A` de `CLIENTE-W10` se creó automáticamente con la IP `192.168.50.110`.

### 4. Filtro por MAC

Solo los equipos de la lista de permitidos reciben IP.

```powershell
Add-DhcpServerv4Filter -List Allow -MacAddress "08-00-27-2A-8C-95" -Description "CLIENTE-W10"
Set-DhcpServerv4FilterList -Allow $true -Deny $false
Get-DhcpServerv4Filter -List Allow
```

Con el filtro activo, cualquier equipo que no esté en la lista deja de recibir IP. Para volver al funcionamiento normal:

```powershell
Set-DhcpServerv4FilterList -Allow $false -Deny $false
```

![Filtro por MAC configurado](capturas/08-filtro-mac.png)

### 5. Delegación con mínimo privilegio

El usuario `agarcia` puede administrar DHCP sin ser administrador del dominio, al pertenecer al grupo **DHCP Administrators**.

```powershell
Add-ADGroupMember -Identity "DHCP Administrators" -Members "agarcia"
Get-ADPrincipalGroupMembership agarcia
```

![Pertenencia de agarcia a DHCP Administrators](capturas/09-delegacion.png)

### 6. Copia de seguridad y restauración

Copia de la configuración, simulación de un fallo (borrado del ámbito) y recuperación.

```powershell
New-Item -Path C:\DHCPBackup -ItemType Directory
Backup-DhcpServer -Path C:\DHCPBackup

Remove-DhcpServerv4Scope -ScopeId 192.168.50.0 -Force     # simulación de fallo (solo laboratorio)

Restore-DhcpServer -Path C:\DHCPBackup
Restart-Service DHCPServer

Get-DhcpServerv4Scope
Get-DhcpServerv4Reservation -ScopeId 192.168.50.0
```

![Copia de seguridad de DHCP](capturas/05-backup.png)

![Restauración del ámbito](capturas/06-restauracion.png)

**Resultado:** tras la restauración volvieron a aparecer el ámbito, la reserva y las opciones. En el laboratorio la copia se guardó en el mismo servidor; en producción debe almacenarse en otro disco o equipo.

### 7. Diagnóstico

Simulación de la caída del servicio para reconocer el síntoma.

```powershell
Stop-Service DHCPServer
```

En el cliente, tras `ipconfig /release "Ethernet"` y `ipconfig /renew "Ethernet"`, apareció una IP `169.254.x.x` (APIPA). Al iniciar de nuevo el servicio (`Start-Service DHCPServer`) y renovar, el cliente volvió a obtener su IP.

![Cliente con IP APIPA](capturas/07-apipa.png)

Lista de comprobación que sigo cuando un equipo no recibe IP:

| # | Pregunta | Comprobación |
|---|---|---|
| 1 | ¿Tiene `169.254.x.x`? | `ipconfig /all` |
| 2 | ¿Están en la misma red interna? | Configuración de red en VirtualBox |
| 3 | ¿El servicio está en marcha? | `Get-Service DHCPServer` |
| 4 | ¿El servidor está autorizado? | `Get-DhcpServerInDC` |
| 5 | ¿El ámbito está activo? | `Get-DhcpServerv4Scope` |
| 6 | ¿Quedan IPs libres? | `Get-DhcpServerv4ScopeStatistics -ScopeId 192.168.50.0` |
| 7 | ¿Qué dicen los registros? | Visor de eventos → *Microsoft → Windows → DHCP-Server* |

## Problemas encontrados y cómo los resolví

| Problema | Causa | Solución |
|---|---|---|
| Aviso amarillo en Server Manager tras instalar el rol por PowerShell | La configuración posterior no estaba marcada como completa | Asistente *Complete DHCP configuration* (la autorización ya estaba hecha) |
| `nslookup` mostraba `UnKnown` y un timeout | El servidor se consulta a sí mismo por `::1`, que no está en la zona inversa | Es un aviso cosmético: la consulta de fondo era correcta |

## Alcance y limitaciones

- **DHCP Failover (segundo servidor):** no lo implementé por falta de espacio en el equipo de laboratorio para una segunda máquina virtual. Conozco el concepto: dos servidores comparten el mismo ámbito y, si uno cae, el otro sigue repartiendo IPs.
- **Relay Agent:** no lo practiqué porque el laboratorio tiene una sola subred. Lo he estudiado: permite que un router reenvíe las peticiones DHCP a un servidor central que atiende varias redes.

## Lo aprendido

- Funcionamiento de DORA y diferencia entre ámbito, concesión, exclusión y reserva.
- Integración de DHCP con DNS y Active Directory, y autorización del servidor.
- Filtro por MAC y delegación con el principio de mínimo privilegio.
- Copia de seguridad, restauración y diagnóstico ordenado de fallos.

## Posibles ampliaciones

- Failover con un segundo servidor DHCP.
- Relay Agent con varias subredes.
- Automatizar la creación de ámbitos y reservas con scripts de PowerShell.

## Estructura del repositorio

```
windows-server-dhcp-lab/
├── README.md
└── capturas/
    ├── 01-ambito.png
    ├── 02-concesion-servidor.png
    ├── 03-reserva-exclusion.png
    ├── 03b-cliente-reserva.png
    ├── 04-registro-dns.png
    ├── 05-backup.png
    ├── 06-restauracion.png
    ├── 07-apipa.png
    ├── 08-filtro-mac.png
    └── 09-delegacion.png
```

## Proyectos relacionados

- [windows-server-ad-homelab](https://github.com/henrryfloressysadmin/windows-server-ad-homelab): Active Directory, GPO y automatización con PowerShell.
- [docker-monitoring-homelab](https://github.com/henrryfloressysadmin/docker-monitoring-homelab): Docker, Prometheus y Grafana sobre Ubuntu Server.
