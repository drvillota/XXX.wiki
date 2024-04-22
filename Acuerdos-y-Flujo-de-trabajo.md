## GitFlow

A continuación se presenta el flujo de trabajo para el desarrollo del proyecto 'Vinilos'.

### Repositorios
---

Nombre | Ubicación (url/directorio) | Propósito
-- | -- | --
MISW4203-202412-Grupo022 | [https://github.com/drvillota/MISW4203-202412-Grupo022](https://github.com/drvillota/MISW4203-202412-Grupo022) | Gestionar los cambios y avances del código del proyecto 'Vinilos'
Repositorio local de desarrollo | /ruta/al/repositorio/MISW4203-202412-Grupo022 | Gestionar los cambios y avances del código 				que se hagan localmente
  
### Ramas
---
  
|Nombre rama   |Propósito   |
|---|---|
|Main   | Esta rama contiene el paquete de funcionalidades entregadas al cliente.   |
|Release   | Esta rama contiene el paquete de funcionalidades listas para ser entregadas.   |
|Desarrollo   | En esta rama se integran los cambios desarrollados en cada feature. |
|Features   | Cada rama feature contiene la implementación de una funcionalidad o historia de usuario. |
|Hotfix   | En esta rama se pueden realizar ajustes menores a la funcionalidad, pruebas o documentación de código. |

### Flujo
---

<img src="https://wac-cdn.atlassian.com/dam/jcr:cc0b526e-adb7-4d45-874e-9bcea9898b4a/04%20Hotfix%20branches.svg?cdnVersion=1568" width="auto" height="500">

### Acuerdos
---

| Acción          | Quién        | Cuándo      | Dónde |
|-----------------|--------------|-------------|--------------|
| Creación de rama Main | Equipo | Al inicio del proyecto | Repositorio |
| Creación de rama develop | Equipo | Al inicio del proyecto | Repositorio |
| Creación de rama release | Equipo | Antes de una entrega planificada | develop |
| Creación de ramas feature | Equipo | Durante el desarrollo de nuevas funcionalidades | develop |
| Fusión de rama feature en develop | Responsable de la feature | Al completar la implementación de la funcionalidad | develop |
| Fusión de rama release en develop | Responsable de la release | Después de completar las pruebas y ajustes necesarios | develop |
| Fusión de rama release en main | Responsable de la release | Después de completar las pruebas y ajustes necesarios | main |
| Creación de rama hotfix | Equipo | Cuando se detecta un problema crítico en main | main |
| Fusión de rama hotfix en develop | Responsable del hotfix | Al completar la solución al problema crítico | develop |
| Fusión de rama hotfix en main | Responsable del hotfix | Al completar la solución al problema crítico | main |