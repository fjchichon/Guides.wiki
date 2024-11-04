# Sistema Galileo - Guía para usuarios finales

<table>
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/69141aaa-4840-41fb-b4dd-699b90aea9aa" alt="image" width="200px">
    </td>
    <td>
      <strong>Fecha:</strong> 2024/10/30<br>
      <strong>Autor:</strong> Mikel Iceta @ CNB-CSIC
    </td>
  </tr>

![image](https://github.com/user-attachments/assets/c0fe2e41-fec1-41b1-983d-827a1889854b)


</table>

---

## Programas para el procesamiento de CryoEM-CryoET
El clúster dispone de los siguientes programas (actualización al 30/10/2024):

| Plugin                      | Binarios                  |
|-----------------------------|---------------------------|
| scipion-em-aretomo          | 3.9.5                     |
| AreTomo2                    | v1.1.2                    |
| scipion-em-atomstructutils  | 3.0.3                     |
| scipion-em-chimera          | 3.4.1 (ChimeraX 1.8 & Classic 1.18) |
| scipion-em-cistem           | 3.10 (CTFFIND 5.0)       |
| scipion-em-cryoassess       | 3.4                       |
| scipion-em-cryosparc2       | 4.1.5 (v4.5.3)           |
| scipion-em-dynamo           | 3.2.0 (1.1.532)          |
| scipion-em-eman2            | 3.6.1 (2.99.55)          |
| scipion-em-gautomatch       | 3.0.19 (0.56)            |
| scipion-em-gctf             | 3.2 (1.18)               |
| scipion-em-imod             | 3.6 (4.11.25)            |
| scipion-em-isonet           | 3.0.1 (12.3)             |
| scipion-em-motioncorr       | 3.16.6 (1.1.1)           |
| scipion-em-relion           | 5.0.0b10 (Relion 5.0)    |
| scipion-em-reliontomo       | 4.0.0                     |
| scipion-em-sphire           | 3.2.2 (crYOLO 1.9.9 CPU & GPU) |
| scipion-em-tomo             | 3.8.0                     |
| scipion-em-topaz            | 3.0.2 (0.2.5)            |
| scipion-em-xmipp            | 24.6.0.0                 |
| scipion-em-xmipptomo        | 3.24.6.1                 |

---

## Entendiendo el sistema Galileo
El Sistema Galileo se comporta como una "caja negra" con una entrada interactiva y dos salidas de solo salida. Anteriormente, sus componentes se accedían por separado, pero ahora funcionan como un clúster unificado.

### Componentes del Sistema
1. **Control** (azul): `galileo-access` se comunica con SLURM para organizar las ejecuciones.
2. **Cómputo** (rojo): los nodos Galileo comparten software y datos, y distribuyen el trabajo.
3. **Origen** (amarillo): servidores de almacenamiento donde los microscopios vuelcan datos crudos.
4. **Final** (verde): servidores donde se depositan copias actualizadas para que los usuarios reciban los datos.

### Funcionamiento General
1. Un usuario lanza y supervisa el proceso desde `galileo-access` usando un escritorio virtual **VNC**.
2. El trabajo se envía al sistema de colas y se asigna a una máquina de cómputo.
3. El trabajo se almacena temporalmente en el almacenamiento local.
4. Cada 8 horas, el trabajo se sincroniza con `hilbert-cuatro` y puede transferirse al exterior.
5. A los 6 meses, los datos se eliminan completamente del sistema.

---

## Requisitos para Acceder al Sistema Galileo

### Quiero entrar a procesar (LIMS Checo)
Para usar el LIMS de los Checos:
- Requiere solo un navegador web y acceso a `galileo-access`.
- Es necesario un ordenador registrado conectado por cable o mediante **VPN**.

### Quiero entrar a procesar (Scipion + EMAdmin)
Para procesar datos con **Scipion** y **EMAdmin**:
- **Cliente VNC**: se recomienda **TurboVNC** (otros clientes también funcionan: Remmina, RealVNC, TigerVNC, TightVNC).
- **Acceso a `galileo-access`**: Solo disponible desde la red del **CNB** (requiere un ordenador registrado y conectado por cable o VPN).

### Quiero traer datos ya procesados
Para recuperar datos del sistema, no es necesario instalar ningún programa específico. Las opciones de salida incluyen:
- **RSYNC**
- **iRODS**
- **Web** (opción más lenta)

Es necesario que la institución permita conexiones a `hilbert-cuatro.cnb.csic.es` y `ruska.cnb.csic.es`.

---

## Flujos de trabajo Scipion3 instalados
Los flujos de trabajo de **Scipion3** están preconfigurados en la máquina para facilitar su uso.
