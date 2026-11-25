# 02 - Servidor Web HTTPD (Apache)

## 01. Arquitectura y Requisitos

El objetivo es implementar un servidor web HTTPD en CentOS Stream, utilizando Apache para publicar una página HTML accesible desde un navegador.

**Información del servidor:**

- Sistema operativo: CentOS Stream
- Nombre inicial del equipo: `srv-espinoza`.
- Nombre actualizado del equipo: `srv-espinoza-y-santander`.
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

### Evidencia de respaldo y personalización de la página web

Se realizó una copia de seguridad del archivo HTML predeterminado de Apache mediante:

```bash
sudo cp /usr/share/httpd/noindex/index.html /usr/share/httpd/noindex/index.html.backup
```

Posteriormente, se abrió el archivo para su edición:

```bash
sudo nano /usr/share/httpd/noindex/index.html
```

La personalización se comprobó desde el navegador, donde aparecen los nombres de ambos integrantes.

El archivo utilizado fue `/usr/share/httpd/noindex/index.html`.

### Evidencia de instalación y funcionamiento de Apache

Se verificó la instalación y la versión del servidor web Apache mediante los comandos:

<img width="1276" height="710" alt="image" src="https://github.com/user-attachments/assets/b1ad46f2-5a89-4b6d-8fd8-860e98c136e2" />

```bash
sudo dnf install httpd
httpd -v
```

Se comprobó el estado del servicio mediante:

```bash
sudo systemctl status httpd
```

Los resultados muestran la versión Apache 2.4.63 para CentOS Stream y el servicio en estado `active (running)`. En el momento de la captura, el inicio automático del servicio figuraba como deshabilitado (`disabled`).

<img width="1280" height="684" alt="image" src="https://github.com/user-attachments/assets/92e13298-0f54-4c45-b121-5dd883e5012c" />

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

### Evidencia 2. Acceso al servidor web mediante el dominio DNS

Se verificó el acceso al servidor web Apache desde Google Chrome mediante la dirección `http://espinoza.local`.

La página personalizada muestra los nombres de ambos integrantes, comprobando el funcionamiento conjunto de DNS y HTTPD.

<img width="1532" height="817" alt="image" src="https://github.com/user-attachments/assets/15b0c511-74c7-48aa-bed5-dc5485dafd55" />
