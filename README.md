# windows-server-dhcp-lab
Laboratorio de DHCP en Windows Server 2022 integrado con Active Directory y DNS: ámbitos, reservas, copias de seguridad y diagnóstico

# Laboratorio DHCP en Windows Server 2022

Laboratorio práctico de **DHCP** integrado con **Active Directory** y **DNS** en un entorno virtual (VirtualBox).

*English: Hands-on DHCP lab on Windows Server 2022 integrated with Active Directory and DNS: scopes, reservations, dynamic DNS, backup/restore and troubleshooting.*

## Objetivo
Automatizar la asignación de direcciones IP en una red interna, mantener IP fijas para equipos concretos mediante reservas y saber recuperar y diagnosticar el servicio.

## Entorno
| Componente | Detalle |
|---|---|
| Servidor | Windows Server 2022 (`SRV-AD01`): AD DS, DNS y DHCP |
| Cliente | Windows 10 Pro (`CLIENTE-W10`), unido al dominio `ad.lab.test` |
| Red | Red interna de VirtualBox `192.168.50.0/24` |
| Ámbito | `192.168.50.100` – `192.168.50.200` |

## Topología
```mermaid
flowchart LR
  subgraph R["Red interna 192.168.50.0/24"]
    S["SRV-AD01<br/>AD DS · DNS · DHCP<br/>192.168.50.10"]
    C["CLIENTE-W10<br/>reserva 192.168.50.110"]
  end
  C -- "DORA (DHCP)" --> S
  C -- "consultas DNS" --> S
```

## Qué es DHCP (resumen)
El cliente obtiene su configuración de red en 4 pasos (**DORA**): Discover, Offer, Request, Acknowledge. El servidor entrega IP, máscara, DNS y dominio, y la IP queda "alquilada" durante un tiempo (concesión).

## Prácticas realizadas

### 1. Instalación y autorización
Instalación del rol, autorización en Active Directory y creación del ámbito.
```powershell
Install-WindowsFeature DHCP -IncludeManagementTools
Add-DhcpServerSecurityGroup
Add-DhcpServerInDC
Add-DhcpServerv4Scope -Name "LAB" -StartRange 192.168.50.100 -EndRange 192.168.50.200 `
  -SubnetMask 255.255.255.0 -LeaseDuration 8.00:00:00
Set-DhcpServerv4OptionValue -ScopeId 192.168.50.0 -DnsServer 192.168.50.10 -DnsDomain "ad.lab.test"
```
📷 `capturas/01-ambito.png` · `capturas/02-cliente-ipconfig.png`

### 2. Exclusiones y reserva
Exclusión del rango `.190`–`.200` para dispositivos fijos y reserva de `192.168.50.110` para el cliente por su MAC.
```powershell
Add-DhcpServerv4ExclusionRange -ScopeId 192.168.50.0 -StartRange 192.168.50.190 -EndRange 192.168.50.200
Add-DhcpServerv4Reservation -ScopeId 192.168.50.0 -IPAddress 192.168.50.110 `
  -ClientId "[MAC-del-cliente]" -Name "CLIENTE-W10"
```
📷 `capturas/03-reserva.png`

### 3. DNS dinámico y zona inversa
```powershell
Set-DhcpServerv4DnsSetting -ScopeId 192.168.50.0 -DynamicUpdates Always -DeleteDnsRROnLeaseExpiry $true
Add-DnsServerPrimaryZone -NetworkId "192.168.50.0/24" -ReplicationScope Domain
```
Resultado: el registro `A` de `CLIENTE-W10` se crea solo con la IP `192.168.50.110`.
📷 `capturas/04-registro-dns.png`

### 5. Filtro por MAC
Solo los equipos de la lista de permitidos reciben IP.
```powershell
Add-DhcpServerv4Filter -List Allow -MacAddress "08-00-27-2A-8C-95" -Description "CLIENTE-W10"
Set-DhcpServerv4FilterList -Allow $true -Deny $false
Get-DhcpServerv4Filter -List Allow
```
![Filtro por MAC](capturas/08-filtro-mac.png)

### 6. Delegación con mínimo privilegio
El usuario `agarcia` administra DHCP sin ser Domain Admin, al pertenecer al grupo **DHCP Administrators**.
```powershell
Add-ADGroupMember -Identity "DHCP Administrators" -Members "agarcia"
Get-ADPrincipalGroupMembership agarcia
```
![Delegación](capturas/09-delegacion.png)


### 7. Copia de seguridad y restauración
```powershell
Backup-DhcpServer -Path C:\DHCPBackup
Remove-DhcpServerv4Scope -ScopeId 192.168.50.0 -Force     # simulación de fallo
Restore-DhcpServer -Path C:\DHCPBackup
Restart-Service DHCPServer
```
Comprobación: el ámbito, la reserva y las opciones volvieron a aparecer.
📷 `capturas/05-backup.png` · `capturas/06-restauracion.png`

### 8. Diagnóstico
Simulé la caída del servicio: el cliente recibió una IP `169.254.x.x` (APIPA). Al reiniciar el servicio y renovar, volvió a obtener `192.168.50.110`.
📷 `capturas/07-apipa.png`

## Problemas encontrados y cómo los resolví
| Problema | Causa | Solución |
|---|---|---|
| Aviso amarillo en Server Manager tras instalar el rol por PowerShell | La configuración posterior no estaba marcada como completa | Asistente *Complete DHCP configuration* (la autorización ya estaba hecha) |
| `nslookup` mostraba `UnKnown` y un timeout | El servidor se consulta a sí mismo por `::1`, que no está en la zona inversa | Es un aviso cosmético; la consulta de fondo era correcta |
| [Añade aquí problemas reales que te hayan ocurrido] | | |

## Lo aprendido
- Cómo funciona DORA y la diferencia entre concesión, exclusión y reserva.
- Integración de DHCP con DNS y Active Directory.
- Copias de seguridad, restauración y una lista de diagnóstico ordenada.

- Relay Agent para varias subredes.
- Filtro por MAC y delegación con *DHCP Administrators*.
