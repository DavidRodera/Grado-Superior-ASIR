---
tipo: "PRÁCTICA"
title: "Práctica del RA3: Seguridad Perimetral"
author: "David Rodera - José Santos - 08/12/2026"
subject: "Seguridad y Alta Disponibilidad (SAD)"
curso: "2º Administración de Sistemas Informáticos en Red (2ºASIR)"
footer: "Práctica RA3. Seguridad y Alta Disponibilidad. ASIR"
---

# 0. Objetivo de la práctica

El objetivo principal de esta práctica es implementar, configurar y auditar distintos mecanismos fundamentales de la seguridad perimetral y el control de accesos en entornos Linux. A través del desarrollo de tres laboratorios prácticos, buscaremos consolidar los conceptos teóricos abordados en clase mediante herramientas estándar de auditoría de contraseñas, detección de intrusiones en red y bastionado de acceso remoto.

## Partes de la práctica

| Práctica | Descripción |
| :--- | :--- |
| **1. Auditoría con John the Ripper** | Descifrado de un hash criptográfico `snefru-128` mediante ataque de diccionario con `rockyou.txt` en Ubuntu 24. |
| **2. Detección IDS con Snort** | Despliegue y configuración de Snort junto a `rsyslog` para detectar tráfico ICMP y escaneos `nmap` en una red NAT. |
| **3. Bastionado de OpenSSH y UFW** | Configuración segura del servicio SSH (puerto personalizado, restricción de usuarios/IPs y cortafuegos UFW). |

\newpage

# Práctica 1: Descifrado de contraseñas con John the Ripper

La auditoría de contraseñas permite evaluar la robustez de las credenciales almacenadas en un sistema frente a ataques de diccionario o fuerza bruta. Dado que los sistemas operativos y aplicaciones no almacenan las claves en texto plano sino mediante funciones *hash* criptográficas, utilizaremos **John the Ripper** para comprobar cómo se puede recuperar una contraseña débil a partir de su resumen criptográfico.

::: warning
Los ejercicios y conocimientos contenidos en esta práctica tienen un propósito exclusivamente formativo dentro de un entorno de laboratorio controlado, por lo que nunca deberán emplearse con fines maliciosos ni fuera de sistemas autorizados.
:::

## Parte 1: Preparación del hash e instalación

### 1.1. Instalación de John the Ripper (Versión Jumbo)

En primer lugar, actualizaremos los repositorios del sistema e instalaremos la versión **Jumbo** de John the Ripper mediante `snap`. A diferencia del paquete estándar disponible en los repositorios oficiales de `apt`, la edición Jumbo incorpora soporte para una gama mucho más amplia de algoritmos de cifrado y *hash*, entre los que se encuentra `snefru-128`.

```terminal
sudo apt update
sudo snap install john-the-ripper
```
\imagen[width=1\textwidth]{fotos/img1.png}

::: note
Usaremos `snap` de Snap Store para instalar la herramienta **john-the-ripper** en vez de `apt` debido a que esta no se encuentra en el repositorio oficial de Ubuntu.
:::

### 1.2. Preparación del hash

A continuación, guardaremos en el archivo `pwdavidjose.txt` el hash **snefru-128** interceptado:

```terminal
echo "416c46988325682c379a0998412f39ea" > pwdavidjose.txt
cat pwdavidjose.txt
```

\newpage

## Parte 2: Descarga del diccionario y ejecución del ataque

### 2.1. Obtención y descompresión del diccionario

Para realizar el ataque del diccionario, descargaremos el listado de contraseñas filtradas rockyou.txt.gz desde el repositorio indicado y lo descomprimiremos:

```terminal
curl -L https://raw.githubusercontent.com/praetorian-inc/Hob0Rules/master/wordlists/rockyou.txt.gz -o rockyou.txt.gz
gunzip rockyou.txt.gz
```

\imagen[width=0.85\textwidth]{fotos/img2.png}

###  2.2. Descifrado del hash

Una vez hecho, ejecutaremos john-the-ripper indicando explícitamente el formato criptográfico mediante --format=snefru-128 y la ruta del diccionario con --wordlist=rockyou.txt:

```terminal
john-the-ripper --format=snefru-128 --wordlist=rockyou.txt pwdavidjose.txt
```

Finalmente, consultaremos la contraseña recuperada y almacenada en la caché local (.pot) mediante el parámetro --show:

```terminal
john-the-ripper --format=snefru-128 --show pwdavidjose.txt
```

\imagen[width=1\textwidth]{fotos/img3.png}

# Práctica 2: Detección de intrusos mediante un sistema IDS con Snort

