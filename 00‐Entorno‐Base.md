# 00 - Entorno Base

## 01. Arquitectura y Requisitos

El proyecto consiste en implementar una infraestructura de servicios de red utilizando una máquina virtual con CentOS Stream.

**Integrantes:**
- Nelio Espinoza
- Frank Santander

**Información del servidor:**
- Sistema operativo: CentOS Stream
- Nombre inicial del servidor: `srv-espinoza`.
- Nombre actualizado del servidor: `srv-espinoza-y-santander`.
- Dirección IP del servidor: `192.168.3.28/24`.
- Servicios del proyecto: DNS (BIND), HTTPD (Apache) y SSH/SCP.

## 02. Despliegue y Configuración

### Identificación del servidor

Los siguientes comandos permiten comprobar la configuración del sistema:

```bash
hostnamectl
ip addr
cat /etc/os-release
```
### Evidencia de identificación y conectividad del servidor

Se configuró el nombre del servidor como `srv-espinoza` y se realizó una prueba de conectividad hacia `8.8.8.8` mediante el envío de 10 paquetes.

La prueba finalizó correctamente, con 10 paquetes transmitidos, 10 recibidos y 0 % de pérdida.

La captura también muestra la creación del directorio `/root/backups_interciclo` para almacenar los respaldos de configuración.


<img width="1273" height="607" alt="image" src="https://github.com/user-attachments/assets/495d730a-c99e-4597-a196-6d9bf6213fb3" />

### Comprobación de conectividad

```bash
ping -c 10 8.8.8.8
```

### Respaldos de configuración

Para organizar las copias de seguridad de los archivos de configuración, se creó el directorio `/root/backups_interciclo`.

Durante el procedimiento se presentó un error de permisos al intentar crear el directorio con un usuario sin privilegios administrativos. El inconveniente se solucionó accediendo como administrador y ejecutando:

```bash
mkdir -p /root/backups_interciclo
chmod 700 /root/backups_interciclo
```

De esta manera, se estableció un directorio protegido para almacenar los respaldos de configuración de los servicios.

### Evidencia de actualización del hostname y conectividad

Se actualizó el nombre del servidor mediante el comando:

```bash
hostnamectl set-hostname srv-espinoza-y-santander
```

Se verificó la dirección IPv4 `192.168.3.28/24` en la interfaz `enp0s3` y se realizó una prueba de conectividad con 10 paquetes ICMP, obteniendo un 0 % de pérdida.

<img width="1283" height="703" alt="image" src="https://github.com/user-attachments/assets/a8311d1a-b672-40ad-94cc-58ad52feee93" />

## 03. Aseguramiento: Seguridad SELinux/Firewall

Para verificar el estado de los mecanismos de seguridad se utilizan los siguientes comandos:

```bash
getenforce
sudo systemctl status firewalld
sudo firewall-cmd --list-all
```

SELinux y firewalld deben permanecer habilitados y configurados para permitir únicamente los servicios y puertos necesarios.

### Verificación de las reglas del firewall

Se revisó la configuración del firewall del servidor CentOS mediante el comando `firewall-cmd --list-all`.

La configuración mostrada incluye los servicios DNS y HTTP, además del puerto personalizado `2210/tcp`, utilizado para las conexiones SSH.

La evidencia de esta configuración se incorpora en la sección correspondiente al servicio SSH.

## 04. Pruebas de Aceptación y Troubleshooting

### Verificación del entorno del servidor

Se identificó el servidor CentOS Stream con el nombre de equipo `srv-espinoza`, utilizado para la implementación de los servicios de red.

Se ejecutó el comando `ping -c 10 8.8.8.8` para comprobar la conectividad externa. La prueba registró 10 paquetes transmitidos, 10 recibidos y 0 % de pérdida, confirmando la comunicación con la dirección de destino.

### Solución de problemas

Durante la creación del directorio `/root/backups_interciclo`, se presentó el mensaje «Permiso denegado», debido a que el usuario no contaba con privilegios suficientes.

Para solucionar el inconveniente, se accedió como administrador y se ejecutaron los comandos `mkdir -p /root/backups_interciclo` y `chmod 700 /root/backups_interciclo`.

Finalmente, se consiguió crear el directorio destinado a almacenar las copias de seguridad de los archivos de configuración.