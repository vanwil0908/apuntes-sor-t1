- **Alumno:** Vanessa Victoria Wilczek
- **Bloque:** B1 — Entorno
- **Fase / ejercicio:** Fase B1.16.a
- **Fecha de inicio:** 10/12/2026
- **Fecha de entrega:** 10/12/2026

---
b1w11srv

| Dato                   | `W11-SRV`                        | `W11-CLI`                        |
| :--------------------- | :------------------------------- | :------------------------------- |
| SID del equipo         | 2910220288-2504830943-3349858975 | 1487056258-2939743377-3220986930 |
| Dirección IP           | 192.168.100.3                    | 192.168.100.4                    |
| Máscara                | 255.255.255.0                    | 255.255.255.0                    |
| Puerta de enlace       | 192.168.100.1                    | 192.168.100.1                    |
| Servidor DNS           | 192.168.1.1                      | 192.168.1.1                      |
| Servidor DHCP          | 192.168.100.2                    | 192.168.100.2                    |
| Dirección física (MAC) | 08-00-27-11-68-F6                | 08-00-27-C7-B0-94                |
## 🎯 Qué se pedía

**Crear y configurar un laboratorio con dos máquinas virtuales Windows 11 Pro en VirtualBox** (`B1-W11-SRV` y `B1-W11-CLI`), conectadas mediante una **Red NAT personalizada** (`192.168.100.0/24`). El objetivo principal es **aprender a identificar y explicar los cinco datos clave de red**, comprobar que ambas instalaciones tienen **identificadores de seguridad (SID) diferentes, ajustar el perfil de red a Privado**, permitir el ping bidireccional mediante el firewall y asignar una IP fija estática al servidor.

## ⌨️ Comandos y pasos importantes

- `comando` — para qué sirve.

## 🛠️ Qué he hecho

- `hostname` — Muestra el nombre asignado al equipo dentro del sistema operativo.

- `whoami /user` — Muestra el usuario actual y el **SID del equipo** (su identificador único interno o DNI de Windows).

- `ncpa.cpl` — Abre las Conexiones de red en el Panel de control para consultar la ventana de **Detalles** o cambiar la configuración IPv4.

- `ipconfig /all` — Muestra la configuración detallada de todas las tarjetas de red (IP, Máscara, Puerta de enlace, DNS, DHCP y dirección MAC).

- `Get-NetConnectionProfile` — Muestra el **perfil de red actual** (Pública o Privada) de la interfaz de red.

- `Set-NetConnectionProfile -InterfaceAlias "Ethernet" -NetworkCategory Private` — Cambia la interfaz seleccionada a **perfil Privado** desde PowerShell.

- `wf.msc` — Abre la consola de **Firewall de Windows Defender con seguridad avanzada** para crear o modificar reglas de tráfico.

- `New-NetFirewallRule` — Crea una nueva regla de entrada en el cortafuegos (usado para autorizar la solicitud de eco ICMPv4 / ping).
- ping <192.168.100.x> —— Envíos de paquetes ICMPv4 a una dirección IP para comprobar la **conectividad y comunicación bidireccional entre máquinas.
- `Get-NetRoute -DestinationPrefix 0.0.0.0/0` — Consulta la **tabla de rutas** y verifica a través de qué pasarela o puerto (`NextHop`) sale el tráfico destinado fuera de la red local.
- `New-NetIPAddress` — Establece una **dirección IP fija y máscara de subred** en la tarjeta de red desde línea de comandos.
- nslookup < dominio > — Realiza consultas al **servidor DNS** para comprobar la resolución de nombres de dominio e Internet.


## 🚩 Qué me ha fallado y cómo lo he resuelto

- **Creación de la Red NAT**: En las herramientas globales de VirtualBox, creé la red `B1_LAB` asignando el rango `192.168.100.0/24` y dejando habilitado el servidor DHCP.

- **Configuración de las máquinas virtuales**: Creé `B1-W11-SRV` y `B1-W11-CLI` con 4096 MB de RAM, 4 vCPU, gráfico VBoxSVGA (sin aceleración 3D), **EFI activado** y TPM 2.0 habilitado. Marqué expresamente la opción de **Omitir instalación desatendida**.

- **Instalación de Windows 11 Pro**: Instalé el sistema operativo desde la ISO en ambas máquinas virtuales manteniendo el **cable de red desmarcado** para crear usuarios locales (`b1w11srv` y `b1w11cli`) sin cuenta de Microsoft.

- **Asignación de nombre y verificación de SID**: Renombré las máquinas a `W11-SRV` y `W11-CLI` y ejecuté `whoami /user` para verificar que cada instalación generó un SID distinto.

- **Conexión de red y lectura de parámetros**: Conecté el cable virtual en la configuración de VirtualBox, inicié ambas VM y leí los cinco datos de red mediante `ncpa.cpl` e `ipconfig /all`.

- **Configuración del Firewall y Perfil**: Cambié la red a perfil **Privado** en ambas máquinas y creé la regla de entrada para ICMPv4 (ping entrante) habilitada exclusivamente para el perfil privado.

- **Verificación de conectividad y rutas**: Ejecuté `ping` en ambos sentidos para confirmar respuesta del 0 % de paquetes perdidos y comprobé la ruta por defecto (`Get-NetRoute`).
- **IP fija en el servidor**: Verifiqué que la IP `192.168.100.10` no estuviera en uso y la asigné de forma estática en `W11-SRV`. Al reiniciar la máquina, comprobé que `DHCP habilitado` indicaba `No`.
- **Instantáneas de control**: Guardé el estado actual de las dos VM mediante la instantánea `Red OK`.

