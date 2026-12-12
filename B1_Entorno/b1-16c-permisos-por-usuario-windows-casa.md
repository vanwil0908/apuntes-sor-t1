 **Alumno:** Vanessa Victoria Wilczek
- **Bloque:** B1 — Entorno
- **Fase / ejercicio:** Fase B1.16.c
- **Fecha de inicio:** 12/12/2026
- **Fecha de entrega:** 12/12/2026


Predicción:

| Usuario | Ver que existe `Compartida` | Abrir la carpeta | Leer un archivo | Crear un archivo | Borrar un archivo |
| :------ | :-------------------------: | :--------------: | :-------------: | :--------------: | :---------------: |
| juan    |             si              |        si        |       si        |        si        |        si         |
| pedro   |             si              |        si        |       si        |        si        |        si         |
| maria   |             si              |        no        |       si        |        no        |        no         |
| ana     |             no              |        no        |       no        |        no        |        no         |
Lo que paso:

| Turno | Usuario | Qué intenta                                                    | Qué debe pasar                     |
| :---: | :------ | :------------------------------------------------------------- | :--------------------------------- |
|   1   | `juan`  | Crear `juan_2.txt` y borrar `ana_1.txt`                        | ✅ Las dos cosas                    |
|   2   | `pedro` | Crear `pedro_3.txt` y borrar `servidor_5.txt`                  | ✅ Las dos cosas                    |
|   3   | `maria` | Abrir `pedro_2.txt`, crear `maria_2.txt` y borrar `juan_2.txt` | ✅ Lo abre · ❌ No crea · ❌ No borra |
|   4   | `ana`   | Abrir `S:`, y ver en `\\W11-SRV` si existe `Compartida`        | ✅ Ve que existe · ❌ No entra       |
## **🎯 Qué se pedía**

- **Práctica:** B1.16c — Permisos por usuario en la carpeta compartida (Windows y Windows).

- **Objetivo principal:** Aplicar el **principio de mínimo privilegio** en la carpeta compartida `C:\Compartida` dentro de `W11-SRV`. Se debe pasar de una configuración donde todos los usuarios tienen los mismos permisos por pertenecer a un grupo (B1.16b) a una donde cada uno tenga permisos individuales en la pestaña **Seguridad (NTFS)**:
    - `juan` y `pedro` (gestores): Permiso de **Modificar** (leer, crear, cambiar y borrar).
    - `maria` (becaria): Permiso de **Lectura y ejecución** (consultar/leer documentos, pero sin capacidad de crear ni borrar).
    - `ana` (mantenimiento): **Sin presencia en la lista** (acceso denegado; no debe ver ni acceder a ningún documento).

- **Demostración:** Comprobar el cambio analizando el **acceso efectivo** en Windows Server y realizando una ronda de pruebas real iniciando sesión con cada usuario desde su unidad `S:` en el cliente `W11-CLI`.

---

## **⌨️ Comandos y pasos importantes**

### **Comandos principales (Plan B / PowerShell elevado y cliente)**

- **Ver permisos NTFS:** `icacls C:\Compartida`.

- **Asignar permisos explícitos a cada usuario y administrador:** `icacls C:\Compartida /grant:r "*S-1-5-32-544:(OI)(CI)F" "*S-1-5-18:(OI)(CI)F" "juan:(OI)(CI)M" "pedro:(OI)(CI)M" "maria:(OI)(CI)RX"`.

- **Deshabilitar herencia y remover permisos heredados:** `icacls C:\Compartida /inheritance:r`.

- **Eliminar grupos sobrantes:** `icacls C:\Compartida /remove "*S-1-5-11" "*S-1-5-32-545" "*S-1-3-0"`.

- **Comprobar la lista heredada en un archivo de la carpeta:** `icacls C:\Compartida\pedro_2.txt`.

- **Comandos en cliente (** **W11-CLI** **):** `Get-Content S:\pedro_2.txt`, `New-Item -Path S:\maria_2.txt -ItemType File`, `Remove-Item -Path S:\juan_2.txt` y `net view \\W11-SRV`.

