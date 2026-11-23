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

**Evidencias pendientes:** capturas del puerto SSH permitido en SELinux y de las reglas del firewall.

## 04. Pruebas de Aceptación y Troubleshooting

### Prueba de conexión SSH

Desde el equipo cliente:

```bash
ssh -p PUERTO USUARIO@DOMINIO
```

Sustituir `PUERTO`, `USUARIO` y `DOMINIO` por los valores reales del proyecto.

### Transferencia de archivos mediante SCP

**Envío de un archivo desde el cliente al servidor:**

```bash
scp -P PUERTO archivo_prueba.txt USUARIO@DOMINIO:~/
```

**Descarga de un archivo desde el servidor al cliente:**

```bash
scp -P PUERTO USUARIO@DOMINIO:~/archivo_prueba.txt .
```
### Evidencia de conexión remota mediante SSH

Se realizó una conexión remota al servidor CentOS Stream mediante MobaXterm, utilizando el usuario `gespinoza` y la dirección IP `192.168.3.25`.

La captura muestra una sesión SSH establecida correctamente y la ejecución del comando `whoami`, cuyo resultado confirma el usuario conectado.

### Evidencia 1. Conexión SSH mediante MobaXterm

La siguiente captura muestra el acceso remoto al servidor `espinoza-y-santander`.
<img width="892" height="562" alt="Imagen de ChatGPT 22 nov 2026, 14_32_00" src="https://github.com/user-attachments/assets/33c063a0-c696-4434-a142-9b4d4a3a8b4b" />

