# lab-ad — Active Directory Lab

> Laboratorio personal de Active Directory on-prem (Windows Server 2022). Evidencia de formación autodidacta documentada para postulaciones TI en zona Maule/Ñuble, Chile.

## Objetivos de aprendizaje

Este repositorio documenta la formación **autodidacta activa** en administración de Active Directory on-prem, complementando la experiencia cloud-first (Microsoft 365 / Azure AD) del autor. No es un entorno productivo, sino un laboratorio casero de estudio.

## Topología del laboratorio

| Rol | VM | SO | Función |
|-----|----|----|---------|
| DC1 (PDC) | VM VirtualBox | Windows Server 2022 | Controlador de dominio principal, FSMO, DNS, GPO |
| DC2 (Réplica) | VM VirtualBox | Windows Server 2022 | Controlador secundario para replicación y HA |
| CLIENT1 | VM VirtualBox | Windows 10 Pro | Equipo miembro del dominio (testing GPO/OU) |
| CLIENT2 | VM VirtualBox | Windows 11 Pro | Equipo miembro (testing M365 enrolment) |

- Dominio NetBIOS: `LABAD`
- FQDN: `labad.local`
- Red interna VirtualBox: `172.16.30.0/24`

## Ámbitos del laboratorio (estudio en progreso)

### 1. Instalación y configuración inicial
- Promoción de DC1 con Server Manager + PowerShell (`Install-ADDSForest`)
- Configuración DNS integrado a AD
- Plan de sitio/subred en AD Sites and Services

### 2. Estructura organizativa (OU)
- Diseño de OU jerárquica (Clientes, Servidores, Grupos, Service Accounts)
- Herencia GPO y bloqueo intencional de herencia

### 3. Cuentas y grupos
- Creación masiva de usuarios vía CSV (`New-ADUser` + `Import-Csv`)
- Grupos de seguridad y de distribución
- Anidamiento de grupos (Group nesting strategy AGDLP)

### 4. GPO (Group Policy Objects)
- GPO de hardened baseline (LAPS, Windows Defender, BitLocker)
- Mapeo de unidades de red por OU
- Redirector de carpetas (Documents, Desktop)
- Wi-Fi y firewall de dominio
- Scripts de inicio/apagado (PowerShell)

### 5. Replicación
- Configuración de sitio secundario
- Forzado de replicación con `repadmin /syncall`
- Troubleshooting: `dcdiag`, `repadmin /replsummary`, `nltest /sc_query`

### 6. Backup y restore
- Backup de System State con Windows Server Backup (`wbadmin`)
- Recuperación de objeto eliminado via Active Directory Recycle Bin
- Snapshot periódico de VM VirtualBox
- Restore de OU individual con `Restore-ADObject`

### 7. Integración con cloud (híbrido)
- Enlace mental con Azure AD Connect (laboratorio planeado, no instalado)
- Password Hash Sync vs Pass-Through Authentication (estudio teórico)
- Conditional Access on-prem → cloud (mapeo Reynolds de uso)

## Scripts de referencia (en roadmap)

> En proceso de versión y limpieza antes de subir al repo.

- `install-dc1.ps1` — Promoción de DC1 desatendida
- `create-ous.ps1` — Creación de jerarquía de OUs
- `import-users.ps1` — Importación masiva desde CSV
- `backup-systemstate.ps1` — Backup automatizado de System State
- `restore-adobject.ps1` — Restauración de objeto eliminado

## Evidencias de progreso

- [x] DC1 instalado y promoted
- [x] DNS integrado funcional
- [x] 2 OUs de prueba creadas (`OU=Ti,OU=Clientes`)
- [x] 3 usuarios test creados
- [ ] Replicación con DC2 completa
- [ ] GPO hardened aplicado y testado en CLIENT1
- [ ] Backup de System State automatizado
- [ ] AD Recycle Bin habilitado
- [ ] Script de import CSV funcionando

## Notas de estudio

- Documentación técnica referenciada: Microsoft Learn — Active Directory Domain Services overview
- Libro de cabecera: *Active Directory Administration Cookbook* (Sander Berkouwer, 3ª ed.)
- Curso complementario: Active Directory & Windows Server LinkedIn Learning (respaldando el aprendizaje hands-on)

## Why this repo exists
## Why this repo exists

El autor del CV posee experiencia cloud-first en Microsoft 365 (gestión de ~100 identidades en 5 sedes de Energy Fitness Clubs, 2018–2025). Este laboratorio on-prem cierra la brecha entre cloud y Active Directory tradicional, en línea con la formación proactiva declarada en el currículum y con el rol de Ingeniero de Soporte Técnico / Administrador de Sistemas.

## Meta

- **Autor**: Manuel Deick — [github.com/Manuel-CSI-DataScience](https://github.com/Manuel-CSI-DataScience)
- **Inicio**: 2025
- **Última actualización**: 2026-07-22
- **Status**: Laboratorio activo (no production-ready)
- **Licencia**: Uso personal / portafolio formativo




