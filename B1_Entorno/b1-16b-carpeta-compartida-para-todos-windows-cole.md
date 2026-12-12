- **Alumno:** Vanessa Wilczek
- **Bloque:** B1— Entorno
- **Fase / ejercicio:** Fase B1.15.b
- **Fecha de inicio:** 12/12/2026
- **Fecha de entrega:** 12/12/2026

---
Usuario en B1-W11-CLI contraseñas: b1w11cli

| Usuario | Qué hace                                                                                            | ¿Le ha dejado? |
| :------ | :-------------------------------------------------------------------------------------------------- | :------------- |
| juan    | borra los archivos servidor_1.txt y crea juan_1.txt                                                 | si             |
| pedro   | crea los archivos pedro_1.txt y pedro_2.txt y borra servidor_2.txt, servidor_3.txt y servidor_4.txt | si             |
| maria   | crea el archivo maria_1.txt y borra juan_1.txt                                                      | si             |
| ana     | crea el archivo ana_1.txt y borra pedro_1.txt                                                       | si             |

## **🎯 Qué se pedía**

- **Crear los cuatro usuarios** (`juan`, `pedro`, `maria` y `ana`) tanto en el equipo cliente `W11-CLI` como en el servidor `W11-SRV`.
- **Crear la carpeta** `C:\Compartida` en `W11-SRV` con los cinco archivos iniciales de prueba (`servidor_1.txt` a `servidor_5.txt`)

- **Configurar las dos cerraduras de seguridad:** compartir la carpeta en red otorgando **Control total** a `Todos` (cerradura de recurso compartido) y conceder permisos NTFS de **Modificar** a `Usuarios autentificados` (cerradura NTFS).

- **Conectar la unidad de red** **S:** en `W11-CLI` desde cada uno de los cuatro usuarios y comprobar que el servidor reconoce cada sesión de red.

- **Demostrar el funcionamiento libre:** verificar que cualquier usuario puede crear y borrar archivos en la carpeta compartida y comprobar los propietarios finales de los archivos que quedan en el servidor.

---

## **⌨️ Comandos y pasos importantes**

### **1. Activar detección y uso compartido en red privada (en ambas VM)**

- **Interfaz gráfica:** `Configuración` → `Red e Internet` → `Configuración de red avanzada` → `Configuración de uso compartido avanzado`. Activar **Detección de redes** y **Uso compartido de archivos e impresoras** en el perfil de **Redes privadas**.
- **Comprobación de conectividad por nombre:**

```
ping -4 W11-SRV

```

*(Verifica la resolución de nombres por red local sin depender de DNS)*.

### **2. Creación de usuarios locales (en ambas VM)**

- **Interfaz gráfica:** `Win + R` → `lusrmgr.msc` → `Usuarios` → `Usuario nuevo...`. Desmarcar _El usuario debe cambiar la contraseña..._ y marcar _La contraseña nunca expira_.
- **PowerShell (como administrador):**

```
$pw = Read-Host "Contraseña de laboratorio" -AsSecureString
foreach ($u in "juan","pedro","maria","ana") {
    New-LocalUser -Name $u -Password $pw -PasswordNeverExpires
    Add-LocalGroupMember -SID S-1-5-32-545 -Member $u
}
Get-LocalUser

```

_(El SID_ _S-1-5-32-545_ *corresponde al grupo de Usuarios locales)*.

### **3. Creación de carpeta y archivos de prueba en el servidor (`W11-SRV`)**

- **PowerShell (como administrador):**

````
New-Item -Path C:\Compartida -ItemType Directory
1..5 | ForEach-Object { New-Item -Path "C:\Compartida\servidor_$_.txt" -ItemType File }
``` [19]


````

### **4. Configurar el recurso compartido y permisos NTFS**

- **Cerradura 1 (Recurso compartido):**

````
New-SmbShare -Name Compartida -Path C:\Compartida -FullAccess Todos
Get-SmbShareAccess -Name Compartida
``` [20, 21]

````

- **Cerradura 2 (Permisos NTFS):**

```
icacls C:\Compartida /grant "*S-1-5-11:(OI)(CI)M"
icacls C:\Compartida

```

_(El SID_ _S-1-5-11_ _representa a Usuarios autentificados,_ _M_ _es Modificar y_ _(OI)(CI)_ *aplica la herencia a objetos y contenedores)*.

### **5. Acceso y gestión de la unidad de red `S:` (en `W11-CLI`)**

- **Conectar unidad de red mediante comando:**

````
net use S: \W11-SRV\Compartida /persistent:yes
``` [23]

````

- **Comprobar sesiones abiertas en el servidor:**
    - `Win + R` → `compmgmt.msc` → `Carpetas compartidas` → `Sesiones` o mediante PowerShell:

````
Get-SmbSession
``` [25]

````