Un sistema de detección de intrusiones (**IDS**) analiza el tráfico de red en tiempo real en busca de firmas o patrones anómalos que puedan indicar un reconocimiento o ataque. En esta práctica desplegaremos **Snort** sobre una máquina víctima (Ubuntu 20), redirigiremos sus alertas a través de `rsyslog` y comprobaremos su capacidad de detección lanzando tráfico ICMP y un escaneo de puertos con **Nmap** desde una máquina atacante (Ubuntu 24) dentro de una red aislada.

## Parte 1: Preparación de la red de laboratorio en VirtualBox

### 1.1. Creación de la Red NAT aislada (192.168.100.0/24)

En primer lugar, crearemos una red virtual aislada en VirtualBox para comunicar ambas máquinas virtuales dentro del mismo segmento de red sin interferir con la red física del anfitrión. Para ello, accederemos en el administrador de VirtualBox a **Archivo → Herramientas → Red** (`Ctrl + H`), seleccionaremos la pestaña **Redes NAT** y crearemos una nueva red con el prefijo `192.168.100.0/24` y el servidor DHCP habilitado.

\imagen[width=0.6\textwidth]{fotos/img4}

### 1.2. Asignación del adaptador de red en ambas máquinas virtuales

A continuación, configuraremos el **Adaptador 1** tanto en la máquina víctima (Ubuntu 20) como en la máquina atacante (Ubuntu 24) en modo **Red NAT**, vinculándolo a la red `NatNetworkDavidJose` recién creada. Tras arrancar ambos sistemas, comprobaremos el direccionamiento IP asignado por DHCP mediante `ip -br a`:

\imagen[width=0.75\textwidth]{fotos/img6}

```terminal
ip -br a
```

## Parte 2: Instalación y configuración del IDS Snort

### 2.1. Instalación del paquete `snort` en la máquina víctima

En la máquina víctima (Ubuntu 20), actualizaremos los repositorios e instalaremos el paquete `snort`:

```terminal
sudo apt update
sudo apt install snort -y
```

### 2.2. Verificar que Snort está corriendo

Y verificaremos que está en ejecución:

\imagen[width=1\textwidth]{fotos/img7}

\imagen[width=1\textwidth]{fotos/img8}

### 2.3. Redirigir alertas a rsyslog

Para redirigir las alertas hacia un archivo de registro independiente, editaremos en primer lugar `/etc/snort/snort.conf` y habilitaremos la salida a `syslog` con la facilidad `LOG_LOCAL6`:

```terminal
sudo nano /etc/snort/snort.conf
```

```bash
output alert_syslog: LOG_LOCAL6 LOG_ALERT
```

A continuación, crearemos el fichero /etc/rsyslog.d/snort.conf para indicar a rsyslog que guarde los eventos de local6 en /var/log/snort_alerts.log.

```bash
local6.* /var/log/snort_alerts.log
```

\newpage

### 2.4. Añadir la regla ICMP y reiniciar

Abriremos el fichero de reglas locales y añadiremos la regla:

```terminal
sudo nano /etc/snort/rules/local.rules
```

\imagen[width=1\textwidth]{fotos/img9}

Posteriormente, reiniciaremos el servicio de `snort`:

```terminal
sudo systemctl restart snort
sudo systemctl restart rsyslog
```

## Parte 3: Pruebas de detección

Desde la MV Atacante (Ubuntu 24), lanzaremos primero el ping hacia la IP de Ubuntu 20:

```terminal
ping 192.168.100.6
```

Y en la MV Víctima (Ubuntu 20), dejaremos el log escuchando en vivo:

```terminal
tail -f /var/log/snort_alerts.log
```

\imagen[width=1\textwidth]{fotos/img10}

\newpage

# Práctica 3: Instalación y configuración de OpenSSH

El servicio **OpenSSH** nos permite administrar equipos de forma remota mediante un canal cifrado. En esta última práctica desplegaremos un servidor SSH en Ubuntu, aplicaremos medidas de bastionado sobre su configuración (cambio de puerto por defecto, bloqueo de `root` y restricción por usuario e IP) y filtraremos el acceso mediante el cortafuegos **UFW**, validando tanto las conexiones autorizadas como los intentos bloqueados desde una máquina cliente.

## Parte 1: Preparación de usuarios e instalación del servidor OpenSSH

### 1.1. Creación de cuentas de usuario locales

En la máquina que actuará como servidor SSH (Ubuntu), crearemos las cuentas de usuario locales a las que otorgaremos permiso de acceso (`david`, `jose`, `cristobal`, `colon`) junto con un usuario adicional no autorizado (`pruebaerronea`) para verificar las restricciones de acceso:

```terminal
sudo adduser david
sudo adduser jose
sudo adduser cristobal
sudo adduser colon
sudo adduser pruebaerronea
```

### 1.2. Instalación del servicio openssh-server

Seguidamente, actualizaremos los repositorios del sistema, instalaremos el paquete openssh-server y detendremos temporalmente el demonio para modificar su configuración de forma segura:

