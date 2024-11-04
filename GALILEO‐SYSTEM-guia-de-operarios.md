# Sistema de Cómputo en Clúster Galileo (SCCG)

### Guía para operarios autorizados  
**Mikel Iceta @ CNB-CSIC - 2024**

---

## Prólogo
El Sistema de Cómputo en Clúster Galileo (SCCG) nace de una colaboración entre la Unidad de Biocomputación (BCU) y el Servicio de Crio-Microscopía Electrónica (CryoEMCSIC), dentro del proyecto CRIOMECORR.  

El equipamiento de cómputo y red dedicado a la criomicroscopía electrónica y correlativa ha sido cofinanciado por **FEDER** en el programa operativo plurirregional de España 2014-2020, bajo el convenio **FEDER ESFRI-2019-01-CSIC-16**.  

---

## Índice
1. [Consideraciones previas](#consideraciones-previas)
   - [¿A quién va dirigida esta guía?](#a-quién-va-dirigida-esta-guía)
   - [¿A quién NO va dirigida esta guía?](#a-quién-no-va-dirigida-esta-guía)
2. [Arrancando el sistema de cero](#arrancando-el-sistema-de-cero)
   - [Los cables, Juan, los cables](#los-cables-juan-los-cables)
   - [El orden sí altera el producto](#el-orden-sí-altera-el-producto)
3. [GSMT - Galileo System Management Tools](#gsmt-galileo-system-management-tools)
   - [Scripts de reporte de estado](#scripts-de-reporte-de-estado)
   - [Scripts de sincronización](#scripts-de-sincronización)
   - [Scripts de copia de datos (crontab)](#scripts-de-copia-de-datos-crontab)

---

## Consideraciones previas

### ¿A quién va dirigida esta guía?
La guía de operarios está destinada a personal que cumple los siguientes requisitos:

#### Requisitos de un operario:
1. Tiene autorización del **Servicio CryoEM-CSIC**, **TIC-CNB** y **TIC-BCU** para operar las máquinas físicas, el cableado, y las redes privadas del sistema.
2. Posee conocimientos medios sobre el manejo de **Linux** mediante consola (montajes de disco, red, gestión de servicios...).
3. Tiene conocimientos básicos sobre conexión y desconexión de equipamiento de redes de computadores.
4. Trabaja siempre en beneficio del sistema completo y no realiza ajustes selectivos basados en intereses individuales.

#### Si no cumples los requisitos…
**¡Este documento no es para ti!**

### ¿A quién NO va dirigida esta guía?
Si eres un **usuario final** del sistema, consulta el documento:  
*Sistema de Cómputo en Clúster Galileo (SCCG) - Guía para usuarios finales*

Si eres un **técnico de sistemas** en la infraestructura, consulta el documento:  
*Sistema de Cómputo en Clúster Galileo (SCCG) - Documento técnico*

---

## Arrancando el sistema de cero
Es necesario seguir ciertos pasos al reiniciar o encender el sistema para asegurar su correcto funcionamiento.

### Los cables, Juan, los cables
Todos los montajes críticos (gluster, NFS, CryoSPARC clustering, y SLURM) dependen de la red interna **192.168.14.0/24**.  
Los microscopios usan **192.168.12.0/24** y **192.168.13.0/24** para volcar datos.

#### Conexiones físicas:
- **Galileos uno y dos**: dos cables de la placa
- **Galileo tres**: dos cables de la tarjeta de red PCIe
- **Hilbert-cuatro**: dos cables de la tarjeta de red PCIe
- **Hilbert-dos**: dos cables de la tarjeta de red PCIe

Si estos cables no están correctamente conectados y configurados en el switch, el sistema no funcionará adecuadamente.

### El orden sí altera el producto
El orden ideal para encender las máquinas es el siguiente:
1. **Servidores de microscopios** (ej., Athena)
2. **Hilbert-cuatro** y **Hilbert-dos**
3. **Galileos uno, dos y tres**

- Los servidores de microscopios deben encenderse primero, ya que todas las máquinas dependen de su contenido.
- **Hilbert-cuatro** y **Hilbert-dos** se encargan de copias de seguridad de los servidores de microscopios.
- **Hilbert-cuatro** es utilizado por las tres máquinas Galileo para acceder al software del clúster.
- El almacenamiento **GlusterFS** depende de los "ladrillos" aportados por cada una de las tres Galileos; sin cualquiera de ellas, el sistema de almacenamiento no funcionará.
- **Galileo-tres** actúa como controlador de SLURM y CryoSPARC; si cae, las tareas se detendrán hasta su reinicio.

---

## GSMT - Galileo System Management Tools

### Scripts de reporte de estado
### Scripts de sincronización
### Scripts de copia de datos (crontab)