### **Pasos importantes (Plan A / Ventanas)**

1. **Acceso elevado:** Abrir **Administración de equipos** (`compmgmt.msc`) como administrador para trabajar con privilegios elevados.

2. **Revisión inicial:** Acceder a _Recursos compartidos → Compartida → Propiedades → Seguridad_ y comprobar en la pestaña _Acceso efectivo_ que `maria` y `ana` pueden crear y borrar archivos antes del cambio.

3. **Cortar herencia:** En _Opciones avanzadas_, pulsar **Deshabilitar herencia** y seleccionar **Convertir los permisos heredados en permisos explícitos en este objeto**.

4. **Modificar la ACL:** Desde el botón **Editar**, eliminar los grupos `Usuarios autentificados`, `Usuarios` y `CREATOR OWNER` Mantener a `Administradores` y `SYSTEM` con Control total.

5. **Añadir usuarios:** Agregar a `juan` y `pedro` con el permiso **Modificar**, a `maria` solo con **Lectura y ejecución**, y no agregar a `ana`.

6. **Verificación:** Confirmar en _Opciones avanzadas_ que quedan exactamente **cinco filas** con herencia desactivada y volver a comprobar el _Acceso efectivo_.

7. **Pruebas en cliente:** Iniciar sesión en `W11-CLI` con cada cuenta para validar los accesos desde la unidad `S:`.

---

## **🛠️ Qué he hecho**

1. En el servidor `W11-SRV`, ejecuté `compmgmt.msc` con permisos de administrador para abrir **Administración de equipos** en modo elevado.

2. Navegué hasta la pestaña **Seguridad** de la carpeta `Compartida` y verifiqué en **Acceso efectivo** que, inicialmente, tanto `maria` como `ana` podían crear y eliminar archivos debido a los permisos de grupo inherited de la práctica anterior.

3. Completé la tabla de predicción indicando qué acciones debería poder realizar cada usuario tras los cambios.

4. En la ventana **Opciones avanzadas**, deshabilité la herencia seleccionando la opción de **convertir los permisos heredados en explícitos**.

5. Abrí la ventana de edición de permisos y **eliminé los grupos** `Usuarios autentificados`, `Usuarios` y `CREATOR OWNER`, conservando a `Administradores` y `SYSTEM`.

6. Agregué manualmente a los usuarios `juan` y `pedro` con el permiso **Modificar**, y a `maria` únicamente con **Lectura y ejecución**.A la usuaria `ana` **no la agregué** a la lista.

7. Guardé los cambios y comprobé en **Opciones avanzadas** que la lista final contenía exactamente **5 filas** y ninguna heredada.

8. Verifiqué de nuevo el **Acceso efectivo** de los cuatro usuarios para validar que `juan` y `pedro` mantenían permisos completos, `maria` perdía los permisos de creación y borrado, y `ana` quedaba sin acceso.

9. En la máquina `W11-CLI`, inicié sesión individualmente con cada usuario para realizar la ronda en la unidad `S:`:

- Con `juan` y `pedro`: Creé y eliminé los archivos asignados correctamente.
- Con `maria`: Pude abrir los archivos para lectura, pero al intentar crear o borrar recibí el mensaje de **Acceso denegado**.
- Con `ana`: Pude ver que la carpeta `Compartida` existía en `\\W11-SRV`, pero al intentar acceder obtuve un **Acceso denegado**.

1. Comprobé desde PowerShell elevado en `W11-SRV` que en la carpeta quedaban **cuatro archivos** en total (`pedro_2.txt`, `maria_1.txt`, `juan_2.txt` y `pedro_3.txt`).

2. Realicé las instantáneas requeridas en las máquinas virtuales y finalicé el ejercicio.

---

## **🚩 Qué me ha fallado y cómo lo he resuelto**

Me fallo al intentar acceder a la carpeta desde el usuario de juan, entonces lo que hice fue eliminar los usuarios de juan en las maquinas virtuales y crearlos de 0 con los pasos que pedía.

---

## **🤔 Respuestas a las preguntas**

