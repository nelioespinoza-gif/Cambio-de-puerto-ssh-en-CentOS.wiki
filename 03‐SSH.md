# 03 - Acceso Remoto Seguro SSH y Transferencia SCP

## 01. Arquitectura y Requisitos

El objetivo es configurar el acceso remoto seguro al servidor CentOS Stream mediante SSH, utilizando un puerto personalizado y permitiendo la transferencia de archivos mediante SCP.

**Información del servidor:**

- Sistema operativo: CentOS Stream
- Servicio: OpenSSH Server
- Cliente de conexión: MobaXterm

**Requisitos:**

- Configurar un puerto SSH diferente del predeterminado.
- Permitir el acceso mediante el dominio DNS configurado.
- Realizar transferencias SCP en ambas direcciones.
- Mantener SELinux y firewalld habilitados.

## 02. Despliegue y Configuración

### Verificación del servicio SSH

```bash
sudo systemctl status sshd
```

### Respaldo del archivo de configuración

Antes de modificar SSH, realizar una copia de seguridad:

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.$(date +%F_%H%M).bak

### Configuración del puerto personalizado

El archivo principal de configuración es:

`/etc/ssh/sshd_config`

Se configuró el servicio OpenSSH para utilizar el puerto personalizado `2210/TCP`, modificando el archivo `/etc/ssh/sshd_config`.

La configuración aplicada es:

```bash
Port 2210
```

Después de modificar el archivo, se verificó la sintaxis mediante:

```bash
sudo sshd -t
```

Posteriormente, se reinició el servicio SSH para aplicar la configuración:

```bash
sudo systemctl restart sshd
```

```bash
sudo sshd -t
```

**Evidencias pendientes:**

### Evidencias de configuración de SSH

Se comprobó la existencia de una copia de seguridad del archivo `sshd_config`, identificada como `sshd_config.2026-11-22_1949.bak`.

También se verificó la configuración del puerto personalizado `2210` y el funcionamiento del servicio SSH mediante `systemctl status sshd`, cuyo resultado mostró el servicio activo y escuchando en el puerto configurado.

### Evidencia 1. Respaldo y configuración del puerto SSH

<img width="1282" height="615" alt="image" src="https://github.com/user-attachments/assets/eaa6d6d2-b0b4-4a90-946b-5477be039591" />

### Evidencia 2. Servicio SSH activo

<img width="857" height="341" alt="image" src="https://github.com/user-attachments/assets/2df308d7-08b3-4685-8500-efdd8f2e4a44" />


## 03. Aseguramiento: Seguridad SELinux/Firewall

### Verificación de SELinux

```bash
getenforce
```

### Consulta de los puertos autorizados para SSH en SELinux

```bash
sudo semanage port -l | grep ssh
```

El puerto SSH personalizado debe estar autorizado en la política de SELinux.

### Verificación del firewall

```bash
sudo firewall-cmd --list-all
```

El firewall debe permitir las conexiones TCP al puerto SSH personalizado.

**Importante:** El puerto se debe confirmar antes de modificar las reglas de SELinux o firewalld, evitando interrumpir el acceso remoto.

### Evidencia de configuración de SELinux y firewall

Se verificaron los puertos SSH autorizados en SELinux mediante `semanage port -l | grep ssh_port_t`. El resultado mostró los puertos `2210` y `22` asociados al tipo `ssh_port_t`.

También se comprobaron las reglas del firewall mediante `firewall-cmd --list-all`, confirmando que el puerto `2210/tcp` está permitido en la zona activa `public`.

Estas comprobaciones evidencian que el puerto SSH personalizado está autorizado tanto en la política de puertos de SELinux como en el firewall.

La comprobación del estado general de SELinux mediante `getenforce` todavía requiere evidencia.

## 04. Pruebas de Aceptación y Troubleshooting

### Prueba de conexión SSH

Desde el equipo cliente:

```bash
ssh -p 2210 espix@www.espinoza.local

El comando anterior permite comprobar la conexión SSH utilizando el puerto personalizado `2210`, el usuario `espix` y el dominio `www.espinoza.local`.

La conexión mediante el dominio todavía debe verificarse desde el equipo cliente.

### Transferencia de archivos mediante SCP

**Envío de un archivo desde el cliente al servidor:**

```bash
scp -P 2210 archivo_prueba.txt espix@www.espinoza.local:~/

**Descarga de un archivo desde el servidor al cliente:**

```bash
scp -P 2210 espix@www.espinoza.local:~/archivo_prueba.txt .

### Evidencia de conexión remota mediante SSH

Se configuró una sesión de conexión remota mediante MobaXterm para acceder al servidor CentOS Stream, utilizando la dirección IP `192.168.3.28`, el usuario `espix` y el puerto personalizado `2210`.

La configuración de la sesión permite identificar los parámetros de conexión SSH. La conexión efectiva mediante el dominio `www.espinoza.local` todavía requiere una prueba adicional.

### Evidencia 1. Conexión SSH mediante MobaXterm

<img width="1141" height="528" alt="image" src="https://github.com/user-attachments/assets/731bd7cc-25ee-4b22-8cdc-6d237de52b8e" />