- **Verificar propietarios de archivos en el servidor:**

````
Get-ChildItem C:\Compartida | Select-Object Name, @{n='Propietario'; e={ (Get-Acl $_.FullName).Owner }}
``` [14]

````


## **🛠️ Qué he hecho**

1. **Configuración de red y pruebas de conectividad:** Entré en ambas máquinas virtuales (`W11-SRV` y `W11-CLI`) y activé la detección de redes junto con el uso compartido de archivos en el perfil de red privada. Desde el cliente comprobé con `ping -4 W11-SRV` que las máquinas se encontraban correctamente por su nombre.

2. **Creación de las cuentas de usuario:** Creé los cuatro usuarios (`juan`, `pedro`, `maria` y `ana`) con la misma clave de laboratorio en las dos máquinas virtuales. Desmarqué la obligación de cambiar la contraseña al iniciar sesión y activé que la clave no caduque.

3. **Preparación de la carpeta en el servidor:** En el disco `C:` de `W11-SRV` creé la carpeta `Compartida` y generé los cinco archivos iniciales (`servidor_1.txt` a `servidor_5.txt`), asegurándome de tener visibles las extensiones de archivo.

4. **Asignación de permisos (las dos cerraduras):**

- En el recurso compartido di **Control total** al grupo `Todos`.
- En la pestaña de Seguridad (NTFS) añadí a `Usuarios autentificados` con permisos de **Modificar**.

5. **Primera autenticación remota:** Desde `W11-CLI` accedí a `\W11-SRV` con mi usuario predeterminado (`b1w11cli`). Como el servidor no tenía registrado ese usuario, me pidió credenciales e inicié sesión indicando `W11-SRV\b1w11srv`. Verifiqué en el Administrador de equipos del servidor que la sesión figuraba a nombre de `b1w11srv`.

6. **Ronda de pruebas con los cuatro usuarios:**

- Inicié sesión en `W11-CLI` secuencialmente con `juan`, `pedro`, `maria` y `ana`.
- En cada sesión conecté la unidad de red `S:` que apuntaba a `\W11-SRV\Compartida`. Gracias a que la cuenta y la clave coincidían en ambos sistemas, Windows conectó la unidad sin solicitar contraseña.
- Realicé las operaciones requeridas: `juan` creó `juan_1.txt` y borró `servidor_1.txt`; `pedro` creó `pedro_1.txt` y `pedro_2.txt` y borró `servidor_2.txt`, `servidor_3.txt` y `servidor_4.txt`; `maria` creó `maria_1.txt` y borró `juan_1.txt`; `ana` creó `ana_1.txt` y borró `pedro_1.txt`.

7. **Verificación final en el servidor:** Revisé el contenido de `C:\Compartida` en `W11-SRV`. Comprobé que quedaban exactamente 4 archivos (`servidor_5.txt`, `pedro_2.txt`, `maria_1.txt` y `ana_1.txt`) y mostré la columna Propietario para verificar a quién pertenecía cada archivo.

8. **Instantáneas:** Cerré las sesiones y tomé el punto de control/instantánea `B1.16b Cole · Compartida OK` en ambas máquinas virtuales.

---

## **🚩 Qué me ha fallado y cómo lo he resuelto**

A veces escribía mal los comandos y me tenía que dar cuenta.

---

## **🤔 Respuestas a las preguntas**

### 1. En el Paso 5 el servidor te pidió contraseña y en el Paso 6, con `juan`, no. Explica **con tus palabras** por qué. ¿Qué tendrías que hacer para que `b1w11cli` entrara en `W11-SRV` sin que se la pidiera?

- **Por qué pidió contraseña en el Paso 5 y con** **juan** **no:** Al trabajar en un grupo de trabajo, cada ordenador mantiene su propia base de datos local de usuarios y contraseñas. En el Paso 5, el cliente intentó acceder usando la cuenta `b1w11cli`; como el servidor `W11-SRV` no tenía a ese usuario en su lista, rechazó la autenticación automática y solicitó credenciales. En el Paso 6, la cuenta `juan` existía en ambos equipos con la **misma clave**; cuando se da esta coincidencia, Windows envía las credenciales en segundo plano y el servidor lo valida automáticamente sin solicitar nada.
- **Qué hacer con** **b1w11cli** **:** Para que `b1w11cli` acceda directamente a `W11-SRV` sin pedir contraseña, habría que crear un usuario llamado `b1w11cli` en el servidor con exactamente la misma contraseña que utiliza en el equipo cliente.

---

### **2. Explica para qué sirve el `juan` del cliente y para qué sirve el `juan` del servidor. ¿Cuál de los dos tiene los permisos sobre la carpeta?**

- **juan** **del cliente (** **W11-CLI\juan** **):** Sirve exclusivamente para iniciar sesión de forma local en el ordenador cliente y permitir que el usuario acceda a su escritorio.
- **juan** **del servidor (** **W11-SRV\juan** **):** Sirve para que el servidor identifique a ese usuario cuando llega por la red y determine qué acciones tiene permitidas dentro de sus carpetas y recursos.
- **Cuál tiene los permisos:** El **juan** **del servidor** es el que posee los permisos sobre la carpeta compartida y los archivos. Al conectarse por red, el servidor traduce el acceso del cliente a su propia cuenta local `W11-SRV\juan`.

---

### 3. Explica la diferencia entre **permisos del recurso compartido** y **permisos NTFS**. Inventa un ejemplo en el que una deje pasar y la otra no.

- **Diferencia:**
    - **Permisos del recurso compartido:** Se configuran en la pestaña _Compartir_ y actúan como la primera puerta de acceso para las conexiones que entran desde la red.
    - **Permisos NTFS:** Se configuran en la pestaña _Seguridad_ y controlan lo que se puede hacer directamente sobre los archivos y carpetas del disco duro, aplicándose tanto a usuarios locales como a los que entran por red.
    - Si ambas reglas difieren, el sistema aplica siempre la condición **más restrictiva**.
- **Ejemplo donde una deja pasar y la otra no:**
    - En los permisos del recurso compartido damos permiso de **Control total** a `Todos` (la red deja pasar cualquier intento de lectura o escritura). Sin embargo, en la pestaña _Seguridad_ (permisos NTFS), le quitamos los permisos de escritura a `juan` o asignamos solo **Lectura** a `Usuarios autentificados`. Cuando `juan` intente crear o eliminar un archivo a través de la red, el recurso compartido le dejará entrar, pero el sistema de archivos NTFS bloqueará la operación.

---

### 4. `maria` ha borrado un archivo de `juan`, y `ana` uno de `pedro`. Pon un ejemplo **real** de oficina en el que esto sea un problema serio. ¿Qué cambiarías?

- **Ejemplo real de oficina:** En una gestoría o departamento de contabilidad, `juan` prepara el borrador del cierre trimestral de impuestos. `maria` entra en la carpeta común y borra sin querer el documento. Como los archivos eliminados a través de una carpeta compartida en red **no pasan por la Papelera de reciclaje** y se eliminan permanentemente, la empresa pierde un trabajo crítico a pocas horas de presentar las declaraciones a la administración, arriesgándose a sanciones económicas.
- **Qué cambiarías:** En lugar de dar permisos de **Modificar** a todos los usuarios de forma global, cambiaría la estructura de permisos NTFS. Asignaría a cada empleado una carpeta propia con permisos de escritura/borrado y configuraría la carpeta compartida general con permisos de **solo lectura** para la mayoría de los usuarios, o restringiría el permiso explícito de eliminación para evitar que un usuario pueda borrar el trabajo creado por otro.

---

### **5. En la empresa de tu tío hay 15 ordenadores en grupo de trabajo y 15 empleados. Una empleada cambia su contraseña. ¿Qué hay que hacer para que siga entrando en la carpeta compartida? ¿Qué te sugiere eso?**

- **Qué hay que hacer:** Habría que ir al ordenador servidor donde está alojada la carpeta compartida (y a cualquier otro equipo compartido de la red) y cambiar manualmente la contraseña de la cuenta de esa empleada para que vuelva a ser idéntica a la nueva clave que ha puesto en su cliente.
- **Qué me sugiere:** Esto demuestra que los **Grupos de Trabajo no son escalables**. Gestionar usuarios y contraseñas de forma descentralizada equipo por equipo se convierte en una tarea ineficiente ("un infierno") cuando aumenta el volumen de ordenadores o personal. Sugiere la necesidad de implementar un **Dominio de Active Directory**, donde las cuentas y contraseñas se gestionan de forma centralizada en un único servidor.

---

### **6. ¿Por qué un tutorial que comparte la carpeta con la cuenta de invitado no funciona en Windows 11 actual? Explícalo sin copiar el Fundamento.**

- **Explicación:** En las versiones modernas de Windows 11 (a partir de la versión 24H2), Microsoft requiere obligatoriamente que las conexiones de red mediante el protocolo SMB estén **firmadas digitalmente** para garantizar su autenticidad. La cuenta de Invitado se caracteriza por permitir accesos anónimos sin clave, lo cual impide realizar el firmado de la sesión. Como medida de protección frente a ciberataques y suplantaciones de servidores, Windows 11 bloquea de manera predeterminada el acceso a través de la cuenta de invitado.

---

## **🔗 Enlaces**

- **Vídeo de esta fase:** https://youtu.be/MgUVXH-bRjk
- **Playlist:** B1_Entorno - https://www.youtube.com/playlist?list=PLe4-18O8Gj-Y
---

## **💭 Dudas / a repasar**

No tuve dudas