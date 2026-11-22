# 03 - Acceso Remoto Seguro SSH y Transferencia SCP

## 01. Arquitectura y Requisitos

El objetivo es configurar el acceso remoto seguro al servidor CentOS Stream mediante SSH, utilizando un puerto personalizado y permitiendo la transferencia de archivos mediante SCP.

**Información del servidor:**

- Sistema operativo: CentOS Stream
- Nombre del equipo: `espinoza-y-santander`
- Dirección IP observada: `192.168.3.25`
- Servicio: OpenSSH Server
- Puerto SSH: pendiente de confirmar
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
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
```

### Configuración del puerto personalizado

El archivo principal de configuración es:

`/etc/ssh/sshd_config`

Se debe configurar el puerto personalizado asignado para el proyecto y verificar la sintaxis antes de reiniciar el servicio.

```bash
sudo sshd -t
```

**Evidencias pendientes:**

- Captura del respaldo de `sshd_config`.
- Captura de la configuración del puerto personalizado.
- Captura del servicio SSH activo.
- Captura de la conexión desde MobaXterm.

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