```terminal
sudo apt update
sudo apt install openssh-server -y
sudo service ssh stop
```

\imagen[width=0.85\textwidth]{fotos/img11.png}

## Parte 2: Bastionado del servidor SSH y configuración del cortafuegos

### 2.1. Configuración de parámetros de seguridad en /etc/ssh/sshd_config

Editaremos el fichero principal de configuración del servidor SSH para endurecer las condiciones de acceso:

```terminal
sudo nano /etc/ssh/sshd_config
```

Añadiremos y modificaremos las siguientes directivas de seguridad, indicando la dirección IP de nuestra máquina cliente en AllowUsers (sustituyendo <IP_CLIENTE> por la IP asignada al cliente):

\imagen[width=0.85\textwidth]{fotos/img13.png}

| Directiva | Valor configurado | Función de seguridad |
| :--- | :--- | :--- |
| `Port` | `25505` | Desplaza el servicio fuera del puerto estándar `22` frente a escaneos automatizados. |
| `PermitRootLogin` | `no` | Impide el inicio de sesión directo como superusuario `root`. |
| `LoginGraceTime` | `120` | Limita a 120 segundos el tiempo disponible para completar la autenticación. |
| `MaxAuthTries` | `3` | Cierra la conexión tras 3 intentos fallidos de contraseña. |
| `MaxSessions` | `2` | Restringe a 2 el número máximo de sesiones multiplexadas por conexión. |
| `AllowUsers` | Usuarios + IP cliente | Aplica una lista blanca que autoriza únicamente a los usuarios indicados desde la IP del cliente. |

### 2.2. Configuración del cortafuegos UFW e inicio del servicio

Antes de volver a arrancar el servicio SSH, instalaremos gufw, habilitaremos el puerto 25505/tcp en el cortafuegos UFW, activaremos el filtrado y pondremos en marcha ssh:

```terminal
sudo apt install gufw -y
sudo ufw allow 25505/tcp
sudo ufw enable
sudo ufw status
sudo service ssh start
```

\imagen[width=1\textwidth]{fotos/img14.png}

\imagen[width=0.85\textwidth]{fotos/img15.png}

::: note
Al configurar un cortafuegos con política por defecto de denegación entrante (*deny incoming*), siempre deberemos añadir primero la regla de excepción (`sudo ufw allow 25505/tcp`) antes de ejecutar `sudo ufw enable`. De esta forma, garantizaremos que el puerto personalizado `25505/tcp` quede explícitamente abierto en el momento en que el filtro se active, evitando bloquear nuestras propias conexiones remotas de administración.
:::

\newpage

## Parte 3: Pruebas de conexión y auditoría de registros

### 3.1. Pruebas de acceso autorizado desde la máquina cliente

Desde la máquina cliente, estableceremos conexión hacia el servidor SSH especificando el puerto personalizado `-p 25505` con los usuarios incluidos en la directiva `AllowUsers` (`cristobal`, `colon`, `jose` y `david`):

```terminal
ssh -p 25505 cristobal@192.168.100.3
ssh -p 25505 colon@192.168.100.3
ssh -p 25505 jose@192.168.100.3
ssh -p 25505 david@192.168.100.3
```

En la primera conexión aceptaremos la huella digital (fingerprint ED25519) del servidor, comprobando que los cuatro usuarios acceden correctamente a su sesión remota en davidjosevictima.

\imagen[width=0.72\textwidth]{fotos/img16.png}
\imagen[width=0.72\textwidth]{fotos/img17.png}

\imagen[width=0.72\textwidth]{fotos/img18.png}
\imagen[width=0.72\textwidth]{fotos/img19.png}

### 3.2. Pruebas de denegación (usuario no permitido e IP no autorizada)

A continuación, comprobaremos que las restricciones configuradas en AllowUsers bloquean el acceso a usuarios no autorizados y a direcciones IPs no autorizadas.

```terminal
ssh -p 25505 pruebaerronea@192.168.100.3
ssh -p 25505 colon@192.168.100.3
```

\imagen[width=0.85\textwidth]{fotos/img20.png}
\imagen[width=0.85\textwidth]{fotos/img21.png}

### 3.3. Validación del servicio y auditoría en /var/log/auth.log

Finalmente, desde la máquina servidor (davidjosevictima) verificaremos el estado activo del demonio ssh y consultaremos las últimas entradas del registro de autenticación /var/log/auth.log:

```terminal
sudo service ssh status
sudo grep "sshd" /var/log/auth.log | tail -n 20
```

En el registro confirmaremos tanto el inicio de sesión exitoso como los bloqueos aplicados por la política de seguridad.

\imagen[width=0.85\textwidth]{fotos/img22.png}
\imagen[width=0.85\textwidth]{fotos/img23.png}
