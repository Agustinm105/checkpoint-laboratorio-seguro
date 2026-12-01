# Mi primer laboratorio seguro de ciberseguridad

**Reporte Técnico de Configuración de Laboratorio** · Checkpoint del curso de Ciberseguridad (Coderhouse)

**Autor:** Agustin Morales Jaime · **Fecha:** 30/11/2026

Este repositorio documenta la creación de mi "Máquina de Prácticas": un laboratorio virtual aislado donde puedo probar herramientas y configuraciones sin poner en riesgo mi computadora real. Cada sección incluye evidencia (capturas de pantalla) y una explicación de *qué hice* y *por qué es importante para la seguridad*.

## Entorno

- **Equipo anfitrión (Host):** PC con Windows 10 Pro
- **Hipervisor:** Oracle VirtualBox (Tipo 2)
- **Sistema invitado (Guest):** Kali Linux 2026.3 (imagen prediseñada para VirtualBox)

> **Alcance:** el paso a paso del checkpoint permite trabajar con Windows *o* Linux (usuario sin privilegios "en Linux", `apt upgrade` como centro de actualizaciones). Por eso toda la evidencia corresponde a la máquina Linux (Kali), el sistema con el que voy a trabajar durante el curso.

## Resumen de evidencias

| Punto del checkpoint | Evidencia | Sección |
|---|---|---|
| 1. Fundación: VirtualBox y red aislada | Red en modo NAT y Red interna + justificación | [1](#1-la-fundación-virtualbox-y-red-aislada) |
| 2. Usuarios y actualizaciones | Usuario sin sudo, prueba de privilegios, sistema al día | [2](#2-usuarios-y-actualizaciones) |
| 3. Capa Linux: permisos y gestión | `ls -l` con `chmod` y `apt update` | [3](#3-capa-linux-permisos-y-gestión-de-paquetes) |
| 4. Red de seguridad: snapshot | Snapshot "Clean Install - Hardening applied" | [4](#4-la-red-de-seguridad-snapshot-inicial) |

---

## 1. La Fundación: VirtualBox y red aislada

**Qué hice.** Creé la máquina virtual a partir de la imagen de Kali Linux y, con la VM apagada, revisé en *Configuración > Red > Adaptador 1* cómo se conectaba al exterior. Usé dos modos según la tarea.

![Adaptador 1 en modo NAT](img/01-red-nat.png)
*Figura 1. Adaptador 1 en modo NAT (usado mientras se descargaron e instalaron actualizaciones).*

![Adaptador 1 en modo Red interna](img/02-red-interna.png)
*Figura 2. Adaptador 1 en modo Red interna ("intnet"), estado final del laboratorio.*

**Por qué ese modo y cómo protege al Host.**

- **NAT:** lo usé únicamente para buscar y descargar actualizaciones, porque `apt` necesita Internet. La VM queda detrás de un router virtual: puede salir a Internet, pero nadie desde afuera (ni de mi red WiFi) puede iniciar una conexión hacia ella, por lo que no es visible para los demás dispositivos de mi casa.
- **Red interna:** es el estado en que dejé el laboratorio. La VM no tiene acceso a Internet ni a mi computadora real; solo podría comunicarse con otras máquinas virtuales de la misma red interna. Así, si en el futuro pruebo una herramienta o un archivo sospechoso, no puede propagarse al Host ni comunicarse con un atacante a través de mi conexión a Internet. Es el principio de **aislamiento** de la virtualización.

**Por qué no usé el modo Puente (Bridged).** En ese modo la VM se conecta directamente al router y aparece como un dispositivo más de la red local, visible para el resto de los equipos (computadoras, celulares, Smart TV). Si su configuración de seguridad es débil, podría ser encontrada y atacada, o usarse para atacar a otros dispositivos. Eso va en contra del objetivo de un laboratorio de seguridad.

---

## 2. Usuarios y actualizaciones

### Usuario sin privilegios

**Qué hice.** Además del usuario inicial `kali` (que pertenece al grupo `sudo`), creé un usuario de trabajo diario llamado `practicas` sin permisos de administrador:

```bash
sudo adduser practicas
id practicas
id kali
```

![Salida del comando id](img/03-usuarios-id.png)
*Figura 3. `practicas` solo pertenece a los grupos practicas y users; `kali` incluye 27(sudo).*

Para comprobarlo, cambié al nuevo usuario e intenté ejecutar un comando administrativo:

```bash
su - practicas
sudo apt update
```

![practicas no puede usar sudo](img/04-sin-sudo.png)
*Figura 4. El usuario `practicas` no puede usar sudo: "practicas is not in the sudoers file".*

**Por qué es importante.** Es el **Principio de Menor Privilegio**: un usuario o proceso debe tener solo los permisos estrictamente necesarios. Si trabajo siempre como administrador y ejecuto algo malicioso, ese código hereda mis permisos y puede dañar todo el sistema. Con un usuario sin privilegios, el daño queda limitado.

### Sistema al día

**Qué hice.** Con la red en NAT actualicé el sistema con `sudo apt upgrade` y luego `sudo apt full-upgrade` (en Kali, `upgrade` deja pendientes paquetes que requieren cambiar dependencias, y `full-upgrade` los resuelve). Al volver a consultar los repositorios, el sistema confirmó que no quedaban actualizaciones pendientes:

![Sistema actualizado](img/05-sistema-actualizado.png)
*Figura 5. Resultado final de `sudo apt update`: **"All packages are up to date."***

**Por qué es importante.** Las actualizaciones incluyen parches de seguridad que corrigen vulnerabilidades ya conocidas. Un sistema sin actualizar es una puerta abierta que los atacantes saben aprovechar.

---

## 3. Capa Linux: permisos y gestión de paquetes

### Permisos de archivos con `ls -l`

**Qué hice.** Creé un archivo de prueba, listé sus permisos, los modifiqué con `chmod 640` y volví a listarlos:

```bash
echo "prueba de permisos" > prueba.txt
ls -l prueba.txt
chmod 640 prueba.txt
ls -l prueba.txt
```

![Permisos con ls -l antes y después de chmod](img/06-permisos-ls.png)
*Figura 6. Permisos de `prueba.txt` antes (`-rw-rw-r--`) y después (`-rw-r-----`) de aplicar `chmod 640`.*

**Cómo se lee.** Los permisos se dividen en tres niveles: usuario (dueño), grupo y otros; cada uno con lectura (r = 4), escritura (w = 2) y ejecución (x = 1). Al inicio el archivo tenía `rw-rw-r--` (664). Con `chmod 640` quedó `rw-r-----`: el dueño lee y escribe (6 = 4+2), el grupo solo lee (4) y el resto no tiene ningún acceso (0).

**Por qué es importante.** Limitar quién puede leer o modificar cada archivo evita que otros usuarios o procesos accedan a información que no deberían. Dar permisos excesivos (como 777) "para que funcione" deja los archivos expuestos.

### Gestión de paquetes con `apt`

**Qué hice.** Busqué actualizaciones con `sudo apt update`, que actualiza la lista de paquetes disponibles en los repositorios oficiales de Kali. La primera ejecución indicó que había 1259 paquetes por actualizar:

![Primera ejecución de apt update](img/07-apt-update.png)
*Figura 7. Primera ejecución de `sudo apt update`: 1259 paquetes pendientes de actualización.*

**Por qué es importante.** En Linux el software se instala y actualiza desde repositorios oficiales, firmados digitalmente por los creadores de la distribución. Usar el gestor de paquetes y fuentes confiables reduce el riesgo de instalar software modificado.

---

## 4. La Red de Seguridad: Snapshot inicial

**Qué hice.** Con la máquina virtual apagada, configurada en Red interna, con el sistema actualizado y el usuario sin privilegios creado, tomé una instantánea llamada **"Clean Install - Hardening applied"**. Cuelga de una instantánea anterior ("Instalación Base Limpia", del 27/11/2026).

![Administrador de instantáneas](img/08-snapshot.png)
*Figura 8. Administrador de instantáneas de VirtualBox con el snapshot "Clean Install - Hardening applied" (30/11/2026).*

**Por qué es importante.** El snapshot es la "máquina del tiempo" del laboratorio. Si una práctica rompe el sistema o ejecuto algo dañino, puedo restaurar la VM a este estado limpio y endurecido en segundos, sin reinstalar nada y sin afectar a mi computadora real.

---

## Conclusión

El laboratorio queda construido con defensa en profundidad: **aislamiento** de red (NAT solo cuando hace falta, Red interna como estado normal, sin modo Puente), **menor privilegio** (usuario de trabajo sin sudo), **sistema actualizado** desde repositorios oficiales, **permisos** de archivos controlados y un **punto de restauración** para recuperarse de cualquier error.
