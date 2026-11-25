# 01 - Servidor DNS (BIND)

## 01. Arquitectura y Requisitos

El objetivo de esta sección es documentar la implementación de un servidor DNS en CentOS Stream utilizando BIND.

**Datos del servidor:**

- Nombre del equipo: `srv-espinoza`
- Dirección IP del servidor DNS consultado: `192.168.3.28`
- Dominio consultado: `www.espinoza.local`
- Zona DNS asociada: `espinoza.local`
- Servicio: DNS (BIND)
- Puerto: 53 TCP/UDP

El servicio DNS permite resolver nombres de dominio a direcciones IP. En la prueba realizada desde Windows, el nombre `www.espinoza.local` se resolvió a la dirección `192.168.3.28`.

## 02. Despliegue y Configuración

### Instalación de BIND

Comando de instalación:

```bash
sudo dnf install bind bind-utils -y
```

### Respaldo de configuración

Antes de modificar la configuración:

```bash
sudo cp /etc/named.conf /etc/named.conf.bak
```

### Configuración del servicio

Los archivos que deben documentarse incluyen:

- `/etc/named.conf`
- El archivo de zona DNS correspondiente al dominio elegido.

La zona debe contener los registros NS y A necesarios para identificar el servidor y los servicios web y SSH.

### Archivos de configuración del servidor DNS

El servidor DNS utiliza BIND para gestionar la resolución de nombres del dominio `espinoza.local`.

La configuración se realiza mediante el archivo `/etc/named.conf` y el archivo de zona correspondiente, donde se definen los registros DNS necesarios para identificar los equipos y servicios de la red.

El registro del nombre `www.espinoza.local` se ha comprobado mediante una consulta DNS desde Windows, obteniendo como respuesta la dirección IP `192.168.3.28`.

## 03. Aseguramiento: Seguridad SELinux/Firewall

Para consultar el estado de SELinux:

```bash
getenforce
```

Para comprobar el servicio DNS en el firewall:

```bash
sudo firewall-cmd --list-services
```

Si DNS aún no está permitido, el administrador puede habilitarlo mediante:

```bash
sudo firewall-cmd --permanent --add-service=dns
sudo firewall-cmd --reload
```
### Configuración de seguridad del servicio DNS

Se verificaron las reglas del firewall mediante el comando `firewall-cmd --list-all`.

En la configuración mostrada se observa que el servicio `dns` está permitido en la zona activa `public`, junto con el servicio `http` y el puerto `2210/tcp` utilizado para SSH.

Esta configuración permite las consultas DNS a través del firewall. 
La evidencia de las reglas del firewall se encuentra documentada en la sección de seguridad de la página 03-SSH, donde se comprueba que el servicio DNS está permitido en la zona activa public.
## 04. Pruebas de Aceptación y Troubleshooting

### Verificación del servicio

```bash
sudo systemctl status named
```

### Comprobación de registros DNS

Se realizó una prueba de resolución de nombres desde un equipo cliente con Windows mediante el siguiente comando:

```bash
nslookup www.espinoza.local
```

La consulta devolvió los siguientes datos:

- Dominio consultado: `www.espinoza.local`
- Dirección del servidor DNS consultado: `192.168.3.28`
- Dirección IP obtenida: `192.168.3.28`

El resultado demuestra que el nombre `www.espinoza.local` se resolvió correctamente a la dirección IP indicada.

### Evidencia 1. Resolución DNS desde Windows

La siguiente captura muestra la ejecución del comando `nslookup` y la respuesta obtenida desde el equipo cliente.

<img width="1186" height="605" alt="b04f0904-6b33-4417-b2b7-3941515e0cab" src="https://github.com/user-attachments/assets/dde36529-5d89-49e1-9550-cda0aa0f0d88" />
