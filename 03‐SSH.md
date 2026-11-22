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

Las pruebas deben ejecutarse desde el cliente y documentarse mediante capturas.

### Resultados esperados

- El servicio SSH se encuentra activo.
- El acceso remoto funciona mediante un puerto personalizado.
- El cliente se conecta utilizando el dominio DNS.
- La transferencia SCP funciona en ambas direcciones.
- SELinux y firewalld permanecen habilitados.
- Existe un respaldo del archivo de configuración.

### Solución de problemas

Si falla la conexión SSH, se deben revisar:

- El estado del servicio `sshd`.
- La dirección IP y la resolución DNS.
- El puerto configurado.
- Las reglas del firewall.
- Las políticas de SELinux.
- La conectividad entre el cliente y el servidor.

**Estado:** pendiente de completar con las capturas y resultados reales del servidor.