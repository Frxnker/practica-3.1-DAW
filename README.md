# Actividad 3.1 · HTTPS con Let's Encrypt, Docker y Docker Compose (PrestaShop)

**Implantación de Aplicaciones Web · 2º DAW · Curso 2026/2027**
**Alumno:** Francisco López Lobanova · GitHub: [Frxnker](https://github.com/Frxnker)

**Repositorio:** [https://github.com/Frxnker/practica-3.1-DAW](https://github.com/Frxnker/practica-3.1-DAW)
**Sitio web con HTTPS:** [https://fran-https.ddns.net](https://fran-https.ddns.net)

En esta práctica se despliega una tienda **PrestaShop** con **Docker Compose** en una instancia EC2 de AWS y se habilita **HTTPS** con un certificado de **Let's Encrypt**. El certificado lo obtiene y lo renueva automáticamente el servicio **HTTPS-PORTAL**, que funciona como proxy inverso delante de PrestaShop.

---

## Índice

- [Actividad 3.1 · HTTPS con Let's Encrypt, Docker y Docker Compose (PrestaShop)](#actividad-31--https-con-lets-encrypt-docker-y-docker-compose-prestashop)
  - [Índice](#índice)
  - [1. Conceptos básicos](#1-conceptos-básicos)
    - [Arquitectura](#arquitectura)
  - [2. Creación de la instancia EC2](#2-creación-de-la-instancia-ec2)
    - [Grupo de seguridad](#grupo-de-seguridad)
    - [IP elástica](#ip-elástica)
  - [3. Dominio y DNS](#3-dominio-y-dns)
  - [4. Instalación de Docker y Docker Compose](#4-instalación-de-docker-y-docker-compose)
  - [5. Estructura del repositorio](#5-estructura-del-repositorio)
  - [6. Configuración del compose.yaml](#6-configuración-del-composeyaml)
    - [6.1. Servicios](#61-servicios)
    - [6.2. HTTPS-PORTAL](#62-https-portal)
    - [6.3. Volúmenes](#63-volúmenes)
    - [6.4. Redes](#64-redes)
    - [6.5. Cambios respecto al ejemplo del profesor](#65-cambios-respecto-al-ejemplo-del-profesor)
    - [6.6. restart: always](#66-restart-always)
  - [7. Variables de entorno (.env)](#7-variables-de-entorno-env)
  - [8. Despliegue con certificado de prueba (staging)](#8-despliegue-con-certificado-de-prueba-staging)
  - [9. Puesta en producción (production)](#9-puesta-en-producción-production)
  - [10. Instalación de PrestaShop](#10-instalación-de-prestashop)
    - [10.1. Borrar la carpeta install](#101-borrar-la-carpeta-install)
    - [10.2. La tienda con HTTPS](#102-la-tienda-con-https)
    - [10.3. Panel de administración](#103-panel-de-administración)
  - [11. Comprobaciones finales](#11-comprobaciones-finales)
    - [Renovación automática](#renovación-automática)
  - [Referencias](#referencias)

---

## 1. Conceptos básicos

| Concepto | Descripción |
|---|---|
| **HTTPS** | HTTP sobre una conexión cifrada con TLS. Necesita un certificado emitido por una Autoridad de Certificación (AC) |
| **Let's Encrypt** | AC gratuita y automatizada que emite certificados X.509 para TLS |
| **ACME** | Protocolo con el que Let's Encrypt comprueba que controlamos el dominio antes de emitir el certificado |
| **HTTPS-PORTAL** | Imagen Docker con un Nginx que obtiene, instala y renueva automáticamente certificados de Let's Encrypt, y hace de proxy inverso hacia otros contenedores |
| **Docker Compose** | Herramienta para definir y ejecutar varios contenedores a partir de un único archivo YAML |

### Arquitectura

```
                  Internet
                     │
          80 / 443   ▼
            ┌──────────────────┐
            │   https-portal   │  Certificado Let's Encrypt
            └────────┬─────────┘
       frontend-network│
            ┌────────▼─────────┐        ┌──────────────┐
            │    prestashop    │        │  phpmyadmin  │ :8080
            └────────┬─────────┘        └──────┬───────┘
       backend-network│                        │
            ┌────────▼─────────────────────────▼┐
            │               mysql               │
            └───────────────────────────────────┘
```

El navegador solo habla con `https-portal`, por HTTPS. HTTPS-PORTAL descifra la petición y la reenvía por HTTP a `prestashop` dentro de la red interna de Docker. PrestaShop guarda los datos en `mysql`, que no es accesible desde fuera.

---

## 2. Creación de la instancia EC2

| Parámetro | Valor |
|---|---|
| Nombre | `Practica-HTTPS-Docker` |
| Región | `us-east-1` (Norte de Virginia) |
| AMI | Ubuntu Server |
| Tipo de instancia | `t3.large` |
| Almacenamiento | 20 GB |
| Par de claves | `vockey` |
| IP elástica | `52.70.117.247` |

Se aumenta el disco a 20 GB porque las imágenes de MySQL y PrestaShop, junto con sus volúmenes, no caben bien en los 8 GB que vienen por defecto.

![Instancia en ejecución](img/01-instancia.png)

### Grupo de seguridad

| Puerto | Protocolo | Uso |
|---|---|---|
| 22 | TCP | SSH |
| 80 | TCP | HTTP: reto de Let's Encrypt y redirección a HTTPS |
| 443 | TCP | HTTPS |

![Reglas de entrada](img/02-grupo-seguridad.png)

### IP elástica

Se reutiliza la IP elástica de prácticas anteriores (`52.70.117.247`). Se desasocia de la instancia anterior y se asocia a esta, de modo que el dominio sigue apuntando al servidor sin cambiar el DNS.

![IP elástica asociada](img/03-ip-elastica.png)

---

## 3. Dominio y DNS

Se usa el dominio gratuito **`fran-https.ddns.net`**, registrado en **No-IP**, con un registro de tipo **A** que apunta a la IP elástica:

| Tipo | Host | Valor |
|---|---|---|
| A | `fran-https.ddns.net` | `52.70.117.247` |

> El enunciado propone también un registro para `www`. En la cuenta gratuita de No-IP no se puede crear `www.fran-https.ddns.net`, así que el sitio y el certificado se configuran solo para `fran-https.ddns.net`.

La propagación se comprueba en [dnschecker.org](https://dnschecker.org):

![Propagación DNS](img/04-dnschecker.png)

---

## 4. Instalación de Docker y Docker Compose

```bash
ssh -i vockey.pem ubuntu@52.70.117.247

sudo apt update
sudo apt install -y docker.io docker-compose-v2 docker-buildx
sudo systemctl enable --now docker
sudo usermod -aG docker ubuntu
exit
```

| Comando | Función |
|---|---|
| `apt install docker.io docker-compose-v2 docker-buildx` | Instala Docker, el plugin `docker compose` y el constructor BuildKit |
| `systemctl enable --now docker` | Arranca Docker y hace que se inicie con el sistema |
| `usermod -aG docker ubuntu` | Añade el usuario `ubuntu` al grupo `docker` para no tener que usar `sudo`. Se aplica al volver a iniciar sesión |

Comprobación tras volver a conectarse:

```bash
docker --version
docker compose version
df -h /
```

![Docker instalado y disco de 20 GB](img/05-docker-version.png)

---

## 5. Estructura del repositorio

```
.
├── README.md
├── .gitattributes
├── .gitignore
├── .env.example
├── compose.yaml
└── img
```

| Archivo | Función |
|---|---|
| `compose.yaml` | Define los cuatro servicios, los volúmenes y las redes |
| `.env.example` | Plantilla de las variables de entorno. El `.env` real no se sube (está en `.gitignore`) porque contiene contraseñas |
| `.gitattributes` | Fuerza saltos de línea LF para que los archivos funcionen en Linux aunque se editen en Windows |

![Repositorio en GitHub](img/06-github.png)

El repositorio se clona en la instancia:

```bash
git clone https://github.com/Frxnker/practica-3.1-DAW.git
cd practica-3.1-DAW
cp .env.example .env
nano .env
```

---

## 6. Configuración del compose.yaml

```yaml
services:
  mysql:
    image: mysql:9.1
    environment:
      - MYSQL_ROOT_PASSWORD=${MYSQL_ROOT_PASSWORD}
      - MYSQL_DATABASE=${MYSQL_DATABASE}
      - MYSQL_USER=${MYSQL_USER}
      - MYSQL_PASSWORD=${MYSQL_PASSWORD}
    volumes:
      - mysql_data:/var/lib/mysql
    networks:
      - backend-network
    restart: always

  phpmyadmin:
    image: phpmyadmin:5.2.1
    ports:
      - 8080:80
    environment:
      - PMA_ARBITRARY=1
    networks:
      - backend-network
      - frontend-network
    restart: always
    depends_on:
      - mysql

  prestashop:
    image: prestashop/prestashop:8
    environment:
      - DB_SERVER=mysql
    volumes:
      - prestashop_data:/var/www/html
    networks:
      - backend-network
      - frontend-network
    restart: always
    depends_on:
      - mysql

  https-portal:
    image: steveltn/https-portal:1
    ports:
      - 80:80
      - 443:443
    environment:
      DOMAINS: "${DOMAIN} -> http://prestashop:80"
      STAGE: ${STAGE}
    volumes:
      - https_portal_data:/var/lib/https-portal
    networks:
      - frontend-network
    restart: always
    depends_on:
      - prestashop

volumes:
  mysql_data:
  prestashop_data:
  https_portal_data:

networks:
  backend-network:
  frontend-network:
```

### 6.1. Servicios

| Servicio | Imagen | Función |
|---|---|---|
| `mysql` | `mysql:9.1` | Base de datos de PrestaShop. Al arrancar por primera vez crea la base de datos y el usuario indicados en las variables `MYSQL_*` |
| `phpmyadmin` | `phpmyadmin:5.2.1` | Interfaz web para administrar MySQL, en el puerto 8080. `PMA_ARBITRARY=1` permite escribir el servidor al que conectarse en la pantalla de inicio de sesión |
| `prestashop` | `prestashop/prestashop:8` | La tienda (Apache + PHP + PrestaShop). `DB_SERVER=mysql` le indica el nombre del contenedor de la base de datos |
| `https-portal` | `steveltn/https-portal:1` | Proxy inverso con HTTPS. Es el **único servicio que publica los puertos 80 y 443** en la máquina |

### 6.2. HTTPS-PORTAL

| Variable | Valor | Significado |
|---|---|---|
| `DOMAINS` | `fran-https.ddns.net -> http://prestashop:80` | El dominio público para el que se pide el certificado, y el servicio interno al que se reenvían las peticiones |
| `STAGE` | `staging` / `production` | Tipo de certificado que se pide |

Valores posibles de `STAGE`:

| Valor | Certificado |
|---|---|
| `local` | Autofirmado, para pruebas en local |
| `staging` | De prueba de Let's Encrypt. No es de confianza para el navegador, pero no cuenta para los límites de Let's Encrypt. Es el valor por defecto |
| `production` | Válido y de confianza. Solo debe usarse cuando todo funciona con `staging` |

HTTPS-PORTAL también redirige automáticamente las peticiones HTTP a HTTPS y renueva el certificado antes de que caduque.

### 6.3. Volúmenes

| Volumen | Ruta en el contenedor | Contenido |
|---|---|---|
| `mysql_data` | `/var/lib/mysql` | Datos de MySQL |
| `prestashop_data` | `/var/www/html` | Archivos de PrestaShop (módulos, imágenes de productos, configuración) |
| `https_portal_data` | `/var/lib/https-portal` | Certificados de Let's Encrypt |

Gracias a los volúmenes, los datos se conservan aunque los contenedores se borren y se vuelvan a crear. El volumen de HTTPS-PORTAL evita además pedir un certificado nuevo cada vez que se recrea el contenedor, ya que Let's Encrypt limita el número de certificados por dominio y semana.

### 6.4. Redes

| Red | Servicios | Para qué |
|---|---|---|
| `backend-network` | `mysql`, `prestashop`, `phpmyadmin` | Comunicación con la base de datos |
| `frontend-network` | `https-portal`, `prestashop`, `phpmyadmin` | Comunicación con el proxy |

MySQL solo está en `backend-network` y no publica ningún puerto, así que no es accesible ni desde Internet ni desde HTTPS-PORTAL. Dentro de cada red, los contenedores se encuentran por el nombre del servicio (`mysql`, `prestashop`).

### 6.5. Cambios respecto al ejemplo del profesor

| Cambio | Motivo |
|---|---|
| Se elimina `ports: 3306:3306` en `mysql` | Ningún cliente externo necesita conectarse a MySQL. PrestaShop y phpMyAdmin lo hacen por la red interna |
| `STAGE: ${STAGE}` en lugar de un valor fijo | Permite pasar de `staging` a `production` cambiando solo el `.env` |
| Volumen `https_portal_data` | Conserva los certificados entre reinicios |
| `depends_on: prestashop` en `https-portal` | Arranca el proxy después de la tienda |

### 6.6. restart: always

Todos los servicios usan `restart: always`: si un contenedor se detiene por un error, o si se reinicia la instancia, Docker lo vuelve a arrancar automáticamente.

---

## 7. Variables de entorno (.env)

```
MYSQL_ROOT_PASSWORD=********
MYSQL_DATABASE=prestashop
MYSQL_USER=ps_user
MYSQL_PASSWORD=********
DOMAIN=fran-https.ddns.net
STAGE=staging
```

| Variable | Uso |
|---|---|
| `MYSQL_ROOT_PASSWORD` | Contraseña del usuario `root` de MySQL |
| `MYSQL_DATABASE` | Base de datos que se crea para PrestaShop |
| `MYSQL_USER` / `MYSQL_PASSWORD` | Usuario con permisos sobre esa base de datos, que usa PrestaShop |
| `DOMAIN` | Dominio del sitio y del certificado |
| `STAGE` | Tipo de certificado de HTTPS-PORTAL |

Docker Compose lee automáticamente el archivo `.env` de la carpeta donde está el `compose.yaml` y sustituye las variables `${...}`.

![Archivo .env](img/07-env.png)

---

## 8. Despliegue con certificado de prueba (staging)

Primero se despliega con `STAGE=staging`, para comprobar que todo funciona sin gastar los intentos de certificados reales:

```bash
docker compose up -d
docker compose ps
```

![Servicios en ejecución](img/08-compose-ps.png)

En el registro de HTTPS-PORTAL se ve cómo obtiene el certificado del servidor de pruebas de Let's Encrypt (`acme-staging-v02`):

```bash
docker compose logs -f https-portal
```

![Certificado de staging obtenido](img/09-log-staging.png)

El navegador muestra un aviso de seguridad, porque el certificado de staging no lo emite una autoridad de confianza. Esto confirma que el proceso funciona.

---

## 9. Puesta en producción (production)

Una vez comprobado que el certificado de prueba se obtiene sin errores, se cambia `STAGE` en el `.env`:

```
STAGE=production
```

Y se vuelve a desplegar:

```bash
docker compose up -d
docker compose logs -f https-portal
```

Docker Compose detecta que ha cambiado la configuración de `https-portal` y vuelve a crear solo ese contenedor. Esta vez el certificado se pide al servidor real de Let's Encrypt (`acme-v02`):

![Certificado de producción obtenido](img/11-log-production.png)

El navegador ya acepta el certificado sin avisos. Lo ha emitido **Let's Encrypt** para `fran-https.ddns.net`:

![Certificado de Let's Encrypt en el navegador](img/12-certificado.png)

---

## 10. Instalación de PrestaShop

Al entrar en `https://fran-https.ddns.net` aparece el asistente de instalación. Se eligen el idioma, los datos de la tienda y de la cuenta de administrador, y se instalan los productos de demostración.

En la configuración de la base de datos:

| Campo | Valor |
|---|---|
| Servidor | `mysql` |
| Base de datos | `prestashop` |
| Usuario | `ps_user` |
| Contraseña | la de `MYSQL_PASSWORD` |
| Prefijo | `ps_` |

El servidor es **`mysql`** y no `localhost` ni `127.0.0.1`: MySQL está en otro contenedor, y Docker resuelve el nombre del servicio a la IP de ese contenedor dentro de `backend-network`. Con `127.0.0.1` PrestaShop buscaría MySQL dentro de su propio contenedor y la conexión fallaría.

![Instalación finalizada](img/14-instalacion-finalizada.png)

### 10.1. Borrar la carpeta install

Por seguridad, PrestaShop pide borrar la carpeta `install`. Como está dentro del contenedor, se usa `docker compose exec`:

```bash
docker compose exec prestashop rm -rf /var/www/html/install
docker compose exec prestashop ls /var/www/html
```

La carpeta `admin` se renombra con caracteres aleatorios la primera vez que se accede al panel de administración, para que no se pueda adivinar su dirección.

![Contenido de /var/www/html](img/15-ls-install.png)

### 10.2. La tienda con HTTPS

![Tienda con HTTPS](img/16-tienda.png)

### 10.3. Panel de administración

![Panel de administración](img/17-panel.png)

En **Parámetros de la tienda → General** se ha activado **SSL en todas las páginas**. La opción **Activar SSL** solo muestra un enlace para comprobar HTTPS, porque HTTPS-PORTAL reenvía las peticiones a PrestaShop por HTTP y este no detecta la conexión segura:

![Ajustes de SSL](img/18-ssl-ajustes.png)

---

## 11. Comprobaciones finales

```bash
docker compose ps
curl -I http://fran-https.ddns.net
```

Los cuatro servicios están en ejecución, y una petición por HTTP recibe un `301 Moved Permanently` hacia la versión HTTPS:

![Redirección de HTTP a HTTPS](img/19-curl-redireccion.png)

### Renovación automática

Los certificados de Let's Encrypt duran 90 días. HTTPS-PORTAL comprueba periódicamente su validez y los renueva automáticamente antes de que caduquen, sin intervención manual. Como el certificado se guarda en el volumen `https_portal_data`, la renovación se conserva aunque se recree el contenedor.

---

## Referencias

- [Enunciado de la práctica](https://josejuansanchez.org/iaw/practica-https-docker/index.html)
- [Ejemplo docker-compose-playground (José Juan Sánchez)](https://github.com/josejuansanchez/docker-compose-playground)
- [HTTPS-PORTAL](https://github.com/SteveLTN/https-portal)
- [Let's Encrypt · Cómo funciona](https://letsencrypt.org/es/how-it-works/)
- [Imagen oficial de PrestaShop](https://hub.docker.com/r/prestashop/prestashop)
- [Referencia del archivo Compose](https://docs.docker.com/reference/compose-file/)