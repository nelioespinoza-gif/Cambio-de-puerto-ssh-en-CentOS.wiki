# 02 - Servidor Web HTTPD (Apache)

## 01. Arquitectura y Requisitos

El objetivo es implementar un servidor web HTTPD en CentOS Stream, utilizando Apache para publicar una página HTML accesible desde un navegador.

**Información del servidor:**

- Sistema operativo: CentOS Stream
- Nombre del equipo: `srv-espinoza`
- Dirección IP del servidor: `192.168.3.28`
- Dominio DNS: `www.espinoza.local`
- Servicio: Apache HTTP Server (HTTPD)
- Puerto HTTP: `80/TCP`
- Directorio web: `/var/www/html/`

La página web debe identificar a los integrantes:

- Nelio Espinoza
- Frank Santander

## 02. Despliegue y Configuración

### Instalación del servidor Apache

Comando utilizado como referencia para instalar HTTPD:

```bash
sudo dnf install httpd -y
```

### Respaldo de configuración

Antes de modificar la configuración de Apache:

```bash
sudo cp /etc/httpd/conf/httpd.conf /etc/httpd/conf/httpd.conf.bak
```

### Activación del servicio

```bash
sudo systemctl enable --now httpd
```

### Creación de la página web

El archivo principal de la página web es:

`/var/www/html/index.html`

Debe contener una presentación personalizada de los integrantes y del proyecto.

**Evidencias pendientes:**

- Captura del archivo `index.html`.
- Captura de la configuración y el respaldo de Apache.

## 03. Aseguramiento: Seguridad SELinux/Firewall

### Verificación de SELinux

```bash
getenforce
```

### Habilitación del servicio HTTP en el firewall

```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
```

### Comprobación de las reglas

```bash
sudo firewall-cmd --list-all
```

Para que Apache pueda servir correctamente los archivos web, estos deben tener permisos y contextos SELinux adecuados.

### Evidencia de configuración del firewall

Se revisaron las reglas del firewall mediante el comando `firewall-cmd --list-all`.

La configuración observada muestra que el servicio `http` está permitido en la zona activa `public`, junto con el servicio `dns` y el puerto `2210/tcp` correspondiente a SSH.

Esta configuración permite el acceso al servidor web a través del puerto HTTP 80/TCP.

La verificación del estado de SELinux mediante `getenforce` todavía requiere una captura de evidencia.

## 04. Pruebas de Aceptación y Troubleshooting

### Verificación del servicio HTTPD

```bash
sudo systemctl status httpd
```

### Prueba local del servidor web

```bash
curl http://localhost
```

### Prueba mediante dirección IP

Desde un navegador de la red:

http://192.168.3.28

### Evidencia de funcionamiento del servidor web

Se verificó la visualización de la página web alojada en el servidor CentOS Stream, correspondiente a la dirección IP http://192.168.3.28.
La página presenta los nombres de los integrantes **Nelio Espinoza y Frank Santander**, evidenciando la personalización del contenido web y la respuesta del servidor HTTP.

### Evidencia 1. Página web personalizada

La siguiente captura muestra la página web del servidor CentOS con la identificación de ambos integrantes.
<img width="1368" height="647" alt="Imagen de ChatGPT 22 nov 2026, 14_31_51" src="https://github.com/user-attachments/assets/92e52ea4-dfc5-4d50-b71b-f52b8e961a82" />
