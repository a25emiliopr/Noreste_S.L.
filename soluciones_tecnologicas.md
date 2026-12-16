
### 2.1. Almacenamiento centralizado
* **Synology DSM:** Sistema para servidores NAS empresariales ([Web oficial](https://www.synology.com/es-es/dsm)).
* **TrueNAS SCALE:** Plataforma abierta de almacenamiento en red ([Web oficial](https://www.truenas.com/truenas-scale/)).

| Criterio | ⭐ Synology DSM (Elegida) | TrueNAS SCALE |
| :--- | :--- | :--- |
| **Funciones** | Carpetas compartidas, copias instantáneas y control de espacio. | Carpetas compartidas y protección avanzada de datos. |
| **Requisitos** | `RF01`, `RNF01`, `RNF03` | `RF01`, `RNF01`, `RNF03` |
| **Coste / Licencia** | Incluido al comprar el equipo NAS (sin cuotas). | Gratis (solo se paga el servidor y los discos). |
| **Recursos** | NAS Synology con discos en RAID (12-16 TB). | Servidor dedicado con bastante memoria RAM. |
| **Dificultad** | **Baja** (panel web muy visual e intuitivo). | **Media** (requiere conocimientos técnicos). |
| **Compatibilidad** | Total con Windows 11 y la red local actual. | Total con Windows 11 y la red local actual. |

### 2.2. Gestión de usuarios y permisos
* **Windows Server (AD DS):** Directorio de Microsoft para redes Windows ([Web oficial](https://learn.microsoft.com/es-es/windows-server/identity/ad-ds/get-started/virtual-dc/active-directory-domain-services-overview)).
* **Samba Active Directory:** Alternativa gratuita en Linux ([Web oficial](https://wiki.samba.org/index.php/Setting_up_Samba_as_an_Active_Directory_Domain_Controller)).

| Criterio | ⭐ Windows Server (Elegida) | Samba Active Directory |
| :--- | :--- | :--- |
| **Funciones** | Usuarios, grupos por departamento y permisos. | Usuarios y acceso a carpetas compartidas. |
| **Requisitos** | `RF02`, `RNF02` | `RF02`, `RNF02` |
| **Coste / Licencia** | Pago único (servidor + 20 licencias de acceso). | Gratis y de código abierto. |
| **Recursos** | Servidor nuevo (16-32 GB RAM y discos RAID). | Servidor o VM Linux ligera (4-8 GB RAM). |
| **Dificultad** | **Baja-Media** (estándar para soporte externo). | **Media-Alta** (gestión por consola Linux). |
| **Compatibilidad** | Nativa con los 20 PCs Windows 11. | Compatible con Windows 11 (ajustes manuales). |

### 2.3. Copias de seguridad automatizadas
* **Veeam Backup (Community):** Software de copias con edición gratuita ([Web oficial](https://www.veeam.com/es/products/free/backup-recovery.html)).
* **BorgBackup:** Herramienta gratuita de copias en Linux ([Web oficial](https://www.borgbackup.org/)).

| Criterio | ⭐ Veeam Backup (Elegida) | BorgBackup |
| :--- | :--- | :--- |
| **Funciones** | Copias automáticas cifradas y recuperación rápida. | Copias automáticas cifradas y comprimidas. |
| **Requisitos** | `RF03`, `RNF02`, `RNF03` | `RF03`, `RNF02`, `RNF03` |
| **Coste / Licencia** | **Gratis** hasta 10 equipos/servidores. | **Gratis** sin límite de equipos. |
| **Recursos** | Se instala en Windows Server; guarda en el NAS viejo. | Muy ligero, pensado para Linux. |
| **Dificultad** | **Baja-Media** (asistentes visuales paso a paso). | **Alta** (por comandos y scripts). |
| **Compatibilidad** | Nativa en Windows; reutiliza el NAS de 4 TB. | Mejor en entornos Linux. |

### 2.4. Acceso remoto seguro
* **WireGuard:** VPN moderna, rápida y sencilla ([Web oficial](https://www.wireguard.com/)).
* **OpenVPN:** VPN clásica multiplataforma ([Web oficial](https://openvpn.net/)).

| Criterio | ⭐ WireGuard (Elegida) | OpenVPN |
| :--- | :--- | :--- |
| **Funciones** | Túnel cifrado rápido para trabajar desde casa. | Túnel cifrado seguro para acceso remoto. |
| **Requisitos** | `RNF02` + Acceso remoto seguro | `RNF02` + Acceso remoto seguro |
| **Coste / Licencia** | **Gratis** y sin límite de usuarios. | **Gratis** en versión comunitaria. |
| **Recursos** | Consumo mínimo en router o servidor. | Consumo moderado en servidor o router. |
| **Dificultad** | **Baja** (muy simple para empleados). | **Media-Alta** (requiere certificados digitales). |
| **Compatibilidad** | Windows 11 y fibra óptica de 600 Mbps. | Windows 11 y red local actual. |

### 2.5. Monitorización de sistemas
* **PRTG Network Monitor (Free):** Panel visual de vigilancia para Windows ([Web oficial](https://www.paessler.com/es/monitoring/network/free-network-monitoring)).
* **Zabbix:** Plataforma abierta de monitorización empresarial ([Web oficial](https://www.zabbix.com/)).

| Criterio | ⭐ PRTG Monitor (Elegida) | Zabbix |
| :--- | :--- | :--- |
| **Funciones** | Vigila espacio en disco, servidor y envía alertas. | Control detallado de métricas y alertas. |
| **Requisitos** | `RNF03` + Supervisión de sistemas | `RNF03` + Supervisión de sistemas |
| **Coste / Licencia** | **Gratis** hasta 100 sensores. | **Gratis** sin límite de sensores. |
| **Recursos** | Se instala directamente en Windows Server. | Requiere servidor Linux con base de datos. |
| **Dificultad** | **Baja** (autodetección rápida). | **Media-Alta** (configuración larga). |
| **Compatibilidad** | Total con Windows Server y NAS Synology. | Compatible, pero exige otro sistema Linux. |

---

## 3. Selección y justificación

* **Synology DSM (NAS nuevo):** Centraliza los 2 TB actuales con margen de crecimiento, es muy fácil de usar sin técnico interno y permite **reutilizar el NAS antiguo de 4 TB** para copias de seguridad.
* **Windows Server (AD DS):** Organiza los 20 PCs Windows 11 por departamentos y facilita el mantenimiento por parte de cualquier soporte técnico externo.
* **Veeam Backup (Community):** Automatiza las copias diarias gratis con una interfaz visual clara.
* **WireGuard:** Aprovecha los 600 Mbps de fibra para abrir planos pesados desde casa con rapidez y seguridad.
* **PRTG Monitor (Free):** Avisa por correo si falta espacio o falla un equipo antes de que interrumpa el trabajo.

---

## 4. Propuesta tecnológica global

| Ámbito | Tecnología elegida | Finalidad | Requisitos |
| :--- | :--- | :--- | :--- |
| **Almacenamiento** | Synology DSM (NAS nuevo) | Centralizar proyectos por carpetas con copias rápidas. | `RF01`, `RNF01`, `RNF03` |
| **Usuarios y permisos** | Windows Server (AD DS) | Gestionar los 20 PCs Windows 11 y permisos de acceso. | `RF02`, `RNF02` |
| **Copias de seguridad** | Veeam Backup (Gratis) | Copias automáticas cifradas en el NAS de 4 TB. | `RF03`, `RNF02`, `RNF03` |
| **Acceso remoto** | WireGuard (VPN) | Conexión VPN rápida y segura desde casa. | `RNF02` + Teletrabajo |
| **Monitorización** | PRTG Monitor (Gratis) | Vigilar equipos, discos y enviar alertas de fallo. | `RNF03` + Supervisión |

### Integración del sistema

Las cinco soluciones trabajan conectadas sobre la red Gigabit de la oficina: **Windows Server** centraliza los usuarios y aplica permisos en el **NAS Synology**; **Veeam** ejecuta copias nocturnas hacia el **NAS antiguo de 4 TB**; **WireGuard** permite acceder desde casa con la misma seguridad que en la oficina; y **PRTG** supervisa todo el conjunto para avisar de cualquier incidencia.