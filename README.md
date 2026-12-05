# BigWear — Writeup de Pentesting

Writeup de una máquina de laboratorio (estilo HackTheBox / OffSec) resuelta de punta a punta: desde el reconocimiento inicial hasta la escalada de privilegios a root.

> ⚠️ Esta máquina fue resuelta en un entorno de laboratorio autorizado con fines educativos. La metodología se documenta para aprendizaje; no se incluyen exploits listos contra sistemas reales.

## 🎯 Resumen

| | |
|---|---|
| **Objetivo** | 172.17.0.2 |
| **Dificultad** | Medio |
| **Plataforma** | https://dockerlabs.es/ |
| **Vector inicial** | WordPress — plugin vulnerable (Pie Register) |
| **Escalada** | Credenciales reutilizadas → Django admin → root |

## 🔍 1. Reconocimiento

```bash
nmap -sCV -p80,3000,8000 --min-rate 5000 172.17.0.2
```

![Escaneo nmap](img/01-nmap-scan.png)

**Resultado:**
- **80/tcp** — Apache 2.4.52 (Ubuntu), WordPress 6.9.4
- **3000/tcp** — servicio no identificado (responde con contenido React)
- **8000/tcp** — WSGIServer 0.2 (Python 3.10.12) → aplicación Django

## 🌐 2. Enumeración web

### WordPress (puerto 80)

```bash
wpscan --url http://172.17.0.2/ -e u,p
```

![Usuarios identificados](img/02-wpscan-users.png)
![Plugins identificados](img/03-wpscan-plugins.png)

- **Usuario identificado:** `admin`
- **Plugin identificado:** `pie-register` v3.7.1.4 (desactualizado; última estable 3.8.4.9)

### Explotación del plugin

Pie Register en esa versión permite obtener una sesión autenticada como administrador. Usando [`scripts/pie.py`](scripts/pie.py) se generaron cookies de sesión válidas, confirmadas en el navegador y en el panel de WordPress.

![Cookies de sesión admin](img/04-wp-admin-cookies.png)

## 🐚 3. Obtención de shell

Con sesión de administrador, se encontró un archivo editable con permisos de **lectura y escritura** desde el panel de plugins.

![Archivo editable](img/05-file-editor-rw.png)

Listener:
```bash
nc -lvnp 9999
```

Reverse shell obtenida tras modificar el archivo:

![Reverse shell como www-data](img/06-reverse-shell.png)

```
whoami
www-data
```

## 📂 4. Post-explotación y movimiento lateral

En `/opt/bigwear` se encontró el backend en **Django**, con credenciales en texto plano:

```
ADMIN_USERNAME = 'pepe'
ADMIN_PASSWORD = 'BigWear2024!@#'
```

Acceso al panel de administración de Django (puerto 8000):

![Login Django](img/07-django-login.png)
![Panel Django](img/08-django-panel.png)

## 🔑 5. Escalada de privilegios

La contraseña del backend estaba reutilizada como contraseña de `root` en el sistema:

```
su root
Password: BigWear2024!@#
whoami
root
```

![Shell root](img/09-root-shell.png)

## 🧠 Lecciones aprendidas

- Plugins desactualizados en WordPress son una puerta de entrada frecuente.
- Permisos de escritura sobre archivos ejecutables desde un panel de administración habilitan RCE casi de inmediato.
- Credenciales hardcodeadas en el código fuente son un riesgo serio.
- Reutilizar contraseñas entre aplicación y sistema operativo anula el aislamiento entre ambos.

## 🛠️ Herramientas utilizadas

- `nmap` — escaneo de puertos y servicios
- `wpscan` — enumeración de WordPress
- Script propio (`scripts/pie.py`) — explotación del plugin Pie Register
- `netcat` — listener para la reverse shell
- Navegador + DevTools — inspección de cookies

## 📄 Licencia

Ver [LICENSE](LICENSE). Contenido con fines educativos; no usar contra sistemas sin autorización.