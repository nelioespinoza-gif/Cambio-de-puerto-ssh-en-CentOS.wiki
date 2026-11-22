# 01 - Servidor DNS (BIND)

## 01. Arquitectura y Requisitos

El objetivo de esta sección es documentar la implementación de un servidor DNS en CentOS Stream utilizando BIND.

**Datos conocidos del servidor:**
- Nombre del equipo: `espinoza-y-santander`
- Dirección IP observada: `192.168.3.25`
- Servicio: DNS (BIND)
- Puerto: 53 TCP/UDP

**Pendiente:** confirmar el nombre de dominio y la zona DNS configurados en el servidor.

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

**Evidencias pendientes:** capturas de los archivos de configuración y sus respaldos.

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

**Evidencias pendientes:** capturas de SELinux y de las reglas del firewall.

## 04. Pruebas de Aceptación y Troubleshooting

### Verificación del servicio

```bash
sudo systemctl status named
```

### Comprobación de registros DNS

Desde un cliente configurado para consultar el servidor DNS:

```bash
nslookup NOMBRE_DEL_DOMINIO 192.168.3.25
```

También se puede utilizar:

```bash
dig @192.168.3.25 NOMBRE_DEL_DOMINIO
```

Se debe sustituir `NOMBRE_DEL_DOMINIO` por el dominio realmente configurado.

### Resultados esperados

- El servicio BIND está activo.
- El dominio se resuelve a la dirección IP correspondiente.
- Los registros NS y A responden correctamente.
- El firewall permite las consultas DNS.
- SELinux permanece habilitado.

**Estado:** pendiente de incorporar las configuraciones y pruebas reales del servidor.