1. **Por qué cortar la herencia no fue suficiente para quitarle a** **maria** **el permiso de borrar:** 

Al cortar la herencia eligiendo la opción de convertir los permisos heredados en explícitos, la lista de control de acceso (ACL) se mantiene exactamente igual que estaba. Los grupos `Usuarios autentificados` y `Usuarios` permanecen explícitamente en la lista con permiso de _Modificar_. Como `maria` pertenece a esos grupos, sigue pudiendo crear y borrar archivos hasta que no se eliminen dichos grupos de la lista.

2. **El recurso compartido dice** **Todos: control total** **. ¿Por qué** **maria** **no puede borrar? ¿Y si se cambiara a** **Todos: leer** **, qué pasaría con** **juan** **?** 

`maria` no puede borrar porque al acceder por red actúan dos cerraduras (permiso de recurso compartido y permiso NTFS) y siempre prevalece la restricción **más estricta**. Al tener en NTFS únicamente _Lectura y ejecución_, prima esa limitación sobre el recurso compartido. Si el recurso compartido se cambiara a _Todos: leer_, `juan` tampoco podría crear ni borrar por la red, ya que la restricción del recurso compartido (Lectura) prevalecería sobre su permiso NTFS de Modificar.

3. **Ejemplo real donde sería mejor que** **ana** **ni siquiera supiera que la carpeta existe:** 

En departamentos confidenciales, como el departamento de **Recursos Humanos** (con carpetas que contienen nóminas, despidos o datos médicos) o en carpetas de directivos con información financiera confidencial. En estos casos es preferible que los empleados de otros departamentos o personal externo no sepan que la carpeta existe para evitar intentos de filtración o inspección no autorizada.

4. **Forma mejor de organizarlo si se incorporan más becarios:** 

En lugar de añadir usuarios individualmente a la lista NTFS, lo ideal es crear un **grupo de seguridad** en Windows (por ejemplo, `Becarios` o `Lectores_Compartida`), conceder a ese grupo el permiso de _Lectura y ejecución_ en la pestaña Seguridad de la carpeta, y simplemente añadir las nuevas cuentas de los becarios como miembros de dicho grupo.

5. **Comparación entre la tabla de predicción y el resultado real:** 

Todas las casillas de la tabla de resultado coincidieron con la predicción inicial. La casilla más compleja de predecir fue la de `ana` en la unidad `S:`, puesto que aunque la usuaria puede listar `\\W11-SRV` y ver que el recurso compartido existe, al no figurar en la lista NTFS de la carpeta recibe un _Acceso denegado_ inmediato al intentar abrirla o al montar la unidad.

6. **Por qué Administradores y SYSTEM tienen que estar siempre en la lista:** 

La cuenta `SYSTEM` la utiliza el propio sistema operativo y los servicios para tareas internas como la ejecución de procesos y la realización de **copias de seguridad**. El grupo `Administradores` requiere acceso para la gestión y mantenimiento técnico del servidor. Si se eliminan de la lista, ni los administradores ni los sistemas automáticos de respaldo podrían acceder al contenido.

7. **Por qué el Explorador no te dejó entrar en** **C:\Compartida** **siendo administrador y por qué** **Administración de equipos** **sí pudo:** 

El Explorador de archivos no se ejecuta de forma elevada debido a la **restricción del Control de cuentas de usuario (UAC)**. Al quitar el grupo _Usuarios_ de la lista y no añadir explícitamente a la cuenta del administrador, el Explorador en modo estándar no tiene permiso para entrar. En cambio, **Administración de equipos** (`compmgmt.msc`) se ejecuta siempre de forma elevada (tras aceptar el aviso del UAC), lo que le permite a la ventana usar privilegios administrativos para modificar la seguridad NTFS.

---

## **🔗 Enlaces**

- **Vídeo de esta fase:** https://youtu.be/MgUVXH-bRjk
- **Playlist:** B1_Entorno, https://www.youtube.com/playlist?list=PLe4-18O8Gj-Y

---

## **💭 Dudas / a repasar**

No me ha quedado ninguna duda.

---

