# 02 - Servidor Web HTTPD (Apache)

## 01. Arquitectura y Requisitos

El objetivo es implementar un servidor web HTTPD en CentOS Stream, utilizando Apache para publicar una página HTML accesible desde un navegador.

**Información del servidor:**

- Sistema operativo: CentOS Stream
- Nombre del equipo: `espinoza-y-santander`
- Dirección IP observada: `192.168.3.25`
- Servicio: Apache HTTP Server (HTTPD)
- Puerto HTTP: 80/TCP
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
- Captura de la página web funcionando en el navegador.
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

**Evidencias pendientes:** capturas de SELinux y del firewall.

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

`http://192.168.3.25`

### Prueba mediante dominio DNS

Una vez configurado y validado DNS, se debe acceder a la página mediante el dominio establecido en el proyecto.

**Resultados esperados:**

- HTTPD se encuentra activo.
- La página HTML se muestra correctamente.
- Aparecen los nombres de los dos integrantes.
- El servidor responde mediante su dirección IP.
- El servidor responde mediante el dominio DNS configurado.
- SELinux y firewalld permanecen habilitados.

**Estado:** pendiente de completar con las capturas y resultados reales de las pruebas.