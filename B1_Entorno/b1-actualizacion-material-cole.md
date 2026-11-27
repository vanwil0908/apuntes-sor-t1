- **Alumno:** Vanessa Wilczek
- **Bloque:** B1 — Entorno
- **Fase / ejercicio:** Fase b.1
- **Fecha de inicio:** 27/11/2026
- **Fecha de entrega:** 27/11/2026

---

## 🎯 Qué se pedía

La tarea solicitaba actualizar el material del Bloque 1 sustituyendo completamente la copia antigua del repositorio por la nueva versión reorganizada por el profesor, ell objetivo era mantener el repositorio en GitHub exactamente con el mismo nombre (bloque-1-entorno), configurado como público y creado mediante (Use this template) para disponer de un historial propio.

## ⌨️ Comandos y pasos importantes

- **cd ~**: Comando para situarse en el directorio personal del usuario dentro de Git Bash.

- **git clone git@github.com:TU-USUARIO/bloque-1-entorno.git B1_Entorno**: Comando para clonar el repositorio especificando explícitamente el nombre de la carpeta local

- **ls**: Comando para listar el contenido del directorio y verificar la existencia de las tres carpetas de laboratorio

- **git log --oneline -1**: Comando para inspeccionar el último commit registrado y validar su fecha.

- **git add .**, **git commit -m "..."** y **git push**: Comandos necesarios para guardar y subir la entrada de bitácora al repositorio personal de apuntes

## 🛠️ Qué he hecho

Comprobé previamente en GitHub que no tuviera información o apuntes personales guardados en el repositorio antiguo sin haberlos movido antes al repositorio de apuntes (`apuntes-sor-t1`). Eliminé el repositorio antiguo `bloque-1-entorno` desde la interfaz web de GitHub accediendo a Settings, Danger Zone; Delete this repository. Cerré  la consola de comandos, y procedí a borrar manualmente la carpeta local `B1_Entorno` en mi equipo. Accedí al repositorio base del profesor, seleccioné la opción Use this template ; Create a new repository, le asigné el nombre `bloque-1-entorno` y lo configuré como Público. Abrí Git Bash, me desplacé a la carpeta personal (`cd ~`) y cloné el nuevo repositorio obligando a que la carpeta local se denominara `B1_Entorno`.
Comprobé la correcta actualización ejecutando `ls` para listar las carpetas y `git log --oneline -1` para asegurar la fecha del commit. Creé el archivo de bitácora `b1-actualizacion-material-cole.md` en la ruta `00_Apuntes/Trimestre_N/B1_Entorno/`, respondí a las seis preguntas y realicé el `git push` para subirlo a GitHub.

## 🚩 Qué me ha fallado y cómo lo he resuelto

No me dieron fallos.

## 🤔 Respuestas a las preguntas

¿Qué tres carpetas tiene el repositorio nuevo y qué guarda cada una?

- El repositorio nuevo incluye las carpetas B1_Lab_VirtualBox/ **,** B1_Lab_HyperV/ **y** B1_Lab_Comun/.
- B1_Lab_VirtualBox/ Guarda las fichas de laboratorio B1.14a-c y las tres versiones de la práctica B1.16a destinadas a VirtualBox.
- B1_Lab_HyperV/: Almacena las fichas B1.15a-b y las dos versiones de B1.16a para Hyper-V[.
- B1_Lab_Comun/: Contiene las fichas B1.16b-g y el chuletario, materiales que son válidos independientemente del hipervisor que se utilice.

¿Por qué el segundo argumento de git clone es obligatorio? ¿Qué habría pasado sin él?

- El segundo argumento (B1_Entorno) es obligatorio porque indica a Git el nombre personalizado que debe tener la carpeta local en el equipo. Sin este argumento, Git habría creado la carpeta con el nombre por defecto del repositorio (bloque-1-entorno), lo que provocaría descuadres con las rutas y comandos utilizados a lo largo del curso.

¿Qué se puede deshacer: borrar la carpeta local o borrar el repositorio de GitHub? Explícalo con tus palabras.

Borrar el repositorio en GitHub es una acción irreversible que no se puede deshacer, ya que GitHub no dispone de papelera de reciclaje ni guarda una copia tras la eliminación. Por el contrario, borrar la carpeta local puede ser reversible o recuperable a través de la papelera del sistema operativo o bien mediante la clonación previa o posterior del contenido respaldado en la nube.

¿Con qué comando compruebas que estás en la versión nueva y no en la vieja?
¿Qué tiene que decir la respuesta?

- La verificación se realiza ejecutando los comandos **ls** **y** **git log --oneline -1** dentro del directorio clonado.
- Al ejecutar **ls** , la respuesta debe listar las tres carpetas principales ( **B1_Lab_VirtualBox** ,B1_Lab_HyperV y B1_Lab_Comun ).
- Al ejecutar **git log --oneline -1** , el resultado debe devolver un commit con la fecha **2026-11-26**.

¿Qué es Use this template y en qué se diferencia de un fork? ¿Por qué aquí no se hace fork?

Use this template es una herramienta de GitHub que permite crear un repositorio totalmente nuevo utilizando otro como punto de partida sin arrastrar su historial completo. Se diferencia de un fork en que el fork se mantiene vinculado de manera permanente al repositorio original y arrastra todo su historial de cambios previa intervención.
Aquí no se hace fork porque se requiere que cada estudiante tenga su propia copia limpia, independiente y con su propio historial e identidad.


¿Había algo tuyo en el repositorio viejo? Si lo había, ¿dónde lo guardaste?

- Si existía algún apunte, nota o captura personal en el repositorio viejo, debió ser copiado con anterioridad al repositorio personal de apuntes ( apuntes-sor-t1 ).
- Las notas personales del curso deben ubicarse siempre en la carpeta correspondiente dentro de apuntes-sor-t1 y no en el repositorio del laboratorio.
## 🔗 Enlaces

- **Vídeo de esta fase:** https://youtu.be/Jlysj7_Y5wk
- **Playlist:** B1_Entorno

## 💭 Dudas / a repasar

Todas mis dudas se resolvieron en clase.