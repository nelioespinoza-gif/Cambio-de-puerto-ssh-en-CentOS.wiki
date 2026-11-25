# 03 - Acceso Remoto Seguro SSH y Transferencia SCP

## 01. Arquitectura y Requisitos

El objetivo es configurar el acceso remoto seguro al servidor CentOS Stream mediante SSH, utilizando un puerto personalizado y permitiendo la transferencia de archivos mediante SCP.

**Información del servidor:**

- Sistema operativo: CentOS Stream.
- Nombre inicial del servidor: `srv-espinoza`.
- Nombre actualizado del servidor: `srv-espinoza-y-santander`.
- Dirección IP: `192.168.3.28/24`.
- Dominio: `espinoza.local`.
- Servicio: OpenSSH.
- Puerto personalizado: `2210/TCP`.
- Usuario de conexión: `espix`.
- Clientes de conexión: MobaXterm y CMD de Windows.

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

### ### Respaldo del archivo de configuración

Comando de respaldo previo a la modificación del servicio SSH:

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.$(date +%F_%H%M).bak
```

### Configuración del puerto personalizado

El archivo principal de configuración es `/etc/ssh/sshd_config`.

Se configuró el servicio OpenSSH para utilizar el puerto personalizado 2210/TCP.

```bash
Port 2210
```

Después de modificar el archivo, se verificó la sintaxis de la configuración:

```bash
sudo sshd -t
```

Posteriormente, se reinició el servicio SSH para aplicar los cambios:

```bash
sudo systemctl restart sshd
```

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
ssh -p 2210 espix@espinoza.local
```

Se comprobó exitosamente la conexión SSH desde Windows al servidor CentOS Stream mediante el dominio `espinoza.local`, utilizando el usuario `espix` y el puerto personalizado `2210`.

La captura evidencia el inicio de sesión remoto y su cierre mediante el comando `exit`.


### Transferencia de archivos mediante SCP

**Envío de un archivo desde el cliente al servidor:**

```bash
scp -P 2210 archivo_subido.txt espix@espinoza.local:/tmp/
```

**Descarga de un archivo desde el servidor al cliente:**

```bash
scp -P 2210 espix@espinoza.local:/tmp/archivo_subido.txt .\archivo_descargado.txt
```

### Evidencia de conexión remota mediante SSH

Se verificó exitosamente la conexión remota desde Windows al servidor CentOS Stream mediante el comando `ssh -p 2210 espix@espinoza.local`.

También se realizaron transferencias de archivos mediante SCP en ambas direcciones. El archivo `archivo_subido.txt` se envió al directorio `/tmp/` del servidor y posteriormente se descargó como `archivo_descargado.txt`.

Ambas transferencias finalizaron al `100 %`. Finalmente, se comprobó el contenido del archivo descargado mediante el comando `type archivo_descargado.txt`, obteniendo el texto `Prueba subida SCP - Nelio y Frank`.

### Evidencia 1. Conexión SSH y transferencia SCP desde Windows

La captura demuestra el acceso remoto al servidor mediante el dominio `espinoza.local` y el puerto personalizado 2210.

También se evidencia la transferencia de archivos mediante SCP en ambas direcciones, completadas al 100 %, y la comprobación del contenido del archivo descargado.

<img width="1141" height="528" alt="image" src="https://github.com/user-attachments/assets/731bd7cc-25ee-4b22-8cdc-6d237de52b8e" />

