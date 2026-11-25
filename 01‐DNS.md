# 01 - Servidor DNS (BIND)

## 01. Arquitectura y Requisitos

El objetivo de esta sección es documentar la implementación de un servidor DNS en CentOS Stream utilizando BIND.

**Datos del servidor:**

- Nombre inicial del servidor: `srv-espinoza`.
- Nombre actualizado del servidor: `srv-espinoza-y-santander`.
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

### Evidencia de respaldo de la configuración DNS

Se realizó una copia de seguridad del archivo de configuración de BIND mediante el siguiente comando:

```bash
cp -p /etc/named.conf /root/backups_interciclo/named.conf.$(date +%F_%H%M).bak
```

Posteriormente, se verificaron los archivos de respaldo almacenados:

```bash
ls -lh /root/backups_interciclo/
```

Se comprobó la existencia de dos respaldos de `named.conf` y un respaldo de `sshd_config`, identificados mediante fecha y hora.

<img width="1275" height="697" alt="image" src="https://github.com/user-attachments/assets/efbea265-a53b-4e4e-9440-575715fc70f7" />

### Evidencia de configuración y validación de las zonas DNS

Se verificó la configuración del archivo `/etc/named.conf`, donde se encuentra definida la zona principal `espinoza.local` con el archivo `espinoza.local.zone`.

Adicionalmente, se configuró la zona `espinoza.lab` mediante el archivo `db.espinoza.lab`.

Se comprobó la sintaxis de la configuración mediante:

```bash
named-checkconf
```

Durante el reinicio del servicio se produjo un error de escritura en el comando. Se corrigió ejecutando:

```bash
systemctl restart named
```

El comando corregido finalizó sin mostrar errores.

<img width="1286" height="705" alt="image" src="https://github.com/user-attachments/assets/d28d918d-1354-461f-9c1c-baf68025f48c" />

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