## 🤔 Respuestas a las preguntas

- **¿Por qué Windows 11 exige EFI y TPM, y qué pasaría si no los activas?** 

Windows 11 exige **EFI** porque es el firmware moderno donde reside el **Arranque Seguro (** **Secure Boot** **)**, el cual comprueba que el código cargado al encender esté firmado digitalmente para frenar el malware que intenta ejecutarse antes que el sistema operativo. Exige **TPM 2.0** porque es un chip criptográfico que mide la integridad del arranque y almacena las claves necesarias para la protección de credenciales y el cifrado de disco con **BitLocker**. Si no los activas en la VM, la instalación se detiene con el error _"Este equipo no puede ejecutar Windows 11"_ o la máquina no consigue arrancar

- **¿Por qué se instala Windows con el cable desconectado? ¿Qué te ahorras?** 

 Se instala con el cable desconectado para evitar que el asistente de instalación detecte Internet y obligue a iniciar sesión con una **cuenta online de Microsoft**. Te ahorras vincular o crear una cuenta de correo de Microsoft, lo que permite crear directamente una **cuenta de usuario local** independiente en el equipo (`b1w11srv` / `b1w11cli`).

- **Explica con tus palabras los cinco datos de red, con el ejemplo de tu tabla.**

1. **Dirección IP**: Identificador único de la máquina en la red local (ej. `192.168.100.10`). Corresponde a "tu número de piso".
2. **Máscara de subred**: Define los límites de la red local (ej. `255.255.255.0` o `/24`). Determina qué equipos son _"vecinos directos"_ (los que comparten los tres primeros números de la IP) con los que hablas sin pasar por un router.
3. **Puerta de enlace predeterminada**: Dirección IP del router de la red (ej. `192.168.100.1`). Es el equipo al que se le entrega todo el tráfico destinado fuera de la red local (_"el portero del edificio"_).
4. **Servidor DNS**: Servicio encargado de traducir nombres de dominio comprensibles (_como www.google.es_) en direcciones IP numéricas (_"la guía telefónica"_).
5. **Servidor DHCP**: Servidor que distribuye automáticamente los parámetros de red (IP, máscara, puerta de enlace y DNS) a las máquinas conectadas (_"la administración de la finca"_)[.

- **¿Por qué la puerta de enlace es la** **.1** **en esta red?** 

Porque en la **Red NAT de VirtualBox** (`192.168.100.0/24`), VirtualBox actúa como el router virtual de la red local y asigna por defecto la primera dirección IP utilizable del rango (`.1`) para dar salida a las máquinas virtuales hacia el exterior e Internet.

- **Has clonado una máquina en vez de instalar dos veces. ¿Qué comprobación lo detecta, y qué fallará después?** 

Se detecta comprobando el **SID del equipo** mediante el comando `whoami /user`. Al clonar una VM instalada, ambas copias mantienen exactamente el mismo número de SID (su _"DNI interno"_). El `ping` seguirá funcionando porque no requiere autenticación. Sin embargo, fallará la autenticación entre equipos en la red: cuando intenten compartir carpetas (práctica B1.16b), impresoras (B1.16d) o acceder por Escritorio Remoto (B1.16f), Windows denegará el acceso mostrando el mensaje _"la contraseña no es válida"_, aunque se introduzca correctamente.

- **¿Por qué el ping falla la primera vez, si las dos máquinas están bien conectadas?** 

Falla porque el **Firewall de Windows Defender** viene configurado de fábrica para descartar las peticiones de eco ICMPv4 no solicitadas]. Además, al conectar la tarjeta, Windows clasifica la red inicialmente como **Pública**, un perfil de alta seguridad que impide que otros ordenadores de la red descubran la máquina.

- **¿Qué cambia en la tarjeta del servidor después del Paso 8? Mira las líneas «DHCP habilitado» y «Servidor DHCP».** 

Al asignar manualmente la IP estática en `W11-SRV`, la línea **«DHCP habilitado»** pasa de marcar _"Sí"_ a cambiar a "No". Además, la línea **«Servidor DHCP»** desaparece por completo de la ventana de detalles y de la consulta `ipconfig /all`, puesto que la IP no proviene de ninguna asignación dinámica.

- **¿Por qué el servidor lleva IP fija y el cliente no?**

El servidor presta servicios continuos a otros equipos de la red y **debe mantener una ubicación IP fija y predecible**. Si cambiase de IP por DHCP, los clientes perderían el acceso a sus carpetas o servicios compartidos. El cliente no ofrece servicios a la red, por lo que su IP puede cambiar mediante DHCP sin afectar al funcionamiento del resto de equipos.

- **En una empresa, ¿qué equipos llevarían IP fija y cuáles DHCP? Explícalo con el caso de la gestoría**.

**IP Fija**: Todos los dispositivos centrales que ofrecen servicios o deben ser localizados en todo momento. En una gestoría, llevarían IP fija el **servidor de archivos/bases de datos** (donde se guardan las facturas y datos de clientes), la **impresora/escáner multifunción** de la oficina, los **routers/firewalls** y las cámaras de seguridad IP.
**DHCP**: Todos los puestos de trabajo finales y dispositivos cliente. En la gestoría, llevarían DHCP los **ordenadores de escritorio de los empleados**, los **portátiles**, los teléfonos IP de mesa y los dispositivos móviles de clientes o visitas.

## 🔗 Enlaces

- **Vídeo de esta fase:** https://youtu.be/yljbH8G0MOU
- **Playlist:** B1_Entorno https://www.youtube.com/playlist?list=PLe4-18O8Gj-Y

## 💭 Dudas / a repasar

- Tengo todo claro