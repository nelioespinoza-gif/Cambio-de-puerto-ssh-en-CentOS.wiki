# 00 - Entorno Base

## 01. Arquitectura y Requisitos

El proyecto consiste en implementar una infraestructura de servicios de red utilizando una máquina virtual con CentOS Stream.

**Integrantes:**
- Nelio Espinoza
- Frank Santander

**Información del servidor:**
- Sistema operativo: CentOS Stream
- Nombre del equipo: `espinoza-y-santander`
- Dirección IP observada: `192.168.3.25`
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

## 03. Aseguramiento: Seguridad SELinux/Firewall

Para verificar el estado de los mecanismos de seguridad se utilizan los siguientes comandos:

```bash
getenforce
sudo systemctl status firewalld
sudo firewall-cmd --list-all
```

SELinux y firewalld deben permanecer habilitados y configurados para permitir únicamente los servicios y puertos necesarios.

**Evidencias pendientes:** capturas reales de SELinux y las reglas del firewall.

## 04. Pruebas de Aceptación y Troubleshooting

Se deben verificar los siguientes aspectos:

- El servidor tiene un nombre de equipo personalizado.
- La máquina virtual dispone de una dirección IP.
- Existe conectividad con una dirección externa.
- Se han realizado respaldos de los archivos de configuración.
- SELinux y firewalld están activos.

Si existe un problema de conectividad, se revisará la configuración de red de la máquina virtual, la dirección IP y la puerta de enlace.

**Estado:** pendiente de completar y validar con las evidencias del servidor